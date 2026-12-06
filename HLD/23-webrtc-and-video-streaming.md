# WebRTC and Video Streaming — Real-Time Media vs. Scalable Video Delivery

## 1. Two different problems

Real-time audio/video calls and large-scale video playback may both show moving pictures, but their system requirements are different.

- **WebRTC:** enables low-latency, real-time audio, video and data communication between participants.
- **Video streaming (HLS / MPEG-DASH):** delivers recorded or live video efficiently to potentially very large audiences.

A useful distinction:

| Requirement | Typical approach |
|---|---|
| One-to-one video call | WebRTC |
| Interactive audio/video meeting | WebRTC |
| Live event watched by a large audience | HLS / MPEG-DASH |
| On-demand video playback | HLS / MPEG-DASH |

## 2. WebRTC — real-time communication

WebRTC (Web Real-Time Communication) is a set of browser and platform capabilities/protocols for exchanging audio, video and arbitrary data with low latency.

It is commonly used for:
- Video calls.
- Voice calls.
- Interactive meetings.
- Peer-to-peer data exchange.

### How does a WebRTC call get established?

A common misconception is that WebRTC simply connects two browsers directly. Before media can flow, the peers need to discover how to connect and exchange connection information.

A simplified flow:

1. Alice initiates a call.
2. Alice creates an SDP offer describing the media/session capabilities.
3. The offer is sent to Bob through a **signaling server**.
4. Bob creates an SDP answer and sends it back through signaling.
5. Both peers exchange ICE candidates, also through signaling.
6. ICE connectivity checks determine a viable network path.
7. Once connected, media can flow over the selected path.

    Alice                 Signaling Server                 Bob
      |                           |                          |
      |------ SDP offer --------->|------------------------->|
      |                           |                          |
      |<----- SDP answer ---------|<-------------------------|
      |                           |                          |
      |<------ ICE candidates exchanged -------------------->|
      |                           |                          |
      |========== Media connection established =============|

**SDP (Session Description Protocol):** describes the session, such as media types, codecs and connection-related information.

**ICE (Interactive Connectivity Establishment):** gathers and tests possible network paths so peers can find a working connection.

### What are STUN and TURN?

Direct peer-to-peer connectivity is not always possible because of NATs and firewalls.

- **STUN:** helps a peer discover its public-facing IP address and port mapping. This can help establish a direct connection.
- **TURN:** relays traffic through an intermediate server when a direct peer-to-peer path cannot be established.

    Direct path:
    Alice <=======================> Bob

    Relayed path:
    Alice <=====> TURN Server <=====> Bob

TURN is a fallback relay, not the same thing as the signaling server.

### What does the signaling server do?

WebRTC does not prescribe one specific signaling transport or server implementation. The application needs a way to exchange offers, answers and ICE candidates.

Signaling can be implemented using:
- WebSockets.
- HTTP-based APIs.
- Other application-specific communication mechanisms.

The signaling server helps peers find and negotiate with each other. It does not necessarily carry the actual audio/video media.

## 3. Why do group calls need a different architecture?

For a one-to-one call, a direct peer-to-peer connection can work well.

But imagine a call with 10 participants. If every participant sends media directly to every other participant, the number of peer connections grows quickly.

For N participants, a fully connected mesh has:

\[
\frac{N(N-1)}{2}
\]

peer-to-peer connections.

Each participant may also need to upload multiple copies of their media stream. This becomes expensive in bandwidth and processing.

Two common server-based approaches are:

### A. SFU — Selective Forwarding Unit

An SFU receives media streams from participants and selectively forwards them to other participants.

- It generally forwards streams without decoding and mixing every participant into one output.
- Participants upload their streams to the SFU.
- The SFU decides which streams to forward to which participants.
- It can select or adapt forwarded quality based on subscriptions and network conditions.

    Alice ----\
    Bob ------- > SFU ------> Participants
    Carol -----/

SFUs are widely used for scalable interactive group calls because they reduce the upload burden on each participant compared with a full mesh.

### B. MCU — Multipoint Control Unit

An MCU receives media from participants, decodes and combines/mixes it, then sends a composed output to participants.

- The server performs more media processing.
- Clients may receive a single combined stream.
- Server-side processing requirements are generally higher.

| Approach | What happens to media? | Main trade-off |
|---|---|---|
| P2P mesh | Participants send streams directly to one another | Simple for small calls; connection and upload costs grow with participants |
| SFU | Server selectively forwards participant streams | Scalable forwarding, but clients may receive multiple streams |
| MCU | Server mixes streams into a composed output | Simpler client-side stream handling, more server processing |

For an SDE-2 system-design discussion, understand the purpose and trade-offs of P2P, SFU and MCU. Codec internals and media-processing implementation are not the priority here.

## 4. Video streaming at scale — HLS and MPEG-DASH

Now consider a different problem:

A platform hosts a video that should be watched by millions of users across different devices and network speeds.

Sending one large video file directly from an application server is not an efficient delivery strategy.

A typical video-processing and delivery pipeline looks like this:

    Original video
          |
          v
      Ingestion
          |
          v
      Transcoding
          |
          v
    Segmenting into chunks
          |
          v
      Object Storage
          |
          v
         CDN
          |
          v
        Viewers

### Step 1: Ingestion

The platform receives the original uploaded or live video.

### Step 2: Transcoding / encoding

The original video is converted into multiple renditions with different resolutions and bitrates.

For example:
- 1080p — higher quality, higher bandwidth requirement.
- 720p — medium/high quality.
- 480p — lower bandwidth requirement.
- 360p — suitable for slower connections.

The exact renditions depend on the product and target devices.

### Step 3: Segmenting

Instead of delivering one huge file as a single unit, the video is split into small time-based segments.

For example, a video may be represented as a sequence of short segments for each available resolution.

### Step 4: Manifest and streaming protocol

Protocols such as **HLS (HTTP Live Streaming)** and **MPEG-DASH** provide a manifest/playlist describing the available renditions and media segments.

The player reads the manifest and requests the appropriate segments over HTTP.

### Step 5: Object storage and CDN

The encoded segments and manifests can be stored in object storage. A CDN caches and serves them from edge locations closer to viewers.

This reduces repeated requests to the origin and improves delivery latency and scalability.

## 5. Adaptive Bitrate Streaming (ABR)

A viewer's network conditions can change while watching a video.

For example:
- Initially, the user has a fast connection and can watch 1080p.
- Network quality deteriorates.
- The player switches to 720p or 480p.
- Network quality improves again, and the player can move back to a higher-quality rendition.

This is called **Adaptive Bitrate Streaming**.

The player chooses which rendition/segment to request based on factors such as:
- Available bandwidth.
- Buffer level.
- Playback conditions.
- Device capabilities and player strategy.

The goal is to balance video quality against smooth playback and avoid excessive buffering.

## 6. Why does a CDN matter here?

This connects directly to the CDN topic.

Popular video segments may be requested by thousands or millions of viewers. If every request reaches the origin storage/server, the origin becomes an unnecessary bottleneck.

With a CDN:

1. A viewer requests a video segment.
2. The request reaches a nearby CDN edge.
3. If the segment is cached, the edge serves it.
4. If it is not cached, the CDN fetches it from the origin and may cache it for later requests.

Video segments are particularly suitable for CDN caching because they are typically immutable once published, often allowing long cache lifetimes. Manifests for live streams may need shorter cache lifetimes because they change as new segments become available.

## 7. WebRTC vs. HLS / MPEG-DASH

| Dimension | WebRTC | HLS / MPEG-DASH |
|---|---|---|
| Primary use | Interactive real-time communication | Large-scale video playback |
| Latency goal | Very low | Usually higher; depends on configuration |
| Communication | Often bidirectional | Primarily one-way media delivery |
| Delivery | Peer-to-peer or via SFU/TURN infrastructure | HTTP-based segments and manifests |
| Scaling model | Signaling, media servers, SFU/TURN capacity | Object storage and CDN distribution |
| Typical examples | Video calls, meetings | On-demand video, large live broadcasts |

**Key intuition:** WebRTC optimizes for interaction and low latency. HLS/DASH optimize for reliable, scalable distribution of video to many viewers.

## 8. Interview-ready summary

- **WebRTC:** real-time, low-latency audio/video/data communication.
- **Signaling:** exchanges SDP offers/answers and ICE candidates; the application chooses how to implement it.
- **SDP:** describes session/media capabilities.
- **ICE:** discovers and tests possible network paths.
- **STUN:** helps discover public-facing network address information.
- **TURN:** relays media when a direct path cannot be established.
- **P2P mesh:** direct participant connections; becomes expensive as group size grows.
- **SFU:** selectively forwards participant streams.
- **MCU:** mixes participant streams into a composed output.
- **HLS / MPEG-DASH:** HTTP-based segmented video delivery.
- **Transcoding:** creates multiple resolutions/bitrates.
- **Manifest:** describes available renditions and segments.
- **Adaptive bitrate streaming:** adjusts quality based on playback/network conditions.
- **CDN:** caches and delivers video segments closer to viewers.

**Remember:** Use WebRTC when participants need to interact with very low latency. Use HLS/DASH with object storage and a CDN when the goal is to distribute video efficiently to a large audience.

## References

- [W3C — WebRTC: Real-Time Communication in Browsers](https://www.w3.org/TR/webrtc/)
- [MDN — WebRTC API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)
- [RFC 8445 — Interactive Connectivity Establishment (ICE)](https://www.rfc-editor.org/rfc/rfc8445.html)
- [RFC 8489 — Session Traversal Utilities for NAT (STUN)](https://www.rfc-editor.org/rfc/rfc8489.html)
- [RFC 8656 — Traversal Using Relays around NAT (TURN)](https://www.rfc-editor.org/rfc/rfc8656.html)
- [Apple — HTTP Live Streaming](https://developer.apple.com/streaming/)
- [MPEG-DASH — Information](https://www.mpeg.org/standards/MPEG-DASH/)
