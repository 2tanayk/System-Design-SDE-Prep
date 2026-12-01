# HTTP/1.1 vs. HTTP/2 vs. HTTP/3 and HTTPS

## 1. First, separate the concepts

A useful starting point is to distinguish the application protocol from the transport and security layers.

- **HTTP** defines how clients and servers exchange web requests and responses: methods, paths, headers, status codes and message bodies.
- **TCP** and **QUIC** provide transport behavior for moving data between endpoints.
- **TLS** provides confidentiality, integrity and authentication for communication.
- **HTTPS** means HTTP communication secured using TLS.

A simplified view:

    HTTP/1.1 or HTTP/2
           |
          TLS
           |
          TCP
           |
           IP

    HTTP/3
           |
          QUIC  (uses TLS 1.3 for its cryptographic handshake)
           |
          UDP
           |
           IP

HTTP/1.1, HTTP/2 and HTTP/3 largely preserve the same HTTP semantics. The major changes are in message framing, connection handling, multiplexing and the underlying transport.

## 2. Why did HTTP need multiple versions?

A modern webpage may require many resources:
- HTML.
- CSS files.
- JavaScript bundles.
- Images and fonts.
- API responses.

The browser needs to make multiple requests to retrieve these resources. The challenge is moving all this data efficiently, especially when network latency is high or packet loss occurs.

The versions evolved to improve connection reuse, concurrency and transport behavior:

- HTTP/1.1: persistent connections allow connection reuse.
- HTTP/2: multiplexes multiple logical streams over one TCP connection.
- HTTP/3: uses QUIC over UDP, providing independent transport streams and avoiding TCP's cross-stream head-of-line blocking.

## 3. HTTP/1.1 — persistent connections, but limited concurrency

HTTP/1.1 supports persistent connections. The browser can reuse a TCP connection for multiple request/response exchanges instead of creating a new TCP connection for every request.

Example: the browser needs three resources.

    GET /index.html
    GET /style.css
    GET /app.js

A simplified sequential exchange on one persistent connection:

    Browser                         Server

    Request 1  -------------------->
               <-------------------- Response 1

    Request 2  -------------------->
               <-------------------- Response 2

    Request 3  -------------------->
               <-------------------- Response 3

Connection reuse avoids repeatedly performing TCP connection setup.

### The limitation

On a conventional HTTP/1.1 connection, a client generally waits for a response before sending the next request. HTTP/1.1 defines an optional feature called pipelining, which allows multiple requests to be sent without waiting, but responses must still be returned in request order. This limited its practical usefulness.

Imagine:
- Request 1 asks for a large image and takes 2 seconds.
- Request 2 asks for a small CSS file and takes 20 milliseconds.
- Request 3 asks for a small JavaScript file.

When exchanges are ordered on the same connection, later responses can be held up by the earlier slow response. This is application-layer head-of-line blocking.

### How browsers worked around it

Browsers commonly opened multiple TCP connections to the same origin/domain so different requests could make progress independently.

    Browser
       |
       +---- TCP connection 1 ----> Request A
       |
       +---- TCP connection 2 ----> Request B
       |
       +---- TCP connection 3 ----> Request C

This improves concurrency, but additional connections consume resources and add connection-management overhead.

**Mental model:** HTTP/1.1 reuses connections, but does not provide independent multiplexed request/response streams on a single connection.

## 4. HTTP/2 — multiplexing over one TCP connection

HTTP/2 introduced **multiplexing**.

Instead of treating the connection as a sequence of complete HTTP exchanges, HTTP/2 divides communication into independent logical streams. Each stream has an identifier.

Suppose a browser needs:
- /index.html
- /style.css
- /app.js

These requests can share one TCP connection:

    One TCP connection
           |
      +----+----+
      |    |    |
      v    v    v
    Stream 1  Stream 3  Stream 5
    HTML      CSS       JavaScript

Frames belonging to different streams can be interleaved:

    [Stream 1: headers]
    [Stream 3: headers]
    [Stream 5: headers]
    [Stream 1: data]
    [Stream 5: data]
    [Stream 3: data]
    [Stream 1: data]
    ...

The receiver uses stream identifiers to reconstruct each exchange.

The browser can therefore make progress on several request/response streams concurrently instead of waiting for one entire response before beginning another.

### Other HTTP/2 improvements

**1. Binary framing**

HTTP/1.1 messages use a textual format. HTTP/2 encodes communication as binary frames. Headers and body data are carried using different frame types, making it possible to interleave frames from multiple streams.

**2. Header compression — HPACK**

Many requests to the same origin repeat header names and values. HTTP/2 uses HPACK to reduce the overhead of repeated headers.

**3. Better connection utilization**

Multiple HTTP exchanges can share one TCP connection, reducing the need to open several TCP connections merely to achieve concurrency.

### HTTP/2's important limitation: TCP head-of-line blocking

HTTP/2 still runs over TCP. TCP provides one ordered byte stream for the connection.

Suppose three HTTP/2 streams share the connection:

    Stream 1: A1 -> A2 -> A3
    Stream 3: B1 -> B2 -> B3
    Stream 5: C1 -> C2 -> C3

Now imagine the TCP segment carrying bytes needed for A2 is lost.

TCP cannot deliver later bytes to the HTTP/2 layer before the missing earlier bytes have been recovered. Even if B2 and C2 are already present in later TCP segments, they can be held up.

This is **transport-level head-of-line blocking**.

Distinguish the two:
- HTTP/2 solves the HTTP/1.1 application-level request blocking problem through multiplexing.
- TCP's ordered byte stream can still block progress across all HTTP/2 streams on that connection when packet loss occurs.

**Mental model:** HTTP/2 multiplexes streams at the HTTP layer, but all streams still share TCP's ordered delivery.

## 5. HTTP/3 — QUIC over UDP

HTTP/3 keeps the idea of multiplexed HTTP streams but uses **QUIC** instead of TCP.

QUIC is a modern transport protocol built over UDP. It provides reliable data delivery, acknowledgments, retransmission, congestion control, flow control, encryption integration and stream management.

So HTTP/3 is not simply sending unreliable UDP datagrams and hoping for the best. QUIC implements the transport capabilities needed by the application over UDP.

The protocol stacks:

    HTTP/2 -> TCP -> IP

    HTTP/3 -> QUIC -> UDP -> IP

### How QUIC reduces cross-stream head-of-line blocking

Suppose a QUIC connection carries three independent streams:

    Stream 1: A1 -> A2 -> A3
    Stream 3: B1 -> B2 -> B3
    Stream 5: C1 -> C2 -> C3

Data for Stream 1 is lost.

QUIC must recover the missing data for Stream 1 before that stream can deliver its later data in order. But independent streams 3 and 5 can continue making progress.

    Stream 1: A1 -> [A2 LOST] -> A3
    Stream 3: B1 -> B2        -> B3
    Stream 5: C1 -> C2        -> C3

This avoids TCP's single ordered byte stream blocking every HTTP/3 stream on the connection.

Important nuance: QUIC does not make packet loss free. The affected stream still needs the lost data recovered, and connection-level constraints or congestion can affect multiple streams. The key improvement is that loss on one stream does not inherently impose TCP-style ordered-delivery blocking on every other stream.

### Other QUIC benefits

**1. Connection establishment**

QUIC integrates its cryptographic handshake with TLS 1.3. This can reduce the round trips needed to establish a secure connection compared with a separate TCP handshake followed by a TLS handshake.

QUIC also supports 0-RTT data on resumed connections, subject to replay-related restrictions. Applications must not assume that 0-RTT is safe for every operation.

**2. Connection migration**

Imagine a user is browsing on a phone:
1. The phone is connected through Wi-Fi.
2. The user leaves the Wi-Fi network.
3. The phone switches to mobile data.
4. The network path and IP address may change.

A traditional TCP connection is tied to its endpoint address/port tuple, so such a change generally breaks the connection.

QUIC uses connection IDs, allowing a connection to survive certain network-path and address changes after migration is validated.

This is particularly useful for mobile clients.

**Mental model:** HTTP/3 uses QUIC's independent streams to avoid TCP's cross-stream head-of-line blocking, while retaining reliability and congestion control.

## 6. HTTP/1.1 vs. HTTP/2 vs. HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC over UDP |
| Framing | Textual message format | Binary frames | Binary frames |
| Multiplexing | No independent multiplexed streams | Yes | Yes |
| Header compression | No built-in HPACK/QPACK | HPACK | QPACK |
| TCP transport head-of-line blocking | Yes | Yes | No TCP transport |
| Independent stream delivery | No | Limited by TCP ordering | Yes, through QUIC streams |
| Connection migration | Not provided by HTTP/TCP | Not provided by HTTP/TCP | Supported by QUIC |
| Browser security deployment | HTTPS commonly used | HTTPS commonly used | QUIC uses TLS 1.3 |

The key progression:
- HTTP/1.1: connection reuse.
- HTTP/2: concurrent streams over one TCP connection.
- HTTP/3: concurrent streams over QUIC, without TCP's cross-stream head-of-line blocking.

HTTP/2 streams are independent at the HTTP layer, but their bytes still share TCP's ordered transport. QUIC provides independently ordered streams at the transport layer.

## 7. HTTPS — what does the S mean?

HTTPS is not another HTTP version.

**HTTPS means HTTP communication secured using TLS (Transport Layer Security).**

TLS provides three important security properties:

| Property | Meaning |
|---|---|
| Confidentiality | Others observing the network cannot read the protected application data. |
| Integrity | Undetected modification of protected data is prevented. |
| Authentication | The client can verify the server's identity using its certificate. |

TLS normally authenticates the server to the client. Mutual TLS (mTLS) can additionally authenticate the client using a client certificate.

### HTTPS with HTTP/1.1 or HTTP/2

For HTTP/1.1 and HTTP/2 over TCP, the simplified sequence is:

    1. DNS lookup
          |
          v
    2. TCP three-way handshake
          |
          v
    3. TLS handshake
          |
          v
    4. HTTP request and response
       (protected by TLS)

During the TLS handshake, the client and server negotiate security parameters, authenticate the server using its certificate, and establish cryptographic keys. Application data is then protected using the negotiated keys.

### HTTPS with HTTP/3

HTTP/3 does not establish TCP and then run TLS separately over it.

Instead:

    1. DNS / endpoint discovery
          |
          v
    2. QUIC connection establishment
       (integrates TLS 1.3)
          |
          v
    3. HTTP/3 communication

QUIC uses TLS 1.3 for its cryptographic handshake and protects its transport data.

The distinction:
- HTTP/1.1 + HTTPS: HTTP over TLS over TCP.
- HTTP/2 + HTTPS: HTTP/2 over TLS over TCP.
- HTTP/3 + HTTPS: HTTP/3 over QUIC, which uses TLS 1.3.

## 8. What happens to ports?

Common default ports:

| Communication | Common default port |
|---|---:|
| HTTP/1.1 over TCP | TCP 80 |
| HTTPS using HTTP/1.1 | TCP 443 |
| HTTPS using HTTP/2 | TCP 443 |
| HTTP/3 over QUIC | UDP 443 |

Remember:
- TCP and UDP have separate port-number spaces.
- TCP port 443 and UDP port 443 are different transport endpoints.
- HTTPS is the secure HTTP scheme; it does not by itself tell you whether TCP or UDP is being used.

## 9. How does the browser decide which HTTP version to use?

The browser and server negotiate a mutually supported protocol. Application code normally does not manually choose the version for each request.

### ALPN

ALPN stands for Application-Layer Protocol Negotiation.

For HTTP/1.1 and HTTP/2 over TLS, ALPN allows the client and server to agree on the application protocol during the TLS handshake.

For example, the client may offer:

    h2
    http/1.1

The server selects a supported protocol:
- h2 means HTTP/2.
- http/1.1 means HTTP/1.1.

HTTP/3 uses the protocol identifier h3 over QUIC. A client can learn about HTTP/3 availability through mechanisms such as Alt-Svc or HTTPS DNS records, depending on the deployment.

### How can you inspect the negotiated version?

In Chrome:
1. Open Developer Tools.
2. Select the Network tab.
3. Right-click the table's column headings.
4. Enable the Protocol column.

Common values:

| Value | Meaning |
|---|---|
| http/1.1 | HTTP/1.1 |
| h2 | HTTP/2 |
| h3 | HTTP/3 |

The version used depends on client support, server/CDN support and network conditions.

## 10. End-to-end backend example

Suppose an application has:
- A React frontend.
- A Spring Boot backend.
- PostgreSQL.
- A browser communicating with the backend over HTTPS.

A possible request flow:

    Browser
       |
       | HTTP/2 over TLS over TCP
       v
    Load balancer / reverse proxy
       |
       v
    Spring Boot API
       |
       | PostgreSQL wire protocol over TCP
       v
    PostgreSQL

If the browser and edge/server infrastructure negotiate HTTP/3, the browser-facing connection may instead be:

    Browser
       |
       | HTTP/3 over QUIC over UDP
       v
    CDN / edge / reverse proxy
       |
       v
    Load balancer
       |
       v
    Spring Boot API

The browser-facing protocol and backend-facing protocol do not have to be identical. A reverse proxy or CDN can terminate the client's connection and create a separate connection to the backend using a different HTTP version.

For example:
- Browser to CDN: HTTP/3.
- CDN to origin: HTTP/1.1 or HTTP/2.
- Backend to PostgreSQL: PostgreSQL protocol over TCP.

Protocol negotiation happens on individual connections, not automatically across the entire application.

## 11. Common interview misconceptions

**"HTTP/2 eliminates head-of-line blocking."**

Not completely. It eliminates HTTP/1.1's request/response blocking through multiplexing, but TCP packet loss can still block all streams sharing that TCP connection.

**"HTTP/3 uses UDP, so it is unreliable."**

Incorrect. QUIC implements reliability, retransmission, flow control and congestion control over UDP.

**"HTTPS means HTTP/3."**

Incorrect. HTTPS can use HTTP/1.1, HTTP/2 or HTTP/3.

**"TLS only encrypts data."**

TLS also provides integrity protection and authentication.

**"HTTP/2 always uses exactly one connection."**

HTTP/2 can multiplex many streams over one connection, but clients may establish more than one connection depending on requirements and implementation.

**"The browser and backend must use the same HTTP version."**

Not necessarily. A proxy or CDN can terminate one protocol connection and establish another protocol connection upstream.

## 12. Interview summary

- **HTTP/1.1:** Persistent TCP connections allow reuse, but requests on a connection are not independently multiplexed.
- **HTTP/2:** Binary framing, multiplexed streams and HPACK header compression over TCP.
- **HTTP/3:** HTTP over QUIC/UDP, with independent streams and QPACK header compression.
- **QUIC:** Reliable, secure transport built over UDP; integrates TLS 1.3 and supports connection migration.
- **TLS:** Provides confidentiality, integrity and authentication.
- **HTTPS:** HTTP secured using TLS.
- **ALPN:** Negotiates the application protocol during TLS setup.
- **QPACK:** HTTP/3 header compression.
- **TCP head-of-line blocking:** Lost TCP bytes can hold up all HTTP/2 streams sharing a connection.
- **QUIC stream independence:** Loss affecting one stream does not inherently block delivery on unrelated streams.
- **Ports:** HTTP commonly uses TCP 80; HTTPS commonly uses TCP 443, while HTTP/3 uses UDP 443.

**Remember the progression:**
- HTTP/1.1 improved connection reuse.
- HTTP/2 improved request concurrency through multiplexing.
- HTTP/3 improved transport-level independence through QUIC.
- HTTPS secures HTTP communication using TLS.

## References

### HTTP specifications

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)

### Transport and security specifications

- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html)
- [RFC 9001 — Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001.html)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [RFC 7301 — Application-Layer Protocol Negotiation (ALPN)](https://www.rfc-editor.org/rfc/rfc7301.html)
- [RFC 9204 — QPACK: Field Compression for HTTP/3](https://www.rfc-editor.org/rfc/rfc9204.html)
- [RFC 7838 — HTTP Alternative Services](https://www.rfc-editor.org/rfc/rfc7838.html)
