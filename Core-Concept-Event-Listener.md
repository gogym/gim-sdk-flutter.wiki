# Core Concept: Event Listener (ImEventListener)

[中文](核心概念：事件监听) | **English**

`ImEventListener` (`lib/spi/im_event_listener.dart`) is the SDK's **event extension point**, the Flutter counterpart to the Java server's SPI mechanism. Integrators extend it to receive all downstream events.

> It is deliberately a **plain class rather than an abstract class**: every method has a default empty implementation, so you **only override the callbacks you care about**.

---

## 1. Usage

```dart
class MyImEventListener extends ImEventListener {
  @override
  void onMessageReceived(Packet packet) {
    final msg = PacketCodec.parseChatMessage(packet);
    // persist, refresh UI, reply delivery ACK...
  }

  @override
  void onKicked(int code, String message) {
    // guide re-login
  }
}

// Register (multiple allowed, events dispatched in order)
service.addEventListener(MyImEventListener());
// Remove
service.removeEventListener(listener);
```

---

## 2. Event Routing Mechanism

`GimImService._dispatchToListener` automatically routes by `packet.cmd` to the matching callback — **you never switch on cmd manually**. Parse the received `Packet`'s body with `PacketCodec.parseXxx(packet)`.

---

## 3. Complete Callback List

| Callback | Trigger | cmd | Parse method |
|----------|---------|---------|---------|
| `onMessageReceived(packet)` | New message (1:1/group) | 10 / 11 | `parseChatMessage` |
| `onMessageSent(packet)` | Server received it (ServerAck) | 12 | `parseServerAck` |
| `onMessageDelivered(packet)` | Delivered to peer (DeliveryAck) | 13 | `parseDeliveryAck` |
| `onMessageRead(packet)` | Message read (ReadReceipt) | 14 | `parseReadReceipt` |
| `onMessageRecalled(packet)` | Message recalled | 16 | `parseMsgRecallNotify` |
| `onUserOnline(packet)` | User came online | 20 (status=1) | `parseOnlineStatusNotify` |
| `onUserOffline(packet)` | User went offline | 20 (status=0) | `parseOnlineStatusNotify` |
| `onFriendRequest(packet)` | Friend request notification | 30 | `parseFriendRequestNotify` |
| `onFriendStatusChanged(packet)` | Friend status changed | 31 | `parseFriendStatusNotify` |
| `onGroupMemberChanged(packet)` | Group membership changed | 40 | `parseGroupMemberNotify` |
| `onGroupNotify(packet)` | Group info/event notification | 41 | `parseGroupNotify` |
| `onGroupJoinRequest(packet)` | Group join request | 42 | `parseGroupJoinRequestNotify` |
| `onRtcSignal(packet)` | WebRTC signal (1:1 / Mesh media) | 50 | `parseRtcSignal` |
| `onRtcGroup(packet)` | WebRTC group call signal | 51 | `parseRtcGroup` |
| `onKicked(code, message)` | Kicked offline | 5 | — |
| `onConnectionStateChanged(state)` | Connection state changed | — | — |
| `onBindFailed(code, message)` | Bind authentication failed | 2 (code≠0) | — |

> `onlineStatusNotify` is routed to `onUserOnline` / `onUserOffline` based on the `status` value — see `GimImService._dispatchToListener`.

---

## 4. Typical Callback Examples

```dart
class MyImEventListener extends ImEventListener {
  final GimImService service;
  MyImEventListener(this.service);

  @override
  void onMessageReceived(Packet packet) {
    final msg = PacketCodec.parseChatMessage(packet);
    // persist / update conversation / refresh unread
    // Receiver confirms delivery
    service.send(PacketCodec.buildDeliveryAck(msg.msgId, msg.senderId));
  }

  @override
  void onMessageSent(Packet packet) {
    final ack = PacketCodec.parseServerAck(packet);
    if (ack.code == 0) {
      // Replace local temp ID with ack.serverMsgId; mark message "sent"
    }
  }

  @override
  void onMessageRead(Packet packet) {
    final receipt = PacketCodec.parseReadReceipt(packet);
    // Update "read" markers
  }

  @override
  void onGroupMemberChanged(Packet packet) {
    final notify = PacketCodec.parseGroupMemberNotify(packet);
    // Refresh the group member list
  }
}
```

---

## 5. Bridging to the RTC Engines

RTC signaling callbacks are just the **entry point** — the SDK doesn't own your call state machine. Forward signals into `RtcEngine` / `GroupRtcEngine`:

```dart
class MyImEventListener extends ImEventListener {
  @override
  void onRtcSignal(Packet packet) {
    final signal = PacketCodec.parseRtcSignal(packet);
    // 1:1 call or group Mesh media signal — route to the right engine by callId
    rtcEngine.handleSignal(signal);
  }

  @override
  void onRtcGroup(Packet packet) {
    groupRtcEngine.handleGroupSignal(PacketCodec.parseRtcGroup(packet));
  }
}
```

See [WebRTC: 1:1 Call](WebRTC-One-to-One-Call) and [Group Video Call](WebRTC-Group-Video-Call).

---

## 6. Multiple Listeners and Threading

- **Multiple** `ImEventListener`s are supported; events are dispatched in registration order;
- Callbacks fire on the Dart isolate's main event loop, so UI operations can run directly; for slow work (e.g. persistence) use async handling to avoid blocking dispatch.

---

Previous: [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth) · Next: [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat)
