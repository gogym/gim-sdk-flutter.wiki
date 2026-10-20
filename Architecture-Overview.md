# Architecture Overview

[中文](架构概览) | **English**

GIM Flutter SDK is a **pure client-side communication SDK**: it encapsulates connection management, protocol codec, heartbeat/reconnect, event dispatch, and WebRTC signaling/media management needed to talk to the [gim-sdk-java](https://github.com/gogym/gim-sdk-java) server, so business code only deals with events and UI at the top layer.

---

## Layered Design

```
┌──────────────────────────────────────────────────────────────┐
│                 Integrating App's Business Code               │
│   ImEventListener impl · RtcEngineCallback · UI rendering    │
├──────────────────────────────────────────────────────────────┤
│  service layer     GimImService (single public entry)        │
│                    ├─ Connection lifecycle: connect/disconnect│
│                    ├─ Sending exit: send(Packet)             │
│                    └─ Event dispatch: route by cmd to         │
│                       ImEventListener                        │
├──────────────────────────────────────────────────────────────┤
│  spi layer         ImEventListener (overridable base class)  │
├──────────────────────────────────────────────────────────────┤
│  rtc layer         RtcEngine (1:1 session state machine)     │
│                    GroupRtcEngine (group call: Mesh/SFU)     │
│                    MeshGroupTransport / SfuGroupTransport    │
├──────────────────────────────────────────────────────────────┤
│  core layer        ImClient (TCP connect/reconnect/rw)       │
│                    FrameCodec (Varint32 framing, handles     │
│                    TCP coalescing/splitting)                 │
│                    HeartbeatManager (scheduling + timeout)   │
│                    ImConnectionState (state enum)            │
├──────────────────────────────────────────────────────────────┤
│  protocol / model  Packet · Cmd · ContentType · DeviceType   │
│                    PacketCodec (build / parse / codec)       │
│                    ImConfig (connection & heartbeat config)  │
└──────────────────────────────────────────────────────────────┘
                              │ TCP Socket
                              ▼
                   GIM IM Server (gim-sdk-java)
```

---

## Layer Responsibilities

### protocol / model — Protocol & Config

| Class | File | Responsibility |
|----|------|------|
| `Packet` etc. | `protocol/ImProto.pb.dart` | protoc-generated message definitions (`Packet`/`ChatMessage`/`RtcSignal`/`RtcGroup` …) |
| `Cmd` | `protocol/cmd.dart` | Command-number constants + `nameOf` debug names, aligned with Java `Cmd.java` |
| `ContentType` | `protocol/content_type.dart` | Message content types (text/image/audio/…/call record) |
| `DeviceType` | `protocol/device_type.dart` | Device type (mobile/desktop/web/pad), used for multi-device kick |
| `PacketCodec` | `protocol/packet_codec.dart` | Build/parse business messages + Protobuf serialization; maintains auto-increment `sequence` |
| `ImConfig` | `model/im_config.dart` | Connection, heartbeat, reconnect parameters |

### core — Communication Engine

| Class | Responsibility |
|----|------|
| `ImClient` | TCP socket connect/disconnect/reconnect, first-packet bind, kick handling, `onData` decode loop, exponential-backoff reconnect, background pause |
| `FrameCodec` | Varint32 length-prefixed framing, matching the server's Netty `ProtobufVarint32FrameDecoder/Encoder`; handles TCP coalescing/splitting |
| `HeartbeatManager` | Periodic heartbeat sending, timeout detection triggers reconnect |
| `ImConnectionState` | `disconnected/connecting/connected/authenticated/reconnecting` |

### service / spi — Public Entry & Events

| Class | Responsibility |
|----|------|
| `GimImService` | Aggregates `ImClient`, exposes `connect/send/disconnect/dispose`; dispatches received `Packet`s by `cmd`; exposes connection state via `ValueNotifier` |
| `ImEventListener` | Event listener base class (plain class with empty defaults) covering messages/presence/friends/groups/RTC/kick/bind failure |

### rtc — Audio & Video

| Class | Responsibility |
|----|------|
| `RtcEngine` | Complete 1:1 call signaling state machine (offer/answer/ICE/media toggles), media via `flutter_webrtc` |
| `GroupRtcEngine` | Group call lifecycle signaling (cmd=51) + transport-layer strategy selection |
| `GroupMediaTransport` | Media transport abstraction; two implementations: `MeshGroupTransport` (P2P) / `SfuGroupTransport` (LiveKit) |

---

## Key Design Trade-offs

1. **Thin communication layer**: `GimImService` exposes only `send(Packet)` as the sending exit; message content is built by `PacketCodec`, and the SDK never interprets business semantics. Conversation storage, unread counts, message dedup, and UI are entirely the integrator's job.
2. **Signaling separated from media**: the IM signaling channel only carries SDP / ICE / lifecycle events; actual A/V media flows over WebRTC (P2P or SFU), never through the TCP long connection.
3. **Engines don't own the channel**: `RtcEngine` / `GroupRtcEngine` **never send signaling directly** — they hand `Packet`s to you via `onSendSignal`, and you send them through `service.send`; incoming signaling is forwarded from `ImEventListener.onRtcSignal` / `onRtcGroup` into `engine.handleSignal`. This fully decouples the RTC modules from the connection implementation.
4. **Observable state**: connection state is exposed as `ValueNotifier<ImConnectionState>`, usable directly with `ValueListenableBuilder` to drive UI without any state-management framework.

---

## Data Flow Example: Receiving a Message

```
Server Packet
   │ TCP
   ▼
ImClient._onData          ← FrameCodec extracts complete frames
   │ PacketCodec.decode    ← Protobuf deserialization into Packet
   ▼
ImClient._handlePacket → onPacket callback
   │
   ▼
GimImService._onPacket
   │ _dispatchToListener (callback chosen by packet.cmd)
   ▼
ImEventListener.onMessageReceived(packet)
   │ PacketCodec.parseChatMessage(packet)
   ▼
Integrator business logic (persist / refresh UI / reply DeliveryAck)
```

---

Previous: [Quick Start](Quick-Start) · Next: [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
