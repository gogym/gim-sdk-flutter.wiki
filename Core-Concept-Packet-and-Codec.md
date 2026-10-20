# Core Concept: Packet & Protocol Codec

[中文](核心概念：Packet与协议编解码) | **English**

GIM uses a protocol model of "**unified `Packet` envelope + `body` parsed by `cmd`**". Routing and the protocol layer only care about the `cmd` field; business semantics are wrapped in `body` (a Protobuf-serialized byte blob) and deserialized per `cmd` into the corresponding message. The protocol is fully aligned with [gim-sdk-java](https://github.com/gogym/gim-sdk-java).

---

## 1. The Packet Unified Envelope

| Field | Type | Description |
|------|------|------|
| `cmd` | `int32` | Command type, determines how `body` is parsed (see `Cmd`) |
| `sequence` | `int64` | Client message sequence, used for dedup and ACK correlation; reset via `PacketCodec.resetSequence()` on reconnect |
| `requestId` | `string` | Unique request ID (client-generated UUID), idempotency + ServerAck matching |
| `timestamp` | `int64` | Timestamp in milliseconds |
| `body` | `bytes` | Business message body, deserialized by `cmd` |

`PacketCodec` wraps all `Packet` creation, parsing, and Protobuf encoding/decoding — the protocol layer's only public utility class.

```dart
// Generic construction
final packet = PacketCodec.create(
  Cmd.singleChatMsg,
  requestId: 'req-001',
  body: ChatMessage()..senderId = 'user_001'..content = 'hi',
);

// Serialize to bytes / restore from bytes (handled automatically inside the SDK)
final bytes = PacketCodec.encode(packet);
final parsed = PacketCodec.decode(bytes);
```

---

## 2. Cmd Number Ranges

`Cmd` constants map one-to-one to the Java server's `Cmd.java`:

| Range | Scope | Commands |
|------|------|------|
| 1 ~ 9 | Connection | `bindReq`=1 / `bindResp`=2 / `heartbeatReq`=3 / `heartbeatResp`=4 / `kickNotify`=5 |
| 10 ~ 19 | Chat messages | `singleChatMsg`=10 / `groupChatMsg`=11 / `serverAck`=12 / `deliveryAck`=13 / `readReceipt`=14 / `msgRecallReq`=15 / `msgRecallNotify`=16 |
| 20 ~ 29 | Presence | `onlineStatusNotify`=20 |
| 30 ~ 39 | Friend notifications | `friendRequestNotify`=30 / `friendStatusNotify`=31 |
| 40 ~ 49 | Group notifications | `groupMemberNotify`=40 / `groupNotify`=41 / `groupJoinRequestNotify`=42 |
| 50 ~ 59 | WebRTC signaling | `rtcSignal`=50 / `rtcGroup`=51 |

For debugging, `Cmd.nameOf(cmd)` returns a readable name (e.g. `10 → SINGLE_CHAT_MSG`).

---

## 3. Frame Encoding (Varint32)

Implemented by `FrameCodec` (`lib/core/frame_codec.dart`), aligned with the server's Netty `ProtobufVarint32FrameDecoder/Encoder`:

```
[ length (varint32) ][ payload (length bytes, a Protobuf-serialized Packet) ]
```

- `length`: payload byte count (excluding the length field itself), Little-Endian varint32 variable-length encoding;
- `payload`: the result of `Packet.writeToBuffer()`.

`FrameCodec.decode` handles **TCP coalescing/splitting**: it returns `null` when data is incomplete so more bytes can arrive; `ImClient._onData` buffers with a `BytesBuilder` and loops to decode all complete frames.

> Integrators **never need to touch frame codec** — it is fully encapsulated inside `ImClient`.

---

## 4. Main Business Message Bodies

### ChatMessage (cmd=10/11)

| Field | Description |
|------|------|
| `msgId` | Server-assigned message ID (populated on downstream messages) |
| `chatType` | 1 = 1:1, 2 = group (set automatically by `buildSingleChatMsg`/`buildGroupChatMsg`) |
| `senderId` / `receiverId` | Sender / receiver (for group chat `receiverId` is the groupId) |
| `contentType` | Content type (see `ContentType`) |
| `content` | Text or JSON string |
| `conversationId` | Conversation ID |
| `ext` | Extension map `map<string,string>` |

### ServerAck (cmd=12)

`clientRequestId`, `serverMsgId`, `code` (0 = success), `serverTime`. Clients match idempotently against pending local messages by `clientRequestId`.

### DeliveryAck / ReadReceipt / MsgRecall (cmd=13/14/15/16)

- `buildDeliveryAck(msgId, senderId)` — receiver confirms delivery;
- `buildReadReceipt(conversationId, lastReadMsgId, {receiverId})` — `receiverId` is required for 1:1 chat (the server forwards directly to the original sender); leave empty for group chat;
- `buildMsgRecallReq(msgId, conversationId, chatType, {requestId, receiverId})` — recall request; the server pushes `MsgRecallNotify`.

### OnlineStatusNotify (cmd=20)

`userId`, `status` (1 = online / 0 = offline), `device`.

### RtcSignal (cmd=50) / RtcGroup (cmd=51)

A/V signaling — see [WebRTC: 1:1 Call](WebRTC-One-to-One-Call) and [Group Video Call](WebRTC-Group-Video-Call).

---

## 5. ContentType Enumeration

| Enum | value | Description | Push text |
|------|-------|------|---------|
| `text` | 1 | Text | `[Message]` |
| `image` | 2 | Image | `[Image]` |
| `audio` | 3 | Voice | `[Voice]` |
| `video` | 4 | Video | `[Video]` |
| `file` | 5 | File | `[File]` |
| `location` | 6 | Location | `[Location]` |
| `custom` | 7 | Custom | `[Custom message]` |
| `callRecord` | 8 | Call record | `[Call record]` |

> For non-text types (image/file/location etc.), `content` should carry a JSON string (file URL, coordinates, etc.); resource uploading is done by the business side.

---

## 6. PacketCodec Method Overview

**Build (sending):**

| Method | Purpose |
|------|------|
| `buildSingleChatMsg(...)` | 1:1 chat message (chatType=1) |
| `buildGroupChatMsg(...)` | Group chat message (chatType=2) |
| `buildDeliveryAck(msgId, senderId)` | Delivery ACK |
| `buildReadReceipt(convId, lastReadMsgId, {receiverId})` | Read receipt |
| `buildMsgRecallReq(msgId, convId, chatType, {...})` | Recall request |
| `buildRtcGroup(...)` | Group call signaling (cmd=51) |
| `create(cmd, {sequence, requestId, body, chatType})` | Generic construction |
| `createEmpty(cmd)` | Packet without body |

> `buildBindReq` / `buildHeartbeatReq` are called automatically inside the SDK.

**Parse (receiving):**

`parseChatMessage` / `parseServerAck` / `parseDeliveryAck` / `parseReadReceipt` / `parseMsgRecallNotify` / `parseOnlineStatusNotify` / `parseFriendRequestNotify` / `parseFriendStatusNotify` / `parseGroupMemberNotify` / `parseGroupNotify` / `parseGroupJoinRequestNotify` / `parseRtcSignal` / `parseRtcGroup` / `parseBindResponse` / `parseKickNotify`; or use `parseBody(packet)` for dynamic parsing by cmd.

**Sequence:** `nextSequence()` / `resetSequence()` (reset automatically inside the SDK on reconnect).

---

## 7. About the Generated `.pb.dart` Files

`lib/protocol/ImProto.pb.dart`, `.pbenum.dart`, `.pbjson.dart`, `.pbserver.dart` are generated from `ImProto.proto` via `protoc --dart_out=grpc:` and marked "generated file - do not edit" at the top. To change the protocol, edit the `.proto` and regenerate — **never hand-edit generated files** (they intentionally carry no Apache header so regeneration doesn't lose it).

---

Previous: [Architecture Overview](Architecture-Overview) · Next: [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
