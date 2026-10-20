# GIM IM SDK (Flutter) 使用文档

[**中文**](Home) | [English](Home-EN)

欢迎使用 **GIM IM SDK (Flutter)** —— 基于 TCP + Protobuf + Varint32 构建、开箱即用、与 [gim-sdk-java](https://github.com/gogym/gim-sdk-java) 服务端协议完全对齐的 Flutter IM **客户端** SDK。

## 简介

GIM 把 IM 客户端的通用能力沉淀到 SDK 内部，业务方只需继承 `ImEventListener` 处理事件、用 `PacketCodec` 构建/解析 `Packet`、通过 `GimImService` 连接与收发，即可获得：

- 长连接管理（首包绑定认证、心跳、指数退避重连、多端互踢）
- 消息收发（单聊、群聊、撤回、已读、送达确认）
- 通知能力（在线状态、好友申请/状态、群成员/群事件/入群申请）
- WebRTC 信令与媒体（1:1 通话 + 群视频通话，Mesh / SFU 混合架构）
- 前后台适配（后台暂停重连、回前台立即恢复）

> SDK 只负责**通信层**，不含数据库、会话存储、未读数、UUID 生成、UI 等业务逻辑。

### 模块说明

| 目录 | 说明 |
|------|------|
| **lib/protocol** | Protobuf 协议定义与编解码：`Packet`、`Cmd`、`ContentType`、`DeviceType`、`PacketCodec` |
| **lib/core** | 核心通信引擎：`ImClient`、`FrameCodec`、`HeartbeatManager`、`ImConnectionState` |
| **lib/service** | `GimImService`：对外唯一服务入口 |
| **lib/spi** | `ImEventListener`：事件监听基类 |
| **lib/model** | `ImConfig`：连接配置 |
| **lib/rtc** | WebRTC 能力：`RtcEngine`（1:1）、`rtc/group`（群通话 Mesh + SFU） |

## 文档目录

- [快速开始](快速开始)
- [架构概览](架构概览)
- [核心概念：Packet 与协议编解码](核心概念：Packet与协议编解码)
- [核心概念：连接与认证](核心概念：连接与认证)
- [核心概念：事件监听（ImEventListener）](核心概念：事件监听)
- [消息能力：单聊与群聊](消息能力：单聊与群聊)
- [消息能力：心跳与自动重连](消息能力：心跳与自动重连)
- [消息能力：撤回、已读与在线状态](消息能力：撤回、已读与在线状态)
- [WebRTC：1:1 通话](WebRTC：1对1通话)
- [WebRTC：群视频通话（Mesh + SFU）](WebRTC：群视频通话)
- [配置参考：ImConfig](配置参考：ImConfig)
- [前后台与生命周期](前后台与生命周期)

## 环境要求

| 组件 | 版本要求 |
|------|---------|
| **Dart SDK** | `>=3.0.0 <4.0.0` |
| **Flutter** | `>=3.0.0` |
| **protobuf** | ^6.0.0 |
| **flutter_webrtc** | `>=0.12.0 <2.0.0` |
| **livekit_client** | ^2.13.0（群视频 SFU 模式） |
| **Android minSdk** | 建议 ≥ 23（仅使用 RTC 时） |
| **iOS 部署目标** | 建议 ≥ 12.0（仅使用 RTC 时） |

## 引入方式

```yaml
dependencies:
  gim_sdk_flutter:
    git:
      url: https://github.com/gogym/gim-sdk-flutter.git
      ref: main
```

或使用本地路径：

```yaml
dependencies:
  gim_sdk_flutter:
    path: ../gim-sdk-flutter
```

```bash
flutter pub get
```

## 最简示例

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

## 许可证

Apache License 2.0，详见项目根目录 [LICENSE](https://github.com/gogym/gim-sdk-flutter/blob/main/LICENSE)。每个源码文件顶部均包含 Apache 2.0 协议头与作者声明。

## 作者

**gogym** · <https://github.com/gogym> · <189155278@qq.com>
