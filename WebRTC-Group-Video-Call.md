# WebRTC: Group Video Call (Mesh + SFU)

[中文](WebRTC：群视频通话) | **English**

`GroupRtcEngine` (`lib/rtc/group/group_rtc_engine.dart`) implements group call **lifecycle signaling** (`Cmd.rtcGroup`=51) and **media transport strategy selection** (Mesh / SFU). Media never travels over the IM signaling channel; as with 1:1 calls, signaling is sent on your behalf via the `onSendGroupSignal` / `onSendMediaSignal` callbacks.

---

## 1. Mesh vs SFU

| Mode | Scale | Media topology | Implementation | Dependency |
|------|---------|---------|--------|------|
| **Mesh** | Small groups (default ≤8) | Full P2P mesh between members; server only fans out signaling | `MeshGroupTransport` | `flutter_webrtc` |
| **SFU** | Large groups (20+) | Media relayed by an external SFU (LiveKit) | `SfuGroupTransport` | `livekit_client` |

The mode is decided by the server in `roomState.mode`; the client **selects via a factory** (see `_startTransport`): `mode == sfu` → LiveKit; otherwise Mesh.

---

## 2. Signaling Sequence (signalType, cmd=51)

| signalType | Value | Direction | Meaning |
|------------|----|------|------|
| `groupCallRequest` | 20 | Client → server | Start a group call (server creates the room) |
| `groupCallInvite` | 21 | Server → invited member | Invitation |
| `groupCallJoin` | 22 | Client → server | Join the call |
| `groupCallReject` | 23 | Client → server | Reject the invitation |
| `groupCallLeave` | 24 | Client → server | Leave |
| `groupCallEnd` | 25 | Client → server | End the call for everyone (initiator only) |
| `participantNotify` | 26 | Server → members | Membership change (join/leave/reject/media/ended) |
| `roomState` | 27 | Server → initiator/joiners | Room snapshot |
| `mediaState` | 100 | Client → server | Camera/microphone toggles (numbering shared with 1:1) |

> In Mesh mode, member-to-member offer/answer/ICE reuse **cmd=50 `RtcSignal`** (signalTypes 1~3) point-to-point.

```
1. Initiator groupCallRequest(20) → server creates room → initiator gets roomState(27), members get invite(21)
2. Invitee groupCallJoin(22)   → gets roomState(27); in-room members get participantNotify(26, join)
3. Mesh: members connect per snapshot, offer/answer/ICE over cmd=50; SFU: client connects to LiveKit with roomState.sfuToken
4. mediaState(100) reports toggles → server broadcasts participantNotify(26, media)
5. leave(24)/end(25)           → broadcast membership change / call ended (ended)
```

---

## 3. State Machine

`GroupCallState`: `idle` → `calling` (initiator) / `ringing` (invitee) → `connecting` (snapshot received/accepted, media establishing) → `connected` → `ended`.

`GroupCallEndReason`: `none` / `normal` (regular leave) / `rejected` / `timeout` (invite expired) / `ended` (initiator ended for everyone) / `failed` (connection failure).

---

## 4. Creating the Engine

```dart
late final GroupRtcEngine _group;

void initGroupRtc() {
  _group = GroupRtcEngine(
    localUserId: () => service.userId ?? '',
    callback: GroupRtcEngineCallback(
      // Group lifecycle signaling (cmd=51)
      onSendGroupSignal: (packet) => service.send(packet),
      // Mesh point-to-point media signaling (cmd=50)
      onSendMediaSignal: (packet) => service.send(packet),
      onCallStateChanged: (state) => debugPrint('Group call state: $state'),
      onIncomingGroupCall: (invite, roomId) => showInviteUI(invite),
      onRoomStateChanged: (roomState) => rebuildRoom(roomState),
      onLocalStreamReady: (stream) => localRenderer.srcObject = stream,   // Mesh
      onLocalVideoTrack: (track) => localPreview.setTrack(track),         // SFU (nullable)
      onRemoteMemberMedia: (media) => renderMember(media),                // see §6
      onRemoteMemberRemoved: (userId) => removeMemberView(userId),
      onMemberMediaStateChanged: (userId, camera, mic) => updateFlags(userId, camera, mic),
      onMembersUpdated: () => setState(() {}),
      onCallEnded: (reason) => saveGroupCallRecord(reason),
      onCallDurationTick: (s) => updateTimer(s),
      onError: (msg) => debugPrint('Group call error: $msg'),
    ),
  );
}
```

---

## 5. Bridging IM Signaling

```dart
class MyListener extends ImEventListener {
  @override
  void onRtcGroup(Packet packet) {
    _group.handleGroupSignal(PacketCodec.parseRtcGroup(packet));   // cmd=51
  }

  @override
  void onRtcSignal(Packet packet) {
    final signal = PacketCodec.parseRtcSignal(packet);
    // Route by callId: group Mesh media signals go to the group engine, otherwise to the 1:1 engine — avoids cross-talk
    if (_group.canHandleMediaCallId(signal.callId)) {
      _group.handleMediaSignal(signal);
    } else {
      _rtc1to1.handleSignal(signal);
    }
  }
}
```

> `canHandleMediaCallId(callId)` ensures `cmd=50` media signals reach the right engine when 1:1 and group calls coexist.

---

## 6. Control APIs and Media Carriers

| Method | Description |
|------|------|
| `startGroupCall({groupId, callType, inviteeIds})` | Initiator starts (empty `inviteeIds` → server invites all active group members) |
| `acceptGroupCall()` | Invitee accepts |
| `rejectGroupCall()` | Reject the invitation |
| `leaveGroupCall()` | Leave (non-initiator) |
| `endGroupCall()` | End for everyone (initiator only; auto-downgrades to leave for others) |
| `toggleCamera()` / `toggleMicrophone()` | Toggle media, reported via `mediaState`, server broadcasts `participantNotify` |
| `switchCamera()` | Switch front/back camera |
| `handleGroupSignal` / `handleMediaSignal` | Signaling entry points |
| `dispose()` | Release resources |

**Read-only properties:** `state`, `endReason`, `callId`, `roomId`, `groupId`, `mode`, `callType`, `isInitiator`, `callDuration`, `cameraEnabled`, `microphoneEnabled`, `localStream`, `members`, `joinedMemberIds`; plus `getMember(userId)`.

**Remote media carrier `GroupRemoteMemberMedia`** (hides Mesh/SFU differences):

```dart
void renderMember(GroupRemoteMemberMedia media) {
  if (media.isSfu) {
    // SFU: LiveKit VideoTrack, render with VideoTrackRenderer (audio tracks play automatically)
    VideoTrackRenderer(media.sfuVideoTrack!);
  } else {
    // Mesh: flutter_webrtc MediaStream, bind via RTCVideoRenderer.srcObject
    renderer.srcObject = media.meshStream;
  }
}
```

> SFU types `VideoTrack` / `VideoTrackRenderer` are re-exported by `gim_im_sdk.dart` — integrators never need to depend on `livekit_client` directly.

---

## 7. Room Snapshot and Member DTOs

`roomState`(27) → `GroupRoomState`: `roomId`, `callId`, `groupId`, `mode`, `callType`, `initiatorId`, `status`, `members[]`, `sfuToken`/`sfuUrl` (SFU only), `turnInfo` (Mesh only).

`participantNotify`(26) → `GroupParticipant`: `action` (`join`/`leave`/`reject`/`media`/`ended`), `userId`, `reason`, `memberCount`, `members[]`.

`GroupMemberInfo`: `userId`, `status` (`invited`/`joined`/`left`/`rejected`), `camera?`, `mic?` (null keeps previous value).

`TurnCredentials`: `stunUrl`/`turnUrl`/`username`/`credential`; `toIceServers()` produces ICE configuration.

Client uplink payloads: `GroupCallRequestPayload` (`callType` + optional `inviteeIds`), `GroupMediaStatePayload` (only changed items), `GroupReasonPayload`.

---

## 8. Key Mesh Design Points

- **Deterministic offer election**: `isMeshOfferer(a, b) = a.compareTo(b) < 0` — the member with the lexicographically smaller userId sends the Offer; both ends compute identically, avoiding simultaneous-offer conflicts.
- **Member calibration**: `syncRemoteMembers(joinedIds)` closes connections to departed members and creates connections for late joiners.
- **Media signal buffering**: `roomState` processing / local capture are async; peer offer/ICE arriving meanwhile is buffered (cap `maxBufferedMediaSignals=50`) and replayed once the transport is ready, preventing "both sides waiting for the other's offer" deadlocks.

---

## 9. Key SFU Design Points

- `start` connects to the LiveKit room with `roomState.sfuUrl` + `sfuToken`, publishing the local mic/camera (audio calls don't publish a video track).
- Member join/leave is driven by LiveKit **room events** (source of truth); server `participantNotify` only calibrates engine member state.
- Connection failure / room disconnect → `onTransportBroken` → the engine closes as `failed`, actively `leave`s, and settles locally.

---

## 10. Robustness and Timeouts

- **Connect timeout**: `connecting` without media up within `connectTimeout` (default 30s, injectable shorter for tests) → closes as `failed` via an active `leave` (leave rather than end: other members may already be interconnected and shouldn't be kicked along with you).
- **Busy exclusion**: new invitations are ignored in non-`idle` states.
- **Media toggle broadcast**: `toggleCamera/toggleMicrophone` report via `mediaState`; the server aggregates into `participantNotify(media)` broadcasts, and other members receive `onMemberMediaStateChanged`.
- **Permissions**: Mesh local capture uses `getUserMedia`; permissions must be granted by the integrator before starting/accepting.

---

Previous: [WebRTC: 1:1 Call](WebRTC-One-to-One-Call) · Next: [Config Reference: ImConfig](Configuration-Reference-ImConfig)
