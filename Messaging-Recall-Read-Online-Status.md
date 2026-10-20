# Messaging: Recall, Read Receipts & Presence

[中文](消息能力：撤回、已读与在线状态) | **English**

Beyond basic send/receive, the SDK also supports message recall, read receipts, presence notifications, and friend/group-related notification events. The server-side processing is done by [gim-sdk-java](https://github.com/gogym/gim-sdk-java); the SDK provides builder methods and event callbacks.

---

## 1. Message Recall

**Initiate recall (cmd=15 `MsgRecallRequest`):**

```dart
service.send(PacketCodec.buildMsgRecallReq(
  msgId,                    // ID of the message to recall
  conversationId,
  chatType,                 // 1 = 1:1, 2 = group
  requestId: uuid(),        // optional
  receiverId: 'user_002',   // required for 1:1 (server pushes the recall notify directly to the peer); leave empty for group
));
```

**Receive the recall notification (cmd=16 `MsgRecallNotify`):**

```dart
@override
void onMessageRecalled(Packet packet) {
  final notify = PacketCodec.parseMsgRecallNotify(packet);
  // Mark the local message with this msgId as "recalled"
}
```

> Recall validation (msgId ownership, sender identity) happens on the server; if valid, it broadcasts `MSG_RECALL_NOTIFY` to the peer or the whole group.

---

## 2. Read Receipts

**Send read (cmd=14 `ReadReceipt`):**

```dart
service.send(PacketCodec.buildReadReceipt(
  conversationId,
  lastReadMsgId,
  receiverId: 'user_002',   // required for 1:1 (server forwards directly to the original sender); leave empty for group
));
```

**Receive read (as the sender):**

```dart
@override
void onMessageRead(Packet packet) {
  final receipt = PacketCodec.parseReadReceipt(packet);
  // Mark all messages in this conversation with ID <= lastReadMsgId as "read"
}
```

> 1:1 read receipts are routed by the server directly to the original sender; group read receipts go through server-side business processing — clients typically only handle the 1:1 case.

---

## 3. Delivery Ack (Recap)

The receiver replies with `DeliveryAck` (cmd=13) inside `onMessageReceived`; the sender sees it in `onMessageDelivered` and shows "delivered". See [1:1 & Group Chat](Messaging-Single-and-Group-Chat#4-sending-status-the-three-phase-ack).

---

## 4. Presence Notification (cmd=20 `OnlineStatusNotify`)

The server pushes `OnlineStatusNotify` (`userId`, `status`, `device`) to subscribers when users go online/offline. The SDK splits it into two callbacks by `status`:

```dart
@override
void onUserOnline(Packet packet) {
  final n = PacketCodec.parseOnlineStatusNotify(packet);   // status == 1
  // Update friend presence
}

@override
void onUserOffline(Packet packet) {
  final n = PacketCodec.parseOnlineStatusNotify(packet);   // status == 0
}
```

> Routing logic lives in `GimImService._dispatchToListener`: `status==1` → `onUserOnline`, otherwise `onUserOffline`.

---

## 5. Friend & Group Notifications

| Event | cmd | Callback | Parse method | Key fields |
|------|-----|------|---------|---------|
| Friend request | 30 | `onFriendRequest` | `parseFriendRequestNotify` | Requester, verification message |
| Friend status changed | 31 | `onFriendStatusChanged` | `parseFriendStatusNotify` | status: 1=accepted 2=rejected |
| Group member changed | 40 | `onGroupMemberChanged` | `parseGroupMemberNotify` | Action: 1 joined 2 left 3 kicked 4 invited |
| Group info/event | 41 | `onGroupNotify` | `parseGroupNotify` | action: 1 info changed 2 announcement 3 group mute 4 member mute 5 role 6 ownership transfer |
| Group join request | 42 | `onGroupJoinRequest` | `parseGroupJoinRequestNotify` | 0 pending 1 approved 2 rejected |

```dart
@override
void onGroupNotify(Packet packet) {
  final notify = PacketCodec.parseGroupNotify(packet);
  // Refresh group profile / mute state / owner etc. based on notify.action
}
```

> These notifications exist to **drive client refreshes** (friend list, group members, group settings). Persisting business data remains the integrator's job.

---

## 6. Summary

- **Recall / read / delivery** are three independent receipt chains (cmd 13/14/15/16); the SDK provides builders + matching callbacks.
- **Presence** splits into `onUserOnline` / `onUserOffline`, routed automatically by `status`.
- **Friend / group notifications** (cmd 30~42) are server event broadcasts — refresh your UI accordingly; no validation or storage is done for you.

---

Previous: [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect) · Next: [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)
