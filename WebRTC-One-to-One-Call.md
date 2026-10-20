# WebRTC: 1:1 Call

[中文](WebRTC：1对1通话) | **English**

`RtcEngine` (`lib/rtc/rtc_engine.dart`) encapsulates the complete 1:1 voice/video call signaling state machine and media management (standard offer/answer model). It **does not own the network channel**: when signaling must be sent, it hands the `Packet` to you via `RtcEngineCallback.onSendSignal`, and you send it through `GimImService.send`; incoming signaling arrives at `ImEventListener.onRtcSignal` and is forwarded to `engine.handleSignal`.

---

## 1. Signaling Flow

```mermaid
sequenceDiagram
    participant A as Caller
    participant S as Server
    participant B as Callee

    A->>S: callRequest (callId left empty)
    S-->>A: callAck (signalType=9, authoritative callId returned)
    S->>B: callRequest (+callId, +TURN)
    B->>S: callAccept (+callId, +TURN)
    S->>A: callAccept
    A->>A: create PeerConnection + createOffer
    A->>B: offer (SDP) [cmd=50]
    B->>B: setRemoteDescription + createAnswer
    B->>A: answer (SDP)
    A->>B: ICE candidate
    B->>A: ICE candidate
    Note over A,B: Media connection established → connected, timer starts
```

Signaling travels over `Cmd.rtcSignal`(50), differentiated by `signalType`:

| signalType | Value | Meaning |
|------------|----|------|
| `offer` | 1 | SDP Offer |
| `answer` | 2 | SDP Answer |
| `iceCandidate` | 3 | ICE candidate |
| `callRequest` | 4 | Start a call request |
| `callAccept` | 5 | Accept |
| `callReject` | 6 | Reject (reason: reject / busy) |
| `callCancel` | 7 | Cancel the call |
| `callHangup` | 8 | Hang up (reason: normal / failed) |
| `callAck` | 9 | Server → caller, returns callId |
| `mediaState` | 100 | Camera/microphone toggles |

---

## 2. Call State Machine

```
idle ──startCall──► calling ──accept received──► connecting ──media up──► connected
 │                    │  (caller)                  │                        │
 │                    ▲                            │ connect timeout/failed │ hangup/peer hangup
 │  callRequest      └─────────────────────────────┴───────────┐            │
 ▼  received           (callee)                                ▼            ▼
ringing ──acceptCall──► connecting                          ended ──1s──► idle
   │
   └──rejectCall──► ended
```

`RtcCallState`: `idle` / `calling` (caller dialing) / `ringing` (callee ringing) / `connecting` (negotiating) / `connected` (in call) / `ended`.

`RtcCallEndReason`: `none` / `normal` (regular hangup) / `rejected` / `cancelled` / `busy` / `timeout` (no answer) / `failed` (connection failure).

---

## 3. Creating the Engine

```dart
late final RtcEngine _engine;

void initRtc() {
  _engine = RtcEngine(
    // Resolve the current user ID dynamically (it may not be ready at construction time)
    localUserId: () => service.userId ?? '',
    callback: RtcEngineCallback(
      onSendSignal: (packet) => service.send(packet),          // engine needs to send signaling → goes through the IM channel
      onCallStateChanged: (state) => debugPrint('Call state: $state'),
      onCallEnded: (reason) {
        // The end reason is final — save the call record here
        debugPrint('Call ended: $reason');
      },
      onRemoteStreamReceived: (stream) => remoteRenderer.srcObject = stream,
      onLocalStreamReady: (stream) => localRenderer.srcObject = stream,
      onCallDurationTick: (s) => debugPrint('Duration: ${RtcEngine.formatDuration(s)}'),
      onIncomingCall: (senderId, callId) => showIncomingCallUI(senderId),
      onRemoteMediaStateChanged: (camera, mic) {
        // null means that item didn't change this time
        debugPrint('Remote camera=$camera mic=$mic');
      },
    ),
  );
}
```

> `onCallEnded` fires **before** the state turns `ended`, guaranteeing the business layer saves the call record once the end reason is final.

---

## 4. Bridging IM Signaling

```dart
class MyListener extends ImEventListener {
  @override
  void onRtcSignal(Packet packet) {
    final signal = PacketCodec.parseRtcSignal(packet);
    _engine.handleSignal(signal);   // hand it to the engine
  }
}
```

---

## 5. Call Control APIs

| Method | Role | Description |
|------|------|------|
| `startCall(targetUserId, type)` | Caller | Start a call (`RtcCallType.audio` / `.video`), acquire the local stream and send `callRequest` |
| `acceptCall()` | Callee | Accept, send `callAccept` + prefetch local media |
| `rejectCall()` | Callee | Reject |
| `cancelCall()` | Caller | Cancel the call |
| `hangup()` | Both | Hang up |
| `toggleCamera()` | Both | Camera toggle, broadcasts `mediaState` to the peer |
| `toggleMicrophone()` | Both | Microphone toggle, broadcasts `mediaState` to the peer |
| `switchCamera()` | Both | Switch front/back camera |
| `dispose()` | — | Release all WebRTC resources |

**Read-only properties:** `state`, `endReason`, `remoteUserId`, `callId`, `isInitiator`, `callType`, `callDuration`, `localStream`, `cameraEnabled`, `microphoneEnabled`.

```dart
// Caller starts a video call
await _engine.startCall('user_002', RtcCallType.video);
// Callee accepts
await _engine.acceptCall();
// Hang up
_engine.hangup();
```

---

## 6. Robustness Design

The engine handles many edge cases internally, usually invisibly:

- **Authoritative callId**: the caller's `startCall` leaves `callId` empty; the server generates it and returns it via `callAck(9)`. If `cancel` arrives before the ack, the server falls back to the occupied session.
- **Duplicate signal dedup**: `_negotiating` / `_remoteDescSet` block repeated offer/answer/accept; `_lastCallId` blocks redelivered incoming calls.
- **Stale signal discard**: `reject/cancel/hangup/mediaState` whose `callId` doesn't match the current call are ignored, preventing cross-talk.
- **Busy protection**: a new `callRequest` during a call is ignored outright; in the idle state only incoming calls are honored, everything else is treated as stale.
- **Connect timeout**: entering `connecting` without media up within `_connectTimeout=30s` → ends as `failed` and sends `callHangup(reason=failed)` to the peer, so it doesn't sit stuck on the call page.
- **PeerConnection failed**: the local side closes as `failed` and notifies the peer; `disconnected` is treated as transient (libwebrtc auto-reconnects) and not killed prematurely.
- **Remote track fallback**: if the peer track isn't attached to a MediaStream (Android UNIFIED_PLAN case), the local side builds a stream to carry it, ensuring a picture always shows.

---

## 7. ICE / TURN Configuration

- Prefer credentials delivered by the server in the `turn` field of `callRequest`/`callAccept` payloads (`turnUrl`/`stunUrl`/`username`/`credential`);
- Fall back to Google's public STUN (`stun:stun.l.google.com:19302`) if none received;
- **In production the server must deliver TURN**, otherwise traversal of NAT/symmetric firewalls is unreliable.

---

## 8. Permission Reminder

`_acquireLocalMedia` calls `getUserMedia` directly — **microphone/camera permissions must already be granted by the integrator before calling `startCall`/`acceptCall`** (the SDK contains no permission-request logic). Platform permission setup is in [Quick Start](Quick-Start#2-platform-permissions-only-needed-for-rtc).

---

Previous: [Messaging: Recall, Read Receipts & Presence](Messaging-Recall-Read-Online-Status) · Next: [WebRTC: Group Video Call (Mesh + SFU)](WebRTC-Group-Video-Call)
