# GIM IM SDK (Flutter) Documentation

[中文](Home) | **English**

Welcome to **GIM IM SDK (Flutter)** — a high-performance, production-ready Flutter IM **client** SDK built on TCP + Protobuf + Varint32 and fully aligned with the [gim-sdk-java](https://github.com/gogym/gim-sdk-java) server protocol.

## Introduction

GIM sinks the common IM client capabilities into the SDK. You only extend `ImEventListener` to handle events, use `PacketCodec` to build/parse `Packet`s, and connect/send through `GimImService` — and you get:

- Long-connection management (first-packet bind authentication, heartbeat, exponential-backoff reconnect, multi-device kick)
- Messaging (1:1 chat, group chat, recall, read receipts, delivery confirmation)
- Notifications (presence, friend requests/status, group member/group events/group join requests)
- WebRTC signaling & media (1:1 calls + group video calls, Mesh / SFU hybrid architecture)
- Foreground/background adaptation (paused reconnect in background, instant recovery on resume)

> The SDK only owns the **communication layer** — no database, conversation storage, unread counters, UUID generation, or UI logic.

### Modules

| Directory | Description |
|------|------|
| **lib/protocol** | Protobuf protocol definitions and codec: `Packet`, `Cmd`, `ContentType`, `DeviceType`, `PacketCodec` |
| **lib/core** | Core communication engine: `ImClient`, `FrameCodec`, `HeartbeatManager`, `ImConnectionState` |
| **lib/service** | `GimImService`: the single public service entry |
| **lib/spi** | `ImEventListener`: event listener base class |
| **lib/model** | `ImConfig`: connection configuration |
| **lib/rtc** | WebRTC capabilities: `RtcEngine` (1:1), `rtc/group` (group calls Mesh + SFU) |

## Documentation

- [Quick Start](Quick-Start)
- [Architecture Overview](Architecture-Overview)
- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- [Core Concept: Connection & Auth](Core-Concept-Connection-and-Auth)
- [Core Concept: Event Listener (ImEventListener)](Core-Concept-Event-Listener)
- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat)
- [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect)
- [Messaging: Recall, Read Receipts & Presence](Messaging-Recall-Read-Online-Status)
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call)
- [WebRTC: Group Video Call (Mesh + SFU)](WebRTC-Group-Video-Call)
- [Config Reference: ImConfig](Configuration-Reference-ImConfig)
- [Background & Foreground Lifecycle](Background-and-Foreground-Lifecycle)

## Requirements

| Component | Version |
|------|---------|
| **Dart SDK** | `>=3.0.0 <4.0.0` |
| **Flutter** | `>=3.0.0` |
| **protobuf** | ^6.0.0 |
| **flutter_webrtc** | `>=0.12.0 <2.0.0` |
| **livekit_client** | ^2.13.0 (group video SFU mode) |
| **Android minSdk** | ≥ 23 recommended (RTC only) |
| **iOS deployment target** | ≥ 12.0 recommended (RTC only) |

## Installation

```yaml
dependencies:
  gim_sdk_flutter:
    git:
      url: https://github.com/gogym/gim-sdk-flutter.git
      ref: main
```

Or use a local path:

```yaml
dependencies:
  gim_sdk_flutter:
    path: ../gim-sdk-flutter
```

```bash
flutter pub get
```

## Minimal Example

```dart
import 'package:gim_sdk_flutter/gim_im_sdk.dart';

final service = GimImService();
service.addEventListener(MyImEventListener());

await service.connect(ImConfig(
  host: '192.168.1.100',
  port: 3333,
  userId: 'user_001',
  token: 'jwt_token',
  device: DeviceType.mobile.value,
  deviceId: 'persisted-uuid',
));

service.send(PacketCodec.buildSingleChatMsg(
  requestId: 'req-001',
  senderId: 'user_001',
  receiverId: 'user_002',
  contentType: ContentType.text.value,
  content: 'Hello GIM!',
));
```

## License

Apache License 2.0, see [LICENSE](https://github.com/gogym/gim-sdk-flutter/blob/main/LICENSE) in the project root. Every source file starts with the Apache 2.0 header and author declaration.

## Author

**gogym** · <https://github.com/gogym> · <189155278@qq.com>
