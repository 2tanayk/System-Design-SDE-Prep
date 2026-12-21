# Avoiding Cascading Failures

## 1. What Is a Cascading Failure?

A **cascading failure** occurs when one component's failure or slowdown causes dependent components to become unhealthy, potentially spreading through the system.

Example request flow:

```text
Client
  |
Account Service
  |
Transaction Service
  |
Fraud Detection Service
  |
Notification Service
```

Suppose Fraud Detection becomes slow:

1. Transaction Service waits for Fraud Detection.
2. Its request threads remain occupied.
3. Incoming requests accumulate.
4. Transaction Service may exhaust its available request threads.
5. Account Service also waits and consumes its own threads.
6. More of the request chain becomes unavailable.

A downstream dependency being slow can be as dangerous as it being unavailable.

Four important resilience patterns help contain these failures:

- Timeouts
- Retries
- Circuit breakers
- Bulkheads

## 2. Timeouts — Don't Wait Forever

A **timeout** defines the maximum time a caller is willing to wait for a downstream operation.

Without a timeout, a thread may remain occupied while waiting for a response that never arrives. Enough stuck requests can exhaust the service's thread pool.

Example: Transaction Service timeout = 2 seconds. If it does not respond within two seconds, Account Service stops waiting and handles the failure.

### Types of timeouts

| Timeout | Meaning |
|---|---|
| Connection timeout | Maximum time to establish a connection |
| Read/response timeout | Maximum time waiting for response data |
| Overall request deadline | Maximum total time allowed for the operation |

A connection can be established successfully while the downstream service still takes too long to respond.

### Timeout propagation

Suppose Account Service has an overall request deadline of 3 seconds and calls Transaction Service, which calls Fraud Detection.

Do not give every downstream call an independent 3-second timeout. That could make the total request take much longer than intended.

Instead, propagate the remaining deadline through the request chain.

**Takeaway:** Timeouts prevent requests from waiting indefinitely and consuming resources.

## 3. Retries — Try Again for Transient Failures

Not every failure is permanent. A temporary network issue may succeed on a subsequent attempt.

Example:

```text
Attempt 1 -> Failed
Attempt 2 -> Failed
Attempt 3 -> Success
```

Retries can improve resilience against transient failures, but careless retries can make an outage worse.

### Retry storms

Suppose a downstream service is already overloaded. If 1,000 requests each retry three times, it may receive up to 4,000 attempts instead of 1,000.

This increases load on the already unhealthy service.

### Exponential backoff

Increase the delay between retries:

| Attempt | Wait before retry |
|---|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |

```text
delay = initialDelay * 2^attempt
```

In production, add **jitter** (random variation in the delay) so many clients do not retry simultaneously.

### Which failures should be retried?

Potentially retryable, depending on the operation and API contract:

- Temporary network failures
- Connection resets
- Some server-side 5xx responses
- Rate-limiting responses, respecting `Retry-After`

Usually not useful to retry:

- Invalid input (400)
- Authentication failures (401)
- Authorization failures (403)
- Business validation failures

### Idempotency and duplicate execution

Consider a payment request:

1. Payment Service successfully processes the payment.
2. The response is lost due to a network issue.
3. The caller assumes the request failed and retries.
4. Payment Service receives the same operation again.

The customer could be charged twice unless the operation is protected against duplicate execution.

A common solution is an **idempotency key**:

```http
POST /payments
Idempotency-Key: payment-123
```

The service records the result associated with that key. If the same request arrives again, it returns the recorded result rather than processing a second payment.

Retries should be bounded by the overall request deadline. Avoid blindly retrying at multiple layers because attempts can multiply dramatically.

**Takeaway:** Use bounded retries, exponential backoff, jitter, and idempotency for operations with side effects.

## 4. Circuit Breaker — Stop Calling an Unhealthy Service

Timeouts stop callers from waiting indefinitely. Retries give transient failures another chance. But if a dependency continues failing, repeated calls waste resources and can make recovery harder.

A **circuit breaker** temporarily stops requests to a failing dependency.

It has three states:

### Closed

- Requests flow normally.
- The circuit monitors failures.
- If the configured failure threshold is reached, it opens.

### Open

- Requests are not sent to the downstream service.
- The caller fails fast or uses a fallback.
- The circuit stays open for a configured wait period.

### Half-open

- After the wait period, a limited number of test requests are allowed.
- If the tests succeed, the circuit closes.
- If they fail, the circuit returns to open.

Example configuration:

- Failure threshold: 5 failures
- Open duration: 10 seconds
- Half-open test requests: 2

| Event | Circuit state |
|---|---|
| First to fourth failures | Closed |
| Fifth qualifying failure | Open |
| Requests during next 10 seconds | Rejected locally |
| After 10 seconds | Half-open |
| Two successful test requests | Closed |
| Test requests fail | Open again |

### Fallbacks

A fallback is an alternative behavior when a dependency is unavailable.

For example, if Notification Service is down, the application might queue the notification for later delivery and return the transaction result without waiting for notification delivery.

Fallbacks must preserve business correctness. For example, do not silently approve a financial transaction merely because Fraud Detection is unavailable; that requires an explicit business policy.

### Retry vs. Circuit Breaker

| Retry | Circuit Breaker |
|---|---|
| Attempts an operation again | Temporarily stops calling a failing dependency |
| Useful for transient failures | Useful for persistent failures |
| Can increase load | Reduces load on an unhealthy service |
| Usually operates per request | Tracks failures across requests |

They complement each other.

## 5. Bulkhead — Isolate Resources

The bulkhead pattern is inspired by ships, which have separate watertight compartments. If one compartment floods, the others remain protected.

In a backend service, suppose outgoing calls to Payment, Fraud Detection, and Notification all share one thread pool.

If Fraud Detection becomes slow and occupies every thread, Payment and Notification calls may also be unable to execute.

### Without bulkheads

A shared pool of 30 threads might be consumed by slow Fraud Detection requests, starving unrelated operations.

### With bulkheads

Give each dependency its own resource pool:

```text
Fraud Detection  -> 10 threads
Payment          -> 10 threads
Notification     -> 10 threads
```

If Fraud Detection consumes all its 10 threads, Payment and Notification still have their own resources.

Bulkheads can be implemented using:

- Separate thread pools
- Separate connection pools
- Separate concurrency limits
- Separate queues

**Takeaway:** Bulkheads prevent one slow dependency from exhausting resources required by other operations.

## 6. How the Patterns Work Together

Consider Account Service calling Fraud Detection.

Example configuration:

- Timeout: 2 seconds
- Retry: Maximum 2 retries
- Circuit breaker: Opens after 5 recorded failures
- Bulkhead: Maximum 10 concurrent calls

Conceptual request flow:

```text
Account Service
      |
      v
Bulkhead (10 concurrent calls max)
      |
      v
Circuit Breaker
      |
      v
Call Fraud Detection
      |
      v
Timeout (2 seconds)
      |
      v
Retry if failure is retryable
```

Each pattern addresses a different problem:

| Pattern | Problem solved | Main benefit |
|---|---|---|
| Timeout | Dependency takes too long | Prevents indefinite waiting |
| Retry | Temporary failure | Gives operation another chance |
| Circuit Breaker | Persistent failures | Stops unnecessary calls |
| Bulkhead | Resource exhaustion | Isolates failures |

Retries must be bounded by the overall request deadline. Avoid blindly retrying at multiple layers, as that can multiply traffic.

## 7. Applying This in Spring Boot

A popular Java library is **Resilience4j**, which provides:

- Circuit Breaker
- Retry
- Rate Limiter
- Bulkhead
- Time Limiter

Illustrative circuit breaker configuration:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      fraudService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 2
```

This means:

- Monitor the last 10 calls.
- Open the circuit if the failure rate reaches 50%.
- Wait 10 seconds before attempting recovery.
- Allow 2 test calls in half-open state.

These are example settings, not universal production defaults. Real configuration depends on traffic, latency objectives, and dependency behavior.

## 8. SDE-2 Interview Cheat Sheet

If asked, "How would you prevent cascading failures in a microservices architecture?", discuss:

1. Configure timeouts so requests do not wait indefinitely.
2. Use bounded retries with exponential backoff and jitter for transient failures.
3. Make side-effecting operations idempotent to prevent duplicate execution.
4. Use circuit breakers to stop repeatedly calling unhealthy dependencies.
5. Use bulkheads to isolate resources between dependencies.
6. Monitor failure rates, latency, timeouts, and resource utilization.

**Core idea:** Contain failures rather than allowing them to propagate throughout the system.
