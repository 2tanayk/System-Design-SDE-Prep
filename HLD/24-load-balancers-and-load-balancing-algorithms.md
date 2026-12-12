# Load Balancers and Load-Balancing Algorithms

## 1. Why do we need a load balancer?

Imagine a backend application running on a single server. As traffic grows:

- CPU and memory usage increase.
- Request latency increases.
- The server may run out of available resources.
- If the server crashes, the entire application becomes unavailable.

One solution is **horizontal scaling**: run multiple instances of the same application.

A load balancer sits in front of these instances and distributes incoming traffic among them.

    Clients
       |
       v
    Load Balancer
       |
       +------> Server A
       +------> Server B
       +------> Server C

**Core idea:** A load balancer distributes incoming traffic across multiple backend instances to improve scalability, availability and resource utilization.

The client generally communicates with the load balancer's public endpoint, not directly with an individual backend instance.

## 2. How does a load balancer work?

A typical request flow:

1. The client sends a request to the application's domain.
2. The load balancer receives the incoming connection/request.
3. It determines which backend servers are eligible to receive traffic.
4. It applies a load-balancing algorithm.
5. It forwards the request to the selected server.
6. The backend response is returned to the client.

### Health checks

A load balancer periodically checks whether backend instances are healthy.

For example:

| Backend | Health |
|---|---|
| Server A | Healthy |
| Server B | Unhealthy |
| Server C | Healthy |

If Server B becomes unhealthy, the load balancer stops sending it new traffic.

Health checks can include:

- **TCP checks:** can a TCP connection be established?
- **HTTP checks:** does a health endpoint return an expected response?
- **Application-level checks:** is the application actually ready to serve requests?

A server being reachable does not necessarily mean the application is healthy.

## 3. Load-balancing algorithms

Assume three backend instances: A, B and C.

### A. Round Robin

Requests are distributed sequentially across available servers.

For six requests:

| Request | Selected server |
|---|---|
| R1 | A |
| R2 | B |
| R3 | C |
| R4 | A |
| R5 | B |
| R6 | C |

The load balancer maintains a pointer to the next server and advances it after each assignment.

**Advantages**
- Simple to implement.
- Distributes requests evenly when server capacities and request costs are similar.
- Does not need to track current server load.

**Disadvantages**
- Does not consider how busy a server currently is.
- Does not consider request complexity or duration.
- Resource utilization can become uneven when requests take very different amounts of time.

For example, one request may take 200 ms while another takes 10 seconds. Round Robin does not account for that difference.

### B. Least Connections

The next request is sent to the server with the fewest active connections.

Suppose the current state is:

| Server | Active connections |
|---|---:|
| A | 5 |
| B | 2 |
| C | 8 |

The load balancer selects B. After assigning the request:

| Server | Active connections |
|---|---:|
| A | 5 |
| B | 3 |
| C | 8 |

The next request again goes to B if it still has the fewest active connections.

**Why is this useful?**

Some requests finish quickly, while others remain active for much longer. Least Connections tries to distribute the number of currently active connections rather than simply distributing the total number of requests.

**Advantages**
- Accounts for ongoing connections.
- Useful when request/connection durations vary.
- Can distribute long-lived connections more effectively than Round Robin.

**Disadvantages**
- Requires tracking active connections.
- Connection count is not necessarily the same as CPU or memory utilization.
- A server can have fewer connections but still be overloaded by expensive requests.

Least Connections can be useful for long-lived connections such as WebSockets. For ordinary HTTP workloads, connection reuse and multiplexing can make the relationship between connections and request load less direct.

### C. Weighted Round Robin

What if backend servers have different capacities?

For example:

| Server | Capacity | Weight |
|---|---|---:|
| A | 4 CPU cores | 4 |
| B | 2 CPU cores | 2 |
| C | 1 CPU core | 1 |

Weighted Round Robin assigns different weights to servers based on their capacity.

With weights 4:2:1, the intended distribution over seven requests is:

- A gets 4 requests.
- B gets 2 requests.
- C gets 1 request.

One possible ordering:

    A -> A -> B -> A -> C -> B -> A

The exact ordering depends on the implementation; the important part is the relative distribution.

**Advantages**
- Accounts for different backend capacities.
- Better than basic Round Robin when servers are heterogeneous.
- Useful during gradual infrastructure upgrades.

**Disadvantages**
- Weights need to be configured or adjusted.
- Static weights may not reflect changing real-time load.
- Incorrect weights can create hotspots.

### D. IP Hash

This algorithm uses the client's IP address to determine which backend server should receive the request.

Conceptually:

    server_index = hash(client_ip) % number_of_servers

For example:

    Client A IP -> hash -> Server B
    Client B IP -> hash -> Server A
    Client C IP -> hash -> Server C

If Client A sends another request, the same hash generally maps it to Server B, assuming the backend pool and hashing configuration remain unchanged.

**Why is this useful?**

A legacy application may store session state in local server memory. Subsequent requests need to reach the server holding that session. IP Hash can help provide routing affinity.

**Advantages**
- Provides a degree of client-to-server affinity.
- Can help legacy applications that maintain local session state.
- In its simplest form, does not need a separate client-to-server mapping table.

**Disadvantages**
- Many users may share a public IP because of NAT or corporate proxies.
- Many clients can map to the same server.
- Changes in the backend pool can remap clients.
- It is not a guarantee of session persistence.

**Important:** IP Hash is not the same as consistent hashing. Consistent hashing is a separate topic.

## 4. Compare the algorithms

| Algorithm | Selection basis | Typical use |
|---|---|---|
| Round Robin | Sequential rotation | Similar-capacity servers and similar workloads |
| Least Connections | Fewest active connections | Varying connection durations |
| Weighted Round Robin | Configured server weights | Different server capacities |
| IP Hash | Client IP hash | Client affinity / legacy sessions |

## 5. Layer 4 vs. Layer 7 load balancing

Load balancers can operate at different networking layers.

### Layer 4 — Transport Layer

Makes routing decisions using information such as:

- Source and destination IP.
- Source and destination port.
- TCP/UDP protocol.

It does not need to inspect HTTP paths or application-level headers.

    Incoming TCP connection
             |
             v
        L4 Load Balancer
             |
             +----> Backend A
             +----> Backend B

### Layer 7 — Application Layer

Understands application protocols such as HTTP and HTTPS.

It can route based on:

- URL path.
- HTTP headers.
- Hostname.
- Cookies.
- Other application-level information.

For example:

    api.example.com/users
             |
             v
        L7 Load Balancer
             |
             +----> User Service

    api.example.com/orders
             |
             v
        L7 Load Balancer
             |
             +----> Order Service

**Interview distinction:**

- **L4:** routes based on network/transport-level information.
- **L7:** routes based on application-level information.

## 6. Additional considerations

### Sticky sessions

Sticky sessions (session affinity) attempt to route a client's requests to the same backend instance across multiple requests.

IP Hash is one way to approximate this, but it is not a universal guarantee. Load balancers may also use cookies or explicit session-affinity mechanisms.

Sticky sessions can help legacy applications that store session state locally. However, they make load distribution less flexible and can complicate failover: if the selected server fails, the local session may be lost.

A more scalable design is often to keep session state in a shared store, so any healthy backend can handle the user's request.

### Load balancer high availability

The load balancer itself must also be highly available. If it becomes a single point of failure, healthy backend instances can become unreachable.

Managed load balancers or redundant load-balancer deployments address this concern.

## 7. SDE-2 interview priorities

| Concept | Priority |
|---|---|
| Why load balancers are needed | Essential |
| Health checks and unhealthy instances | Essential |
| Round Robin | Essential |
| Least Connections | Essential |
| Weighted Round Robin | Essential |
| IP Hash | Essential |
| L4 vs. L7 | Essential |
| Sticky sessions and trade-offs | Important |
| Load balancer high availability | Important |
| Detailed algorithm implementation | Low |

## 8. Interview-ready summary

- **Load balancer:** distributes incoming traffic across multiple backend instances.
- **Health checks:** detect unhealthy instances so new traffic can avoid them.
- **Round Robin:** rotates through available servers sequentially.
- **Least Connections:** selects the server with the fewest active connections.
- **Weighted Round Robin:** distributes traffic according to configured server weights.
- **IP Hash:** maps a client IP to a backend to provide a degree of affinity.
- **Layer 4:** routes using network/transport information such as IPs, ports and protocol.
- **Layer 7:** routes using application information such as HTTP paths, headers and cookies.
- **Sticky sessions:** attempt to keep a client on the same backend; shared session storage can reduce this dependency.
- **High availability:** the load-balancing layer must not become a single point of failure.

**Remember:** A load balancer distributes traffic, but the algorithm determines how. Choose the algorithm based on backend capacity, workload characteristics and whether client affinity is required.

## References

- [NGINX — HTTP Load Balancing](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
- [AWS — Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
