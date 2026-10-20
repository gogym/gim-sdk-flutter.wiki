# Quick Start

[中文](快速开始) | **English**

Get GIM Flutter SDK integrated in **5 minutes**: add the dependency → configure permissions → connect & authenticate → send/receive → handle events.

> For the complete API reference see the [SDK integration guide](https://github.com/gogym/gim-sdk-flutter/blob/main/docs/SDK%E6%8E%A5%E5%85%A5%E6%96%87%E6%A1%A3.md); for advanced capabilities see [WebRTC 1:1 Call](WebRTC-One-to-One-Call) and [Group Video Call](WebRTC-Group-Video-Call).

---

## 1. Add the Dependency

`pubspec.yaml`:

```yaml
dependencies:
  gim_sdk_flutter:
    git:
      url: https://github.com/gogym/gim-sdk-flutter.git
      ref: main
```

Or a local path dependency:

```yaml
dependencies:
  gim_sdk_flutter:
    path: ../gim-sdk-flutter
```

Then run:

```bash
flutter pub get
```

All public capabilities are exported through a single entry:

```dart
import 'package:gim_sdk_flutter/gim_im_sdk.dart';
```

---

## 2. Platform Permissions (Only Needed for RTC)

**Android** — `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

**iOS** — `ios/Runner/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required for video calls</string>
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required for voice/video calls</string>
```

> Pure text IM (no audio/video) needs no extra permissions beyond network access.

---

## 3. Connect and Authenticate

```dart
final service = GimImService();

// Register event listeners (multiple allowed)
service.addEventListener(MyImEventListener());

await service.connect(ImConfig(
  host: '192.168.1.100',
  port: 3333,
  userId: 'user_001',
  token: 'jwt_token',              // JWT signed by your business server, verified on first-packet auth
  device: DeviceType.mobile.value,
  deviceId: 'persisted-uuid',      // client-persisted UUID, distinguishes same-device reconnect from other-device takeover
));

// Wait until authenticated before sending/receiving safely
if (service.isAuthenticated) {
  // ...
}
```

**Connection state machine**: `disconnected → connecting → connected → authenticated` (auth passed) / `reconnecting`. Observe state changes:

```dart
service.connectionState.addListener(() {
  if (service.connectionState.value == ImConnectionState.authenticated) {
    debugPrint('Connected and authenticated, serverId=${service.serverId}');
  }
});
```

---

## 4. Send and Receive Messages

### Send a 1:1 Chat Message

```dart
final packet = PacketCodec.buildSingleChatMsg(
  requestId: DateTime.now().microsecondsSinceEpoch.toString(), // unique client ID, idempotency + ACK correlation
  senderId: 'user_001',
  receiverId: 'user_002',
  contentType: ContentType.text.value,
  content: 'Hello GIM!',
);
service.send(packet);
```

### Send a Group Chat Message

```dart
service.send(PacketCodec.buildGroupChatMsg(
  requestId: uuid(),
  senderId: 'user_001',
  receiverId: 'group_100',   // for group chat receiverId is the groupId
  contentType: ContentType.text.value,
  content: 'Hi everyone',
));
```

> `send(packet)` is the SDK's single data-sending exit; every message must first be built into a `Packet` via `PacketCodec`.

---

## 5. Handle Events

Extend `ImEventListener` and **override only the callbacks you care about** (all methods have default empty implementations):

```dart
class MyImEventListener extends ImEventListener {
  @override
  void onMessageReceived(Packet packet) {
    final msg = PacketCodec.parseChatMessage(packet);
    debugPrint('Message received [${msg.senderId}] ${msg.content}');

    // Receiver sends back a delivery ACK
    service.send(PacketCodec.buildDeliveryAck(msg.msgId, msg.senderId));
  }

  @override
  void onMessageSent(Packet packet) {
    final ack = PacketCodec.parseServerAck(packet);
    if (ack.code == 0) {
      debugPrint('Sent, serverMsgId=${ack.serverMsgId}');
      // TODO: replace the local temp ID with serverMsgId
    }
  }

  @override
  void onConnectionStateChanged(ImConnectionState state) {
    debugPrint('Connection state: $state');
  }

  @override
  void onKicked(int code, String message) {
    debugPrint('Kicked: code=$code, $message');
    // TODO: account logged in on another device, guide re-login
  }
}
```

The SDK automatically routes by `packet.cmd` to the matching callback — **you never switch on cmd manually**. For the full callback list see [Core Concept: Event Listener](Core-Concept-Event-Listener).

---

## 6. Lifecycle & Cleanup

```dart
// App returns to foreground: check connection, reconnect immediately if needed
await service.reconnectIfNeeded();

// App enters background: pause reconnecting (live connections are not dropped)
service.pauseForBackground();

// Release resources when the page/app is destroyed
service.dispose();
```

See [Background & Foreground Lifecycle](Background-and-Foreground-Lifecycle) for details.

---

## Next Steps

- Want to understand the protocol? Read [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec)
- Integrating audio/video? Read [WebRTC: 1:1 Call](WebRTC-One-to-One-Call) and [Group Video Call](WebRTC-Group-Video-Call)
- Customizing connection parameters? Read [Config Reference: ImConfig](Configuration-Reference-ImConfig)

---

Previous: [Home](Home-EN) · Next: [Architecture Overview](Architecture-Overview)
