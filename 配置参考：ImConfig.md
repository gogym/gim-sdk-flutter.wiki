# 配置参考：ImConfig

`ImConfig`（`lib/model/im_config.dart`）是 `GimImService.connect` 的唯一入参，聚合连接、心跳与重连参数。所有字段构造时传入，均为 `final`。

---

## 字段总览

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|:----:|--------|------|
| `host` | `String` | ✅ | — | IM 服务器地址 |
| `port` | `int` | ✅ | — | IM 服务器端口（对齐 Java 端 `gim.netty.port`，默认 3333） |
| `userId` | `String` | ✅ | — | 当前用户 ID |
| `token` | `String` | ✅ | — | 认证 Token（JWT，服务端 `ImTokenVerifier` 校验） |
| `device` | `String` | ✅ | — | 设备类型：`mobile` / `desktop` / `web` / `pad`（建议用 `DeviceType.xxx.value`） |
| `deviceId` | `String?` | ❌ | `null` | 设备唯一标识（客户端持久化 UUID），区分同设备重连与异设备顶号 |
| `heartbeatInterval` | `Duration` | ❌ | `30s` | 心跳发送间隔 |
| `heartbeatTimeout` | `Duration` | ❌ | `10s` | 单次心跳响应超时，超时判定断线 |
| `reconnectBaseDelay` | `Duration` | ❌ | `2s` | 前台重连指数退避起点 |
| `reconnectMaxDelay` | `Duration` | ❌ | `60s` | 前台重连退避上限 |
| `maxReconnectAttempts` | `int?` | ❌ | `null`（无限） | 最大重连次数 |

---

## 完整示例

```dart
final config = ImConfig(
  host: '192.168.1.100',
  port: 3333,
  userId: 'user_001',
  token: 'eyJhbGciOi...',
  device: DeviceType.mobile.value,
  deviceId: await readPersistedUuid(),   // 强烈建议持久化
  heartbeatInterval: const Duration(seconds: 30),
  heartbeatTimeout: const Duration(seconds: 10),
  reconnectBaseDelay: const Duration(seconds: 2),
  reconnectMaxDelay: const Duration(seconds: 60),
  maxReconnectAttempts: null,            // 无限重连
);

await service.connect(config);
```

---

## 调参建议

### device 与 deviceId

- `device` 决定同类型互踢/跨类型共存策略，取值务必与服务端 `DeviceType` 一致；
- `deviceId` 建议为**每台设备安装后持久化不变的 UUID**。若每次登录都变，异设备顶号逻辑会被误触发（旧连接被 `KickNotify`）。

### 心跳

- `heartbeatInterval` 需**小于**服务端 `gim.heart-beat-interval` 的空闲判定，避免被服务端先行断开；
- `heartbeatTimeout` 一般取 `heartbeatInterval` 的 1/3 左右，用于快速感知链路异常；
- 移动网络下过短心跳费电，过长则断线感知慢，默认 30s/10s 适配多数场景。

### 重连

- 弱网场景适当增大 `reconnectBaseDelay` 可减少无效重试风暴；
- `maxReconnectAttempts` 设一个上限（如 10）可在长时间不可达时停止耗电，配合业务提示用户；
- 后台重连固定 5 分钟间隔，不受 `reconnectBaseDelay` 影响，详见 [心跳与自动重连](消息能力：心跳与自动重连)。

---

## 与其他配置的关系

`ImConfig` 是**客户端连接参数**；音视频（TURN/SFU/mesh 阈值/邀请超时等）与消息可靠重发（`auto-rewrite` 等）均由服务端 [gim-sdk-java](https://github.com/gogym/gim-sdk-java) 的 `GimProperties` 控制，不在本 SDK 配置。

---

上一篇：[WebRTC：群视频通话](WebRTC：群视频通话) · 下一篇：[前后台与生命周期](前后台与生命周期)
