# 核心概念：Packet 与协议编解码

GIM 采用「**统一信封 `Packet` + 按 `cmd` 解析 `body`**」的协议模型。路由与协议层只关心 `Packet` 的 `cmd`，业务语义封装在 `body`（一段 Protobuf 序列化的字节）里，按 `cmd` 反序列化为对应的 message。协议与 [gim-sdk-java](https://github.com/gogym/gim-sdk-java) 完全对齐。

---

## 1. Packet 统一信封

| 字段 | 类型 | 说明 |
|------|------|------|
| `cmd` | `int32` | 命令类型，决定 `body` 的解析方式（见 `Cmd`） |
| `sequence` | `int64` | 客户端消息序号，用于去重与 ACK 关联；断线重连时 `PacketCodec.resetSequence()` 重置 |
| `requestId` | `string` | 请求唯一 ID（客户端生成 UUID），幂等 + ServerAck 匹配 |
| `timestamp` | `int64` | 时间戳（毫秒） |
| `body` | `bytes` | 业务消息体，按 `cmd` 反序列化 |

`PacketCodec` 封装了所有 `Packet` 的创建、解析与 Protobuf 编解码，是协议层唯一对外工具类。

```dart
// 通用构建
final packet = PacketCodec.create(
  Cmd.singleChatMsg,
  requestId: 'req-001',
  body: ChatMessage()..senderId = 'user_001'..content = 'hi',
);

// 序列化为字节 / 从字节还原（SDK 内部收发已自动完成）
final bytes = PacketCodec.encode(packet);
final parsed = PacketCodec.decode(bytes);
```

---

## 2. Cmd 命令号段

`Cmd` 常量与 Java 服务端 `Cmd.java` 一一对应：

| 号段 | 范围 | 命令 |
|------|------|------|
| 连接管理 | 1 ~ 9 | `bindReq`=1 / `bindResp`=2 / `heartbeatReq`=3 / `heartbeatResp`=4 / `kickNotify`=5 |
| 聊天消息 | 10 ~ 19 | `singleChatMsg`=10 / `groupChatMsg`=11 / `serverAck`=12 / `deliveryAck`=13 / `readReceipt`=14 / `msgRecallReq`=15 / `msgRecallNotify`=16 |
| 在线状态 | 20 ~ 29 | `onlineStatusNotify`=20 |
| 好友通知 | 30 ~ 39 | `friendRequestNotify`=30 / `friendStatusNotify`=31 |
| 群组通知 | 40 ~ 49 | `groupMemberNotify`=40 / `groupNotify`=41 / `groupJoinRequestNotify`=42 |
| WebRTC 信令 | 50 ~ 59 | `rtcSignal`=50 / `rtcGroup`=51 |

调试时可用 `Cmd.nameOf(cmd)` 获取可读名称（如 `10 → SINGLE_CHAT_MSG`）。

---

## 3. 帧编码格式（Varint32）

底层由 `FrameCodec`（`lib/core/frame_codec.dart`）实现，对齐服务端 Netty 的 `ProtobufVarint32FrameDecoder/Encoder`：

```
[ length (varint32) ][ payload (length 字节，Protobuf 序列化的 Packet) ]
```

- `length`：payload 字节数（不含 length 自身），采用 Little-Endian varint32 变长编码；
- `payload`：`Packet.writeToBuffer()` 的结果。

`FrameCodec.decode` 支持**粘包 / 拆包**：数据不足时返回 `null` 等待更多字节，`ImClient._onData` 用 `BytesBuilder` 缓冲并循环解码所有完整帧。

> 接入方**无需关心帧编解码**，`ImClient` 已内部封装。

---

## 4. 主要业务消息体

### ChatMessage（cmd=10/11）

| 字段 | 说明 |
|------|------|
| `msgId` | 服务端分配的消息 ID（下行时填充） |
| `chatType` | 1-单聊 2-群聊（`buildSingleChatMsg`/`buildGroupChatMsg` 自动设置） |
| `senderId` / `receiverId` | 发送者 / 接收者（群聊 `receiverId` 为 groupId） |
| `contentType` | 内容类型（见 `ContentType`） |
| `content` | 文本或 JSON 字符串 |
| `conversationId` | 会话 ID |
| `ext` | 扩展字段 `map<string,string>` |

### ServerAck（cmd=12）

`clientRequestId`、`serverMsgId`、`code`（0=成功）、`serverTime`。客户端按 `clientRequestId` 幂等匹配本地待发送消息。

### DeliveryAck / ReadReceipt / MsgRecall（cmd=13/14/15/16）

- `buildDeliveryAck(msgId, senderId)` — 接收方回执送达；
- `buildReadReceipt(conversationId, lastReadMsgId, {receiverId})` — 单聊必传 `receiverId`，服务端直接转发原发送者；群聊留空；
- `buildMsgRecallReq(msgId, conversationId, chatType, {requestId, receiverId})` — 撤回请求，服务端下发 `MsgRecallNotify`。

### OnlineStatusNotify（cmd=20）

`userId`、`status`（1=上线 / 0=下线）、`device`。

### RtcSignal（cmd=50）/ RtcGroup（cmd=51）

音视频信令，详见 [WebRTC：1:1 通话](WebRTC：1对1通话) 与 [群视频通话](WebRTC：群视频通话)。

---

## 5. ContentType 内容类型

| 枚举 | value | 说明 | 推送文本 |
|------|-------|------|---------|
| `text` | 1 | 文字 | `[消息]` |
| `image` | 2 | 图片 | `[图片]` |
| `audio` | 3 | 语音 | `[语音]` |
| `video` | 4 | 视频 | `[视频]` |
| `file` | 5 | 文件 | `[文件]` |
| `location` | 6 | 位置 | `[位置]` |
| `custom` | 7 | 自定义 | `[自定义消息]` |
| `callRecord` | 8 | 通话记录 | `[通话记录]` |

> 非文本类型（图片/文件/位置等）的 `content` 建议存 JSON 字符串（文件 URL、位置坐标等），资源上传由业务方完成。

---

## 6. PacketCodec 方法总览

**构建（发送）：**

| 方法 | 用途 |
|------|------|
| `buildSingleChatMsg(...)` | 单聊消息（chatType=1） |
| `buildGroupChatMsg(...)` | 群聊消息（chatType=2） |
| `buildDeliveryAck(msgId, senderId)` | 送达 ACK |
| `buildReadReceipt(convId, lastReadMsgId, {receiverId})` | 已读回执 |
| `buildMsgRecallReq(msgId, convId, chatType, {...})` | 撤回请求 |
| `buildRtcGroup(...)` | 群通话信令（cmd=51） |
| `create(cmd, {sequence, requestId, body, chatType})` | 通用构建 |
| `createEmpty(cmd)` | 无 body Packet |

> `buildBindReq` / `buildHeartbeatReq` 由 SDK 内部自动调用。

**解析（接收）：**

`parseChatMessage` / `parseServerAck` / `parseDeliveryAck` / `parseReadReceipt` / `parseMsgRecallNotify` / `parseOnlineStatusNotify` / `parseFriendRequestNotify` / `parseFriendStatusNotify` / `parseGroupMemberNotify` / `parseGroupNotify` / `parseGroupJoinRequestNotify` / `parseRtcSignal` / `parseRtcGroup` / `parseBindResponse` / `parseKickNotify`；或用 `parseBody(packet)` 按 cmd 动态解析。

**序列号：** `nextSequence()` / `resetSequence()`（重连时 SDK 内部自动重置）。

---

## 7. 关于生成的 `.pb.dart`

`lib/protocol/ImProto.pb.dart`、`.pbenum.dart`、`.pbjson.dart`、`.pbserver.dart` 由 `ImProto.proto` 经 `protoc --dart_out=grpc:` 生成，文件顶部标注「generated file - do not edit」。修改协议请改 `.proto` 并重新生成，**不要手改生成文件**（这些文件未附加 Apache 头，以免被覆盖丢失）。

---

上一篇：[架构概览](架构概览) · 下一篇：[核心概念：连接与认证](核心概念：连接与认证)
