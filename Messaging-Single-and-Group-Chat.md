# Messaging: 1:1 & Group Chat

[中文](消息能力：单聊与群聊) | **English**

GIM Flutter SDK's chat capabilities revolve around `ChatMessage` (cmd=10 for 1:1 / cmd=11 for group): built via `PacketCodec`, sent through `GimImService.send`, received via `ImEventListener`. Server-side routing, delivery, and offline handling are provided by [gim-sdk-java](https://github.com/gogym/gim-sdk-java) — the SDK only handles codec and transport.

---

## 1. Sending a 1:1 Message

```dart
final packet = PacketCodec.buildSingleChatMsg(
  requestId: uuid(),            // unique client ID, for idempotency + ServerAck correlation
  senderId: 'user_001',
  receiverId: 'user_002',       // for 1:1 chat this is the peer's userId
  contentType: ContentType.text.value,
  content: 'Hello',
  conversationId: 'conv_001',   // optional
  ext: {'key': 'value'},        // optional extension
);
service.send(packet);
```

> `buildSingleChatMsg` sets `chatType = 1` automatically.

---

## 2. Sending a Group Message

```dart
service.send(PacketCodec.buildGroupChatMsg(
  requestId: uuid(),
  senderId: 'user_001',
  receiverId: 'group_100',      // for group chat receiverId is the groupId
  contentType: ContentType.text.value,
  content: 'Hi everyone',
));
```

> `buildGroupChatMsg` sets `chatType = 2` automatically.

---

## 3. Receiving Messages

```dart
class MyListener extends ImEventListener {
  @override
  void onMessageReceived(Packet packet) {
    final msg = PacketCodec.parseChatMessage(packet);
    // msg.chatType: 1 = 1:1 / 2 = group
    // msg.senderId / msg.content / msg.contentType / msg.ext
    // persist, refresh conversation list & unread, reply delivery ACK
  }
}
```

`GimImService` routes both 1:1 (cmd=10) and group (cmd=11) messages into `onMessageReceived`; distinguish them via `msg.chatType`.

---

## 4. Sending Status: The Three-Phase ACK

| Phase | cmd | Callback | Meaning |
|------|-----|------|------|
| Server received | 12 | `onMessageSent` | `ServerAck` arrived; `code==0` means success, carries the authoritative `serverMsgId` |
| Delivered to peer | 13 | `onMessageDelivered` | `DeliveryAck` arrived — show "delivered" |
| Read by peer | 14 | `onMessageRead` | `ReadReceipt` arrived — show "read" |

**Recommended send → ServerAck matching flow:**

```dart
// 1. Track the pending local message by requestId
final requestId = uuid();
_localPending[requestId] = localMessage;

// 2. Send
service.send(PacketCodec.buildSingleChatMsg(
  requestId: requestId, /* ... */));

// 3. Match idempotently by clientRequestId in the callback
@override
void onMessageSent(Packet packet) {
  final ack = PacketCodec.parseServerAck(packet);
  if (ack.code == 0) {
    final local = _localPending.remove(ack.clientRequestId);
    // Replace the local temp ID with ack.serverMsgId
  }
}
```

**Receiver confirms delivery:**

```dart
@override
void onMessageReceived(Packet packet) {
  final msg = PacketCodec.parseChatMessage(packet);
  service.send(PacketCodec.buildDeliveryAck(msg.msgId, msg.senderId));
}
```

---

## 5. Non-Text Messages

For image/voice/video/file/location etc., the SDK only shuttles the `content` string. Convention:

1. The integrator **uploads the resource to the business server first** (files, recordings, images, etc.);
2. Organize the returned URL / duration / width & height / coordinates into a **JSON string** as `content`;
3. Set `contentType` accordingly (`image`=2 / `audio`=3 / `video`=4 / `file`=5 / `location`=6 / `custom`=7 / `callRecord`=8).

```dart
service.send(PacketCodec.buildSingleChatMsg(
  requestId: uuid(),
  senderId: 'user_001',
  receiverId: 'user_002',
  contentType: ContentType.image.value,
  content: '{"url":"https://.../a.jpg","w":1080,"h":720}',
));
```

---

## 6. Caveats

- **Send only after auth**: `send` silently drops (log only) while disconnected; check `service.isAuthenticated` before sending.
- **Business boundaries**: conversation lists, unread counts, message dedup (by `requestId`/`sequence`), and local storage are all the integrator's responsibility — the SDK never persists anything.
- **Offline messages**: when the receiver is offline the server handles it (offline push/storage); the SDK side needs no involvement.

---

Previous: [Core Concept: Event Listener](Core-Concept-Event-Listener) · Next: [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
