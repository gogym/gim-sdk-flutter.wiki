# WebRTC：群视频通话（Mesh + SFU）

`GroupRtcEngine`（`lib/rtc/group/group_rtc_engine.dart`）实现群通话的**生命周期信令**（`Cmd.rtcGroup`=51）与**媒体传输层策略选择**（Mesh / SFU）。媒体不经 IM 信令通道，与 1:1 通话一样，信令由接入方经 `onSendGroupSignal` / `onSendMediaSignal` 回调代发。

---

## 1. Mesh vs SFU

| 模式 | 适用规模 | 媒体拓扑 | 实现类 | 依赖 |
|------|---------|---------|--------|------|
| **Mesh** | 小群（默认 ≤8 人） | 成员间 P2P 全连接，服务端只扇出信令 | `MeshGroupTransport` | `flutter_webrtc` |
| **SFU** | 大群（20+ 人） | 媒体流由外部 SFU（LiveKit）转发 | `SfuGroupTransport` | `livekit_client` |

模式由服务端在 `roomState.mode` 决定，客户端**工厂式选择**（见 `_startTransport`）：`mode == sfu` → LiveKit；否则 Mesh。

---

## 2. 信令时序（signalType，cmd=51）

| signalType | 值 | 方向 | 含义 |
|------------|----|------|------|
| `groupCallRequest` | 20 | 客户端 → 服务端 | 发起群通话（服务端建房） |
| `groupCallInvite` | 21 | 服务端 → 被邀成员 | 邀请 |
| `groupCallJoin` | 22 | 客户端 → 服务端 | 加入通话 |
| `groupCallReject` | 23 | 客户端 → 服务端 | 拒绝邀请 |
| `groupCallLeave` | 24 | 客户端 → 服务端 | 退出 |
| `groupCallEnd` | 25 | 客户端 → 服务端 | 结束全员通话（仅发起人） |
| `participantNotify` | 26 | 服务端 → 成员 | 成员变更（join/leave/reject/media/ended） |
| `roomState` | 27 | 服务端 → 发起人/加入者 | 房间快照 |
| `mediaState` | 100 | 客户端 → 服务端 | 摄像头/麦克风开关（与 1:1 共用编号） |

> Mesh 模式下成员间 offer/answer/ICE 复用 **cmd=50 `RtcSignal`**（1~3 号 signalType）点对点收发。

```
1. 发起人 groupCallRequest(20) → 服务端建房 → 发起人收 roomState(27)、成员收 invite(21)
2. 被邀方 groupCallJoin(22)   → 收 roomState(27)，在房成员收 participantNotify(26, join)
3. Mesh：成员按快照建连，offer/answer/ICE 走 cmd=50；SFU：客户端用 roomState.sfuToken 连 LiveKit
4. mediaState(100) 上报开关   → 服务端广播 participantNotify(26, media)
5. leave(24)/end(25)          → 广播成员变更 / 通话结束(ended)
```

---

## 3. 状态机

`GroupCallState`：`idle` → `calling`（发起方）/ `ringing`（被邀方）→ `connecting`（收到快照/接受，媒体建连中）→ `connected` → `ended`。

`GroupCallEndReason`：`none` / `normal`（正常离开）/ `rejected`（被拒绝）/ `timeout`（邀请超时）/ `ended`（发起人结束全员）/ `failed`（连接失败）。

---

## 4. 创建引擎

```dart
late final GroupRtcEngine _group;

void initGroupRtc() {
  _group = GroupRtcEngine(
    localUserId: () => service.userId ?? '',
    callback: GroupRtcEngineCallback(
      // 群生命周期信令（cmd=51）
      onSendGroupSignal: (packet) => service.send(packet),
      // Mesh 点对点媒体信令（cmd=50）
      onSendMediaSignal: (packet) => service.send(packet),
      onCallStateChanged: (state) => debugPrint('群通话状态: $state'),
      onIncomingGroupCall: (invite, roomId) => showInviteUI(invite),
      onRoomStateChanged: (roomState) => rebuildRoom(roomState),
      onLocalStreamReady: (stream) => localRenderer.srcObject = stream,   // Mesh
      onLocalVideoTrack: (track) => localPreview.setTrack(track),         // SFU（可空）
      onRemoteMemberMedia: (media) => renderMember(media),                // 见 §6
      onRemoteMemberRemoved: (userId) => removeMemberView(userId),
      onMemberMediaStateChanged: (userId, camera, mic) => updateFlags(userId, camera, mic),
      onMembersUpdated: () => setState(() {}),
      onCallEnded: (reason) => saveGroupCallRecord(reason),
      onCallDurationTick: (s) => updateTimer(s),
      onError: (msg) => debugPrint('群通话错误: $msg'),
    ),
  );
}
```

---

## 5. 桥接 IM 信令

```dart
class MyListener extends ImEventListener {
  @override
  void onRtcGroup(Packet packet) {
    _group.handleGroupSignal(PacketCodec.parseRtcGroup(packet));   // cmd=51
  }

  @override
  void onRtcSignal(Packet packet) {
    final signal = PacketCodec.parseRtcSignal(packet);
    // 按 callId 路由：群 Mesh 媒体信令交给群引擎，否则交给 1:1 引擎，避免串线
    if (_group.canHandleMediaCallId(signal.callId)) {
      _group.handleMediaSignal(signal);
    } else {
      _rtc1to1.handleSignal(signal);
    }
  }
}
```

> `canHandleMediaCallId(callId)` 保证 1:1 与群通话共存时，`cmd=50` 媒体信令被正确分派。

---

## 6. 控制 API 与媒体载体

| 方法 | 说明 |
|------|------|
| `startGroupCall({groupId, callType, inviteeIds})` | 发起人发起（`inviteeIds` 为空则服务端邀请全群活跃成员） |
| `acceptGroupCall()` | 被邀方接受 |
| `rejectGroupCall()` | 拒绝邀请 |
| `leaveGroupCall()` | 退出（非发起人） |
| `endGroupCall()` | 结束全员通话（仅发起人，非发起人自动降级为 leave） |
| `toggleCamera()` / `toggleMicrophone()` | 开关媒体，经 `mediaState` 上报，服务端广播 `participantNotify` |
| `switchCamera()` | 切换前后摄像头 |
| `handleGroupSignal` / `handleMediaSignal` | 信令入口 |
| `dispose()` | 释放资源 |

**只读属性：** `state`、`endReason`、`callId`、`roomId`、`groupId`、`mode`、`callType`、`isInitiator`、`callDuration`、`cameraEnabled`、`microphoneEnabled`、`localStream`、`members`、`joinedMemberIds`；`getMember(userId)`。

**远端媒体载体 `GroupRemoteMemberMedia`**（屏蔽 Mesh/SFU 差异）：

```dart
void renderMember(GroupRemoteMemberMedia media) {
  if (media.isSfu) {
    // SFU：LiveKit VideoTrack，用 VideoTrackRenderer 渲染（音频轨自动播放）
    VideoTrackRenderer(media.sfuVideoTrack!);
  } else {
    // Mesh：flutter_webrtc MediaStream，用 RTCVideoRenderer.srcObject 绑定
    renderer.srcObject = media.meshStream;
  }
}
```

> SFU 渲染类型 `VideoTrack` / `VideoTrackRenderer` 已由 `gim_im_sdk.dart` 统一 re-export，接入方无需直接依赖 `livekit_client`。

---

## 7. 房间快照与成员 DTO

`roomState`(27) → `GroupRoomState`：`roomId`、`callId`、`groupId`、`mode`、`callType`、`initiatorId`、`status`、`members[]`、`sfuToken`/`sfuUrl`（仅 SFU）、`turnInfo`（仅 Mesh）。

`participantNotify`(26) → `GroupParticipant`：`action`（`join`/`leave`/`reject`/`media`/`ended`）、`userId`、`reason`、`memberCount`、`members[]`。

`GroupMemberInfo`：`userId`、`status`（`invited`/`joined`/`left`/`rejected`）、`camera?`、`mic?`（null 沿用上次）。

`TurnCredentials`：`stunUrl`/`turnUrl`/`username`/`credential`，`toIceServers()` 生成 ICE 配置。

客户端上行 payload：`GroupCallRequestPayload`（`callType` + 可选 `inviteeIds`）、`GroupMediaStatePayload`（只带变化项）、`GroupReasonPayload`。

---

## 8. Mesh 关键设计

- **Offer 决策确定性**：`isMeshOfferer(a, b) = a.compareTo(b) < 0`，userId 字典序较小方发起 Offer，两端计算一致，避免同时 Offer 冲突。
- **成员校准**：`syncRemoteMembers(joinedIds)` 关闭已离开成员的连接、为后加入成员补建连接。
- **媒体信令缓冲**：`roomState` 处理 / 本地采集是异步的，此期间到达的对端 offer/ICE 先缓冲（上限 `maxBufferedMediaSignals=50`），transport 就绪后重放，避免"双方互等 offer"卡死。

---

## 9. SFU 关键设计

- `start` 用 `roomState.sfuUrl` + `sfuToken` 连接 LiveKit 房间，发布本地麦克风/摄像头（音频通话不发视频轨）。
- 成员进出由 LiveKit **房间事件驱动**（source of truth），服务端 `participantNotify` 仅用于引擎成员状态校准。
- 连接失败 / 房间断开 → `onTransportBroken` → 引擎以 `failed` 主动 `leave` 并本地收口。

---

## 10. 健壮性与超时

- **建联超时**：`connecting` 后 `connectTimeout`（默认 30s，测试可注入短值）未连通 → 以 `failed` 主动 `leave`（用 leave 而非 end：其他成员可能已互联成功，不应被连带踢出）。
- **忙线互斥**：非 `idle` 状态忽略新邀请。
- **媒体开关广播**：`toggleCamera/toggleMicrophone` 经 `mediaState` 上报，服务端聚合为 `participantNotify(media)` 广播，其他成员收到 `onMemberMediaStateChanged`。
- **权限**：Mesh 本地采集走 `getUserMedia`，权限需接入方在发起/接受前授予。

---

上一篇：[WebRTC：1:1 通话](WebRTC：1对1通话) · 下一篇：[配置参考：ImConfig](配置参考：ImConfig)
