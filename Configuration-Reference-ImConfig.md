# Config Reference: ImConfig

[中文](配置参考：ImConfig) | **English**

`ImConfig` (`lib/model/im_config.dart`) is the sole parameter of `GimImService.connect`, aggregating connection, heartbeat, and reconnect settings. All fields are passed via the constructor and are `final`.

---

## Field Overview

| Field | Type | Required | Default | Description |
|------|------|:----:|--------|------|
| `host` | `String` | ✅ | — | IM server address |
| `port` | `int` | ✅ | — | IM server port (matches Java-side `gim.netty.port`, default 3333) |
| `userId` | `String` | ✅ | — | Current user ID |
| `token` | `String` | ✅ | — | Auth token (JWT, verified by the server's `ImTokenVerifier`) |
| `device` | `String` | ✅ | — | Device type: `mobile` / `desktop` / `web` / `pad` (prefer `DeviceType.xxx.value`) |
| `deviceId` | `String?` | ❌ | `null` | Unique device identifier (client-persisted UUID), distinguishes same-device reconnect from other-device takeover |
| `heartbeatInterval` | `Duration` | ❌ | `30s` | Heartbeat send interval |
| `heartbeatTimeout` | `Duration` | ❌ | `10s` | Per-heartbeat response timeout; expiry means disconnect |
| `reconnectBaseDelay` | `Duration` | ❌ | `2s` | Foreground exponential-backoff start |
| `reconnectMaxDelay` | `Duration` | ❌ | `60s` | Foreground backoff ceiling |
| `maxReconnectAttempts` | `int?` | ❌ | `null` (unlimited) | Max reconnect attempts |

---

## Complete Example

```dart
final config = ImConfig(
  host: '192.168.1.100',
  port: 3333,
  userId: 'user_001',
  token: 'eyJhbGciOi...',
  device: DeviceType.mobile.value,
  deviceId: await readPersistedUuid(),   // strongly recommended to persist
  heartbeatInterval: const Duration(seconds: 30),
  heartbeatTimeout: const Duration(seconds: 10),
  reconnectBaseDelay: const Duration(seconds: 2),
  reconnectMaxDelay: const Duration(seconds: 60),
  maxReconnectAttempts: null,            // unlimited reconnect
);

await service.connect(config);
```

---

## Tuning Advice

### device and deviceId

- `device` determines the same-type-kicks-same-type policy; its value must match the server's `DeviceType`;
- `deviceId` should be a **UUID persisted per install and never changing**. If it changes on every login, the other-device takeover logic misfires (the old connection gets `KickNotify`).

### Heartbeat

- `heartbeatInterval` must be **smaller than** the server's `gim.heart-beat-interval` idle threshold, or the server will disconnect first;
- `heartbeatTimeout` is typically about 1/3 of `heartbeatInterval`, for quick detection of broken links;
- On mobile networks, too-frequent heartbeats drain battery, too-rare ones slow disconnect detection — the 30s/10s defaults suit most scenarios.

### Reconnect

- On weak networks, a larger `reconnectBaseDelay` reduces useless retry storms;
- Setting a `maxReconnectAttempts` cap (e.g. 10) stops battery drain during prolonged unreachability — pair it with a user-facing hint;
- Background reconnect uses a fixed 5-minute interval, unaffected by `reconnectBaseDelay` — see [Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect).

---

## Relationship to Other Configuration

`ImConfig` holds **client-side connection parameters** only; audio/video settings (TURN/SFU/mesh threshold/invite timeout, etc.) and reliable message resend (`auto-rewrite`, etc.) are all controlled by the server-side [gim-sdk-java](https://github.com/gogym/gim-sdk-java) `GimProperties`, outside this SDK.

---

Previous: [WebRTC: Group Video Call](WebRTC-Group-Video-Call) · Next: [Background & Foreground Lifecycle](Background-and-Foreground-Lifecycle)
