# WebSockets — Persistent, Bidirectional Communication

## 1. Why do we need WebSockets?

Ordinary HTTP follows a request/response model:

1. The client sends a request.
2. The server processes it.
3. The server sends a response.

The client normally has to initiate another request to receive later updates.

This is fine for ordinary REST APIs, but consider a chat application. Alice sends Bob a message. Bob should see it immediately, without refreshing the page or repeatedly asking the server whether a new message has arrived.

The problem is:

**How can the server send an update to the client as soon as something happens, without waiting for the client to make another HTTP request?**

There are several approaches:
- Polling.
- Long polling.
- Server-Sent Events (SSE).
- WebSockets.

## 2. Polling — repeatedly asking for updates

With polling, the client periodically asks the server whether anything has changed.

Example: every three seconds.

    Client                              Server

    Are there new messages? ---------->

                    <------------------ No new messages

              ... wait 3 seconds ...

    Are there new messages? ---------->

                    <------------------ No new messages

              ... wait 3 seconds ...

    Are there new messages? ---------->

                    <------------------ Yes, new message

### Limitations

Suppose 100,000 users are online and each polls every three seconds.

    100,000 / 3 = approximately 33,333 requests per second

That traffic occurs even if nobody sends a message.

Problems:
- Unnecessary requests when no updates exist.
- Additional application and network load.
- Updates may be delayed until the next polling interval.
- Repeated request/response overhead.

Polling is simple and can be perfectly acceptable when updates are infrequent and a small delay is fine.

## 3. Long polling — keeping an HTTP request open

Long polling reduces repeated empty responses.

The sequence:

1. Client sends an HTTP request asking for new messages.
2. Server holds the request open while waiting for an update.
3. When an update arrives, or a timeout occurs, the server sends a response.
4. The client immediately makes another request.

    Client                              Server

    GET /messages -------------------->
                                        Wait...
                                        Wait...
                                        New message arrives
                    <------------------ Response with message

    GET /messages -------------------->
                                        Wait...

This avoids repeatedly returning empty responses.

### Limitations

- A new HTTP request must be created after each response.
- The server must manage many waiting requests.
- Request/response and connection-management overhead remains.
- It is still fundamentally an HTTP request/response model.

Long polling is useful when server-initiated updates are needed but WebSockets are unavailable or unnecessary.

## 4. WebSockets — persistent, bidirectional communication

WebSockets establish a persistent connection between a client and a server.

Once established:
- The client can send data to the server at any time.
- The server can send data to the client at any time.
- Neither side has to wait for the other to initiate a new HTTP request.

This is called **full-duplex communication**.

Ordinary HTTP:

    Client                              Server

    Request --------------------------->
             <-------------------------- Response

    Request --------------------------->
             <-------------------------- Response

WebSocket:

    Client                              Server

             <=========================>
             <=========================>
             <=========================>
             <=========================>

Both sides can send whenever needed.

**Mental model:** HTTP is like making a call, asking a question, receiving an answer and hanging up. A WebSocket is like keeping a phone call open so either side can speak whenever needed.

## 5. How is a WebSocket connection established?

A classic WebSocket connection starts with an HTTP handshake and then switches to the WebSocket protocol.

Suppose a browser wants to connect to:

    wss://example.com/chat

### Step 1: Client sends an HTTP Upgrade request

The browser sends a request similar to:

    GET /chat HTTP/1.1
    Host: example.com
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Key: <random-key>
    Sec-WebSocket-Version: 13

Important headers:

- Upgrade: websocket — requests a protocol switch to WebSocket.
- Connection: Upgrade — indicates that the connection should be upgraded.
- Sec-WebSocket-Key — a random value used during handshake validation.
- Sec-WebSocket-Version — identifies the WebSocket protocol version.

### Step 2: Server accepts the upgrade

The server responds:

    HTTP/1.1 101 Switching Protocols
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Accept: <calculated-value>

The status code 101 means the server is switching protocols.

The server calculates Sec-WebSocket-Accept from the client's key using the procedure defined by the WebSocket specification.

### Step 3: Communication switches to WebSocket

After a successful handshake, the same underlying connection is used for WebSocket frames.

    Before handshake:
    HTTP request / response

    After successful handshake:
    WebSocket messages in both directions

The classic HTTP/1.1 Upgrade mechanism is the easiest way to understand the protocol. Modern WebSocket bootstrapping can also use HTTP/2's extended CONNECT mechanism.

### ws:// and wss://

| Scheme | Meaning | Typical port |
|---|---|---:|
| ws:// | WebSocket without TLS | 80 |
| wss:// | WebSocket protected using TLS | 443 |

Use wss:// in production browser applications so the communication is encrypted.

## 6. What is exchanged after the handshake? — WebSocket frames

WebSockets use frames to carry data.

TCP provides an ordered byte stream, not application-level message boundaries. WebSocket adds its own framing mechanism so the application can distinguish messages.

### Data frames

WebSockets support:

- **Text messages:** UTF-8 encoded text, often JSON.
- **Binary messages:** Raw binary data, useful for images, audio or other structured binary content.

Example chat message:

    {
      "type": "CHAT_MESSAGE",
      "conversationId": "123",
      "message": "Hey, how are you?"
    }

### Control frames

WebSockets also define control frames:

| Frame | Purpose |
|---|---|
| Ping | Check whether the other endpoint is responsive |
| Pong | Respond to a Ping |
| Close | Initiate or participate in closing the connection |

Ping/Pong is useful for detecting broken or inactive connections.

For example, a server can periodically send Ping frames. The client should respond with Pong. If the server does not receive a response within the configured timeout, it can treat the connection as unhealthy and clean it up.

The Close frame is used for the WebSocket closing handshake.

## 7. Dry run — delivering a chat message

Suppose Alice and Bob are using a chat application. Both have already established WebSocket connections.

    Alice's Browser
          |
          | WebSocket A
          |
          v
      Backend Server
          |
          | WebSocket B
          |
          v
      Bob's Browser

Alice sends Bob a message.

1. Alice sends a WebSocket message to the backend.
2. Backend validates and processes it.
3. Backend persists the message in the database.
4. Backend sends a WebSocket message to Bob.
5. Bob's browser receives it and updates the UI.

    Alice                  Backend                  Bob
      |                       |                       |
      |---- Send message ---->|                       |
      |                       |                       |
      |                       |---- Persist message   |
      |                       |                       |
      |                       |---- Push message ---->|
      |                       |                       |
      |                       |                 Display message

**WebSockets do not replace the database or business logic.** They provide the communication channel.

A common split:
- HTTP REST APIs: fetch conversation history, load profiles, create conversations, search messages.
- WebSockets: deliver new messages, typing indicators, presence updates and real-time notifications.

## 8. WebSockets vs. Polling vs. Long Polling vs. SSE

Server-Sent Events (SSE) is another alternative.

SSE allows a server to continuously send events to a browser over a persistent HTTP response. It is unidirectional: server to client. The browser's EventSource API supports automatic reconnection.

| Feature | Polling | Long polling | SSE | WebSockets |
|---|---|---|---|---|
| Connection model | Repeated HTTP requests | Repeated long-lived requests | Persistent HTTP response stream | Persistent connection |
| Server → client | On request | On held request | Yes | Yes |
| Client → server | On request | On request | Separate HTTP requests | Yes, on same connection |
| Bidirectional | No | No | No | Yes |
| Real-time efficiency | Low for frequent empty polls | Better than polling | Good for one-way updates | Good for two-way updates |
| Reconnection | New poll | New long poll | EventSource support | Application generally implements it |

### When should you choose which?

- **Polling:** updates are infrequent; simplicity matters more than immediate delivery.
- **Long polling:** need server-initiated updates but cannot or do not want to use WebSockets.
- **SSE:** server mostly sends updates and the client does not need a bidirectional channel. Examples: notifications, news feeds and live dashboards.
- **WebSockets:** both client and server frequently exchange data and low-latency interaction matters. Examples: chat, collaborative editing and multiplayer gaming.

Don't choose WebSockets just because a UI needs automatic updates. SSE can be simpler when updates only need to flow from server to client.

## 9. Production considerations

WebSocket connections are long-lived. This creates architectural concerns that differ from ordinary short HTTP requests.

### A. Load balancers must support WebSockets

When a browser establishes a WebSocket connection, the load balancer forwards the handshake to a backend server.

Suppose it selects Server A:

    Browser
       |
       v
    Load Balancer
       |
       v
    Server A

After the upgrade, the connection remains associated with Server A until it closes or fails.

The load balancer must:
- Support the WebSocket handshake/upgrade.
- Keep the upgraded connection open.
- Use appropriate idle timeouts.
- Handle connection closure and backend failures.

A reconnect may be routed to a different backend server. The application should not rely on the original in-memory connection state surviving a reconnect.

### B. How do multiple application servers communicate?

Consider:

- Alice is connected to Server A.
- Bob is connected to Server B.

    Alice                         Bob
      |                             |
      v                             v
    Server A                     Server B

Alice sends Bob a message. Server A receives it, but Bob's WebSocket connection exists on Server B.

Server A cannot directly write to Bob's local socket because that socket belongs to Server B.

One solution is a distributed messaging or Pub/Sub layer.

    Alice
      |
      v
    Server A
      |
      | Publish event
      v
    Redis Pub/Sub / Message Broker
      |
      | Subscriber receives event
      v
    Server B
      |
      | Write to Bob's local connection
      v
    Bob

Sequence:
1. Alice sends the message to Server A.
2. Server A validates and persists the message.
3. Server A publishes an event to the messaging layer.
4. Server B receives the event.
5. Server B locates Bob's active WebSocket connection.
6. Server B pushes the message to Bob.

Redis Pub/Sub is one possible implementation. A message broker or distributed event system can also be used.

**Important limitation:** Redis Pub/Sub is transient. It does not store messages for disconnected subscribers. If durable delivery is required, use persistence and an appropriate replay/recovery mechanism.

### C. Connection capacity and resource usage

A WebSocket connection consumes server resources, such as:
- An open socket / file descriptor.
- Memory for connection state.
- Incoming and outgoing buffers.
- Authentication and session information.
- Subscriptions or room membership.
- Network bandwidth.

Unlike a short HTTP request, a WebSocket connection may remain open for hours.

Plan for:
- Maximum concurrent connections.
- Memory consumption per connection.
- File descriptor limits.
- Network bandwidth and message throughput.
- Backpressure from slow clients.

For long-lived connections, load balancing may need to consider active connection counts and connection duration, not just the number of new requests.

### D. Heartbeats — Ping/Pong

A mobile device may lose network connectivity without immediately notifying the application.

The browser and server can temporarily believe the connection is still open.

A heartbeat can help detect this:

    Server                         Client

    PING -------------------------->
         <-------------------------- PONG

    PING -------------------------->
         <-------------------------- PONG

If the server does not receive a Pong within a configured timeout, it can mark the connection unhealthy and clean it up.

Heartbeat intervals should account for proxy and load-balancer idle timeouts.

### E. Reconnection and missed messages

Suppose Alice loses connectivity for 30 seconds. During that time, Bob sends five messages.

The old WebSocket connection is gone. A new connection does not automatically replay those five messages.

A recovery flow could be:

1. Client detects the disconnection.
2. Client reconnects using exponential backoff with jitter.
3. Client authenticates again.
4. Client restores its subscriptions.
5. Client fetches missed messages using a last-seen message ID or sequence number.
6. Client resumes real-time delivery.

**WebSockets provide a communication channel, not durable message storage or guaranteed delivery across disconnections.**

TCP provides reliable, ordered byte delivery while the connection is working. Application-level recovery is still required.

## 10. Security considerations

A WebSocket connection can remain active for a long time, so security must be considered throughout its lifetime.

**Use WSS:** encrypt communication using TLS.

**Authenticate the connection:** validate credentials during the handshake or use an appropriately designed authentication flow.

**Validate Origin:** for browser clients, check that the connection comes from an allowed origin. This helps defend against Cross-Site WebSocket Hijacking.

**Authorize messages:** authentication tells us who the user is; authorization determines whether the user can join a room, subscribe to a topic or perform an action.

**Validate payloads and rate-limit:** prevent abuse through oversized messages, malformed data or excessive message rates.

**Control connection counts:** prevent clients from opening an unreasonable number of connections.

The browser Origin header is useful for security checks, but non-browser clients can forge it. It is not a replacement for authentication.

## 11. System-design interview example — real-time chat

Suppose the interviewer asks: "Design a real-time chat application."

A reasonable starting architecture:

    Browser Clients
          |
          v
      Load Balancer
          |
       +--+--+
       |     |
       v     v
    Server A Server B
       |     |
       +--+--+
          |
          v
    Redis Pub/Sub / Broker
          |
          v
      PostgreSQL

Possible responsibilities:

| Component | Responsibility |
|---|---|
| WebSocket server | Maintains persistent client connections |
| Load balancer | Routes new connections and maintains long-lived connections |
| Redis Pub/Sub / broker | Distributes events between application instances |
| PostgreSQL | Persists chat messages and conversation history |
| HTTP REST APIs | Fetch history, create conversations, manage users |
| WebSocket | Delivers new messages and real-time events |

As requirements grow, introduce message ordering, delivery acknowledgments, offline message queues, room management and presence tracking.

Do not introduce all of this immediately. Start with the simplest architecture that satisfies the real-time requirement.

## 12. Interview summary

- **WebSocket:** persistent, bidirectional communication protocol.
- **Full duplex:** both client and server can send independently.
- **Classic handshake:** HTTP Upgrade request followed by 101 Switching Protocols.
- **ws://:** WebSocket without TLS; commonly port 80.
- **wss://:** WebSocket over TLS; commonly port 443.
- **Frames:** carry text, binary and control messages.
- **Ping/Pong:** heartbeat and connection-health mechanism.
- **Close frame:** participates in the WebSocket closing handshake.
- **Scaling:** long-lived connections consume resources; multiple servers need a way to distribute events.
- **Redis Pub/Sub:** one option to distribute events between WebSocket server instances; it is not durable storage.
- **Reconnection:** application responsibility.
- **Durable delivery:** requires persistence and recovery logic beyond the WebSocket connection.
- **SSE:** a simpler alternative when communication is primarily server-to-client.

**Remember:** WebSockets establish a persistent, bidirectional channel so either side can send data whenever needed. They do not, by themselves, provide message persistence or delivery guarantees across disconnections.

## References

- [RFC 6455 — The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html)
- [MDN — Writing WebSocket servers](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers)
- [MDN — EventSource API](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
- [MDN — Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
