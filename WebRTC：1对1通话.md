# WebRTC：1:1 通话

`RtcEngine`（`lib/rtc/rtc_engine.dart`）封装了完整的 1:1 音视频通话信令状态机与媒体管理（标准 offer/answer 模型）。它**不直接持有网络通道**：需要发信令时通过 `RtcEngineCallback.onSendSignal` 把 `Packet` 交给接入方，由接入方经 `GimImService.send` 发出；收到的信令由 `ImEventListener.onRtcSignal` 转调 `engine.handleSignal`。

---

## 1. 信令交互流程

```mermaid
sequenceDiagram
    participant A as 主叫
    participant S as 服务端
    participant B as 被叫

    A->>S: callRequest (callId 留空)
    S-->>A: callAck (signalType=9, 回传权威 callId)
    S->>B: callRequest (+callId, +TURN)
    B->>S: callAccept (+callId, +TURN)
    S->>A: callAccept
    A->>A: 创建 PeerConnection + createOffer
    A->>B: offer (SDP) [cmd=50]
    B->>B: setRemoteDescription + createAnswer
    B->>A: answer (SDP)
    A->>B: ICE candidate
    B->>A: ICE candidate
    Note over A,B: 媒体连接建立 → connected，开始计时
```

信令走 `Cmd.rtcSignal`(50)，`signalType` 区分语义：

| signalType | 值 | 含义 |
|------------|----|------|
| `offer` | 1 | SDP Offer |
| `answer` | 2 | SDP Answer |
| `iceCandidate` | 3 | ICE 候选 |
| `callRequest` | 4 | 发起通话请求 |
| `callAccept` | 5 | 接听 |
| `callReject` | 6 | 拒绝（reason: reject / busy） |
| `callCancel` | 7 | 取消呼叫 |
| `callHangup` | 8 | 挂断（reason: normal / failed） |
| `callAck` | 9 | 服务端 → 主叫，回传 callId |
| `mediaState` | 100 | 摄像头/麦克风开关 |

---

## 2. 通话状态机

```
idle ──startCall──► calling ──收到 accept──► connecting ──媒体连通──► connected
 │                    │  (主叫)                  │                       │
 │                    ▲                          │ 建联超时/failed        │ hangup/对端挂断
 │ 收到 callRequest   └──────────────────────────┴───────────┐           │
 ▼                    (被叫)                                  ▼           ▼
ringing ──acceptCall──► connecting                        ended ──1s──► idle
   │
   └──rejectCall──► ended
```

`RtcCallState`：`idle` / `calling`（主叫呼叫中）/ `ringing`（被叫响铃）/ `connecting`（协商中）/ `connected`（通话中）/ `ended`。

`RtcCallEndReason`：`none` / `normal`（正常挂断）/ `rejected`（拒绝）/ `cancelled`（取消）/ `busy`（忙线）/ `timeout`（无人接听）/ `failed`（连接失败）。

---

## 3. 创建引擎

```dart
late final RtcEngine _engine;

void initRtc() {
  _engine = RtcEngine(
    // 动态获取当前用户 ID（避免初始化时尚未就绪）
    localUserId: () => service.userId ?? '',
    callback: RtcEngineCallback(
      onSendSignal: (packet) => service.send(packet),          // 引擎要发信令 → 走 IM 通道
      onCallStateChanged: (state) => debugPrint('通话状态: $state'),
      onCallEnded: (reason) {
        // 结束原因已确定，此处保存通话记录
        debugPrint('通话结束: $reason');
      },
      onRemoteStreamReceived: (stream) => remoteRenderer.srcObject = stream,
      onLocalStreamReady: (stream) => localRenderer.srcObject = stream,
      onCallDurationTick: (s) => debugPrint('时长: ${RtcEngine.formatDuration(s)}'),
      onIncomingCall: (senderId, callId) => showIncomingCallUI(senderId),
      onRemoteMediaStateChanged: (camera, mic) {
        // null 表示该项本次未变化
        debugPrint('对端 camera=$camera mic=$mic');
      },
    ),
  );
}
```

> `onCallEnded` **先于** 状态变 `ended` 回调，保证业务在结束原因确定时保存通话记录。

---

## 4. 桥接 IM 信令

```dart
class MyListener extends ImEventListener {
  @override
  void onRtcSignal(Packet packet) {
    final signal = PacketCodec.parseRtcSignal(packet);
    _engine.handleSignal(signal);   // 转交引擎
  }
}
```

---

## 5. 通话控制 API

| 方法 | 角色 | 说明 |
|------|------|------|
| `startCall(targetUserId, type)` | 主叫 | 发起通话（`RtcCallType.audio` / `.video`），获取本地流并发 `callRequest` |
| `acceptCall()` | 被叫 | 接听，发 `callAccept` + 预取本地媒体 |
| `rejectCall()` | 被叫 | 拒绝 |
| `cancelCall()` | 主叫 | 取消呼叫 |
| `hangup()` | 双方 | 挂断 |
| `toggleCamera()` | 双方 | 摄像头开关，并向对端广播 `mediaState` |
| `toggleMicrophone()` | 双方 | 麦克风开关，并向对端广播 `mediaState` |
| `switchCamera()` | 双方 | 切换前后摄像头 |
| `dispose()` | — | 释放全部 WebRTC 资源 |

**只读属性：** `state`、`endReason`、`remoteUserId`、`callId`、`isInitiator`、`callType`、`callDuration`、`localStream`、`cameraEnabled`、`microphoneEnabled`。

```dart
// 主叫发起视频通话
await _engine.startCall('user_002', RtcCallType.video);
// 被叫接听
await _engine.acceptCall();
// 挂断
_engine.hangup();
```

---

## 6. 健壮性设计

引擎内置大量边界处理，接入方通常无感：

- **callId 权威化**：主叫 `startCall` 时 `callId` 留空，由服务端生成后经 `callAck(9)` 回传；若 `cancel` 先于 ack 到达，服务端按占用会话兜底。
- **重复信令去重**：`_negotiating` / `_remoteDescSet` 拦截重复 offer/answer/accept；`_lastCallId` 拦截重投来电。
- **过期信令丢弃**：`reject/cancel/hangup/mediaState` 的 `callId` 与当前通话不匹配时忽略，防止串线。
- **忙线保护**：通话中收到新 `callRequest` 直接忽略；空闲态仅响应来电，其余视为过期。
- **建联超时**：进入 `connecting` 后 `_connectTimeout=30s` 未连通 → 以 `failed` 结束并向对端发 `callHangup(reason=failed)`，避免对端卡在通话页。
- **PeerConnection failed**：本端以 `failed` 收口并通知对端；`disconnected` 视为瞬态（libwebrtc 自动重连），不误杀。
- **远端轨道兜底**：对端轨道未关联 MediaStream（Android UNIFIED_PLAN 场景）时本端自建流装载，保证有画面。

---

## 7. ICE / TURN 配置

- 优先使用服务端在 `callRequest`/`callAccept` 的 payload `turn` 字段下发的凭证（`turnUrl`/`stunUrl`/`username`/`credential`）；
- 未收到则回退 Google 公共 STUN（`stun:stun.l.google.com:19302`）；
- **生产环境务必由服务端下发 TURN**，否则 NAT/对称防火墙下难以打通。

---

## 8. 权限提醒

`_acquireLocalMedia` 直接调用 `getUserMedia`，**麦克风/摄像头权限需接入方在调用 `startCall`/`acceptCall` 之前确保已授予**（SDK 不含权限申请逻辑）。平台权限配置见 [快速开始](快速开始#2-平台权限仅使用-rtc-时需要)。

---

上一篇：[消息能力：撤回、已读与在线状态](消息能力：撤回、已读与在线状态) · 下一篇：[WebRTC：群视频通话（Mesh + SFU）](WebRTC：群视频通话)
