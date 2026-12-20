# Rate Limiting — Token Bucket and Sliding Window

## 1. What is rate limiting?

Rate limiting controls how many requests a client can make within a given period.

For example:

> A user can make 100 API requests per minute.

If the user exceeds the limit, additional requests are rejected or delayed. A common HTTP response is:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

- `429 Too Many Requests` means the client exceeded its allowed request rate.
- `Retry-After` can tell the client how long to wait before retrying.

### Why do we need it?

- Protect backend resources from excessive traffic.
- Prevent one client from consuming disproportionate capacity.
- Reduce the impact of bots or abusive clients.
- Keep service capacity available for legitimate users.

### Where can it be implemented?

Rate limiting can happen at an API gateway, reverse proxy, CDN, or inside the application. Gateway-level limiting can reject excessive traffic before it reaches backend services.

## 2. Fixed Window Counter

A simple approach is to divide time into fixed windows and count requests in each window.

Suppose the limit is 5 requests per minute:

| Time | Request count in window | Result |
|---|---:|---|
| 10:00:05 | 1 | Allowed |
| 10:00:10 | 2 | Allowed |
| 10:00:20 | 3 | Allowed |
| 10:00:30 | 4 | Allowed |
| 10:00:40 | 5 | Allowed |
| 10:00:50 | 6 | Rejected |
| 10:01:05 | 1 | Allowed |

At the beginning of the next fixed window, the counter resets.

### Problem: boundary burst

A client could send 5 requests at 10:00:59 and another 5 at 10:01:01.

That is 10 requests in roughly 2 seconds, even though the configured limit is 5 per minute. The requests fall into two different fixed windows.

This is the fixed-window boundary problem.

## 3. Token Bucket

Token Bucket is a commonly used rate-limiting algorithm.

### Core idea

Imagine a bucket containing tokens:

- The bucket has a maximum capacity.
- Tokens are added at a configured refill rate.
- Each incoming request consumes one token.
- If a token is available, allow the request.
- If no token is available, reject or delay the request.

### Dry run

Configuration:

- Bucket capacity = 5 tokens.
- Refill rate = 1 token every 10 seconds.
- Each request consumes 1 token.

The bucket starts full.

| Time | Request | Tokens before | Result | Tokens after |
|---|---|---:|---|---:|
| 00 sec | R1 | 5 | Allowed | 4 |
| 01 sec | R2 | 4 | Allowed | 3 |
| 02 sec | R3 | 3 | Allowed | 2 |
| 03 sec | R4 | 2 | Allowed | 1 |
| 04 sec | R5 | 1 | Allowed | 0 |
| 05 sec | R6 | 0 | Rejected | 0 |
| 10 sec | R7 | 1 | Allowed | 0 |
| 20 sec | R8 | 1 | Allowed | 0 |

The client can send five requests immediately because the bucket starts full. Once exhausted, requests are constrained by the refill rate.

**Token Bucket allows controlled bursts while limiting the long-term average request rate.**

### Advantages

- Allows short bursts up to the bucket capacity.
- Controls sustained request rates.
- Relatively straightforward to implement.
- Useful for APIs where occasional bursts are acceptable.

### Disadvantages

- Requires maintaining token state for each client or rate-limit key.
- Distributed deployments need shared or coordinated state.
- Bucket capacity must be chosen carefully because it determines the maximum burst.

## 4. Sliding Window

Suppose the requirement is:

> A client must not make more than 5 requests in any rolling 60-second period.

A sliding window looks backwards from the current time and counts requests inside the configured window.

### Dry run

Limit: 5 requests per rolling 60 seconds.

| Request | Time |
|---|---|
| R1 | 10:00:00 |
| R2 | 10:00:10 |
| R3 | 10:00:20 |
| R4 | 10:00:30 |
| R5 | 10:00:40 |
| R6 | 10:00:50 |

At 10:00:50, six requests fall within the last 60 seconds. R6 is rejected.

At 10:01:05, R1 is outside the previous 60-second window. The remaining requests are R2–R5, so a new request can be allowed.

### A. Sliding Window Log

Store the timestamp of each accepted request.

For every incoming request:

1. Remove timestamps older than the rolling window.
2. Count the remaining timestamps.
3. If the count is below the limit, allow the request and record its timestamp.
4. Otherwise, reject it.

**Advantage:** accurately enforces the rolling-window limit.

**Disadvantage:** stores individual request timestamps, so memory usage can become significant at high request volumes.

### B. Sliding Window Counter

Uses counts from the current and previous fixed windows, weighted according to how much of the previous window overlaps the rolling window.

Example:

- Previous minute count: 8 requests.
- Current minute count: 4 requests.
- Current minute is 25% elapsed.

Estimated count:

```
8 × 0.75 + 4 = 10
```

The previous minute contributes only its estimated overlapping portion.

**Advantage:** more memory-efficient than storing every timestamp.

**Disadvantage:** approximate rather than exact.

## 5. Token Bucket vs. Sliding Window

| Feature | Token Bucket | Sliding Window |
|---|---|---|
| Main mechanism | Tokens refill over time | Counts recent requests |
| Allows bursts? | Yes, up to bucket capacity | Constrained by rolling-window quota |
| Controls | Average rate and burst size | Requests in a rolling time period |
| State | Token count and last refill time | Request timestamps or counters |
| Accuracy | Based on token configuration | Log is exact; counter is approximate |
| Typical use | APIs that allow controlled bursts | Rolling-window quotas |

## 6. Distributed rate limiting

Consider an application running on three instances behind a load balancer.

If each instance maintains its own local counter, a client can exceed the intended global limit because requests are split across instances.

For example, if the intended global limit is 5 requests per user, independent counters could allow:

| Instance | Locally allowed requests |
|---|---:|
| Server A | 5 |
| Server B | 5 |
| Server C | 5 |

The user could effectively make 15 requests rather than 5.

### Solution: shared state using Redis

Use Redis to store rate-limit state shared by all application instances.

For a Token Bucket, Redis can store:

- Current token count.
- Last refill timestamp.

For a Sliding Window Log, Redis can store request timestamps in a sorted set.

All application instances check and update the same shared state.

### Atomicity is important

The check-and-update operation must be atomic.

Otherwise, two application instances could both read the same remaining allowance and both approve requests that should not both be allowed.

Redis Lua scripts are one way to execute the check and update atomically.

## 7. What should we rate-limit by?

Rate limiting can be based on different keys:

| Key | Example |
|---|---|
| IP address | `192.168.1.10` |
| User ID | `user:123` |
| API key | `api-key:abc` |
| Endpoint | `/auth/login` |
| Combination | `user:123:/api/orders` |

Different endpoints may have different limits. For example, login endpoints may need stricter limits than ordinary read endpoints.

IP-based limiting has a caveat: multiple legitimate users may share a public IP because of NAT or a corporate proxy.

## 8. SDE-2 interview priorities

**Essential:**

- Why rate limiting is needed.
- HTTP 429.
- Fixed Window and its boundary problem.
- Token Bucket.
- Sliding Window Log and Counter.
- Redis-backed distributed rate limiting.
- Atomicity of check-and-update.

**Lower priority:**

- Implementing sophisticated algorithms from scratch.
- Deep Redis internals.
- Complex multi-region quota coordination.

## 9. Interview-ready summary

- **Rate limiting:** controls request volume to protect backend resources.
- **HTTP 429:** indicates that the client has exceeded its allowed request rate.
- **Fixed Window:** counts requests in fixed time intervals but can allow boundary bursts.
- **Token Bucket:** tokens refill over time; requests consume tokens. Allows controlled bursts while enforcing a long-term rate.
- **Sliding Window Log:** stores timestamps and accurately counts requests in a rolling period.
- **Sliding Window Counter:** estimates a rolling count using weighted counts from adjacent fixed windows.
- **Distributed limiting:** use shared state such as Redis so all backend instances enforce a common limit.
- **Atomicity:** the check-and-update operation must be atomic to prevent concurrent requests from exceeding the quota.

**Remember:** Token Bucket is useful when controlled bursts are acceptable; Sliding Window is useful when the requirement is a quota over a rolling time period.
