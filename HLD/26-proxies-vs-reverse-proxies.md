# Proxies vs. Reverse Proxies

## 1. What is a proxy?

A proxy server is an intermediary between two systems. Instead of communicating directly with the destination, a client or server communicates through the proxy.

The key question is: **On whose behalf is the proxy acting?**

- **Forward proxy:** acts on behalf of the client.
- **Reverse proxy:** acts on behalf of the server.

## 2. Forward proxy

Imagine an organisation with hundreds of employees. The organisation wants all internet traffic to pass through a central proxy instead of allowing employees to access external websites directly.

    Employees / Clients
             |
             v
       Forward Proxy
             |
             v
     Internet / Websites

### How it works

1. An employee requests an external website.
2. The request goes to the forward proxy.
3. The proxy checks organisational policies.
4. If permitted, it forwards the request to the destination.
5. The response returns through the proxy to the employee.

### Why use a forward proxy?

- **Access control:** block or allow websites based on organisational policy.
- **Monitoring:** log employee internet activity.
- **IP masking:** external destinations see the proxy's IP rather than the client's direct IP.
- **Caching:** cache commonly requested external resources.

A forward proxy is generally configured on the client side or within the organisation's network.

## 3. Reverse proxy

Imagine an application exposed at `api.example.com`, backed by three application instances: A, B and C.

Instead of exposing the backend instances directly, place a reverse proxy in front of them.

    Clients / Browsers
             |
             v
       Reverse Proxy
             |
        +----+----+
        |    |    |
        v    v    v
      Server A  Server B  Server C

### How it works

1. The client sends a request to `api.example.com`.
2. DNS resolves the domain to the reverse proxy's public endpoint.
3. The reverse proxy receives the request.
4. It selects an appropriate backend.
5. It forwards the request to that backend.
6. The backend response returns through the reverse proxy.

The client does not need to know the actual backend server addresses.

### Why use a reverse proxy?

- **Security:** hide internal backend addresses and restrict direct access.
- **Routing:** route `/users` to a user service and `/payments` to a payment service.
- **TLS termination:** handle HTTPS encryption at the proxy and forward traffic internally.
- **Compression:** compress responses before sending them to clients.
- **Caching:** cache suitable responses.
- **Load balancing:** distribute incoming requests across backend instances.

## 4. Forward proxy vs. reverse proxy

| Feature | Forward proxy | Reverse proxy |
|---|---|---|
| Represents | Client | Server |
| Sits in front of | Clients | Backend servers |
| Main purpose | Control outbound traffic | Manage inbound traffic |
| Hides | Client identity/IP from destination | Backend infrastructure from clients |
| Common use | Corporate internet gateway | Web application infrastructure |

**Remember:**

- Forward proxy: Client → Proxy → Internet.
- Reverse proxy: Internet → Proxy → Backend.

## 5. Is a reverse proxy the same as a load balancer?

No. They are related, but they are not identical.

A **reverse proxy** is a broader concept: it receives requests on behalf of backend servers and forwards them.

A **load balancer** focuses on distributing traffic across multiple backend instances.

A reverse proxy can also perform load balancing. For example, NGINX can act as both.

Example NGINX configuration:

```nginx
upstream backend_servers {
    server 10.0.0.1:8080;
    server 10.0.0.2:8080;
    server 10.0.0.3:8080;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend_servers;
    }
}
```

- `upstream` defines the backend pool.
- `proxy_pass` forwards requests to that pool.
- NGINX acts as a reverse proxy and distributes requests across the configured servers.

## 6. Common examples

| Software | Common use |
|---|---|
| NGINX | Reverse proxy and load balancer; can also be configured as a forward proxy |
| Squid | Forward proxy and caching proxy |
| HAProxy | Reverse proxying and load balancing |

The software's role depends on how it is configured; a product name alone does not determine whether it is acting as a forward or reverse proxy.

## 7. SDE-2 interview priorities

Focus on:

1. Forward proxy vs. reverse proxy.
2. Why a reverse proxy is placed in front of backend servers.
3. Reverse proxy vs. load balancer.
4. TLS termination and routing at a reverse proxy.
5. Practical examples using NGINX or HAProxy.

Advanced proxy protocol internals and extensive configuration details are lower priority at this stage.

## 8. Interview-ready summary

- **Proxy:** intermediary between a client and a destination.
- **Forward proxy:** represents clients and controls outbound requests.
- **Reverse proxy:** represents backend servers and manages incoming requests.
- **Forward proxy use cases:** access control, monitoring, IP masking and caching.
- **Reverse proxy use cases:** routing, security, TLS termination, compression, caching and load balancing.
- **Reverse proxy vs. load balancer:** a reverse proxy forwards requests on behalf of servers; a load balancer distributes traffic across backend instances. One component can perform both roles.

**Remember:** Forward proxies protect/control the client side; reverse proxies manage and protect the server side.
