# Messaging: Heartbeat & Auto-Reconnect

[中文](消息能力：心跳与自动重连) | **English**

`HeartbeatManager` (`lib/core/heartbeat_manager.dart`) and `ImClient`'s reconnect logic jointly guarantee long-connection **liveness detection** and **self-healing**. Integrators don't intervene manually — just understand the behavior and coordinate with the app's foreground/background lifecycle.

---

## 1. Heartbeat Mechanism

Once binding succeeds (`authenticated`), `ImClient` automatically starts `HeartbeatManager`:

```
start()
  │  Send a HeartbeatReq (cmd=3) every interval (default 30s)
  ▼
Send heartbeat ──► Start timeout (default 10s) timer
  │                │
  │ HeartbeatResp (cmd=4)
  ▼                ▼
Schedule next   Cancel timeout (link healthy)
```

- **Send**: `PacketCodec.buildHeartbeatReq()` (carries `clientTime`);
- **Response**: when `ImClient._handlePacket` receives `heartbeatResp` it calls `onHeartbeatResponse()`, resetting the timeout and scheduling the next heartbeat;
- **Timeout**: no response within `timeout` → `onTimeout` fires → socket destroyed → reconnect begins.

> Heartbeat interval and timeout are tunable in [ImConfig](Configuration-Reference-ImConfig) (`heartbeatInterval` / `heartbeatTimeout`).

---

## 2. Disconnect Detection Triggers

| Trigger | Source |
|------|------|
| Socket error | `_onError` |
| Socket done (remote closed) | `_onDone` |
| Heartbeat timeout | `HeartbeatManager.onTimeout` |

All three end up calling `ImClient._handleDisconnect()` → `_scheduleReconnect()`.

---

## 3. Auto-Reconnect Strategy

### Foreground: Exponential Backoff

```
delay = reconnectBaseDelay × 2^attempts   (capped at reconnectMaxDelay)
Default: 2s → 4s → 8s → 16s → 32s → 60s → 60s …
```

- The exponent in `_pow2(attempts)` is clamped to `0~10` to avoid overflow;
- `PacketCodec.resetSequence()` runs before each reconnect;
- `attempts` resets to zero after a successful reconnect.

### Background: Fixed Interval

While the app is backgrounded (`_backgrounded == true`), reconnecting drops to a **fixed 5-minute** interval — far less battery drain, still self-healing.

### Attempt Limit

`maxReconnectAttempts` (`null` = unlimited); once the limit is reached the state becomes `disconnected` and no more retries occur.

---

## 4. Kicked Offline: No Reconnect

On receiving `KickNotify` (cmd=5), `_kicked = true`, and both `_handleDisconnect` / `reconnectIfNeeded` **return immediately on this flag, stopping all reconnection**. The business layer must guide re-login via `onKicked`. See [Connection & Auth](Core-Concept-Connection-and-Auth#3-deviceid-and-multi-device-kick).

---

## 5. Reconnect Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as ImClient
    participant Server as IM Server

    Client->>Server: HeartbeatReq
    Note over Client: start timeout timer
    alt Normal
        Server-->>Client: HeartbeatResp
        Client->>Client: reset timeout, schedule next heartbeat
    else Timeout / socket error
        Client->>Client: destroy socket → _handleDisconnect
        Client->>Client: _scheduleReconnect (backoff / fixed background interval)
        Client->>Server: Re-establish TCP
        Client->>Server: BindRequest (re-authenticate)
        Server-->>Client: BindResponse
        Client->>Client: authenticated, restart heartbeat
    end
```

---

## 6. Tunables Related to Connection Reliability

| Setting (ImConfig) | Default | Purpose |
|------------------|------|------|
| `heartbeatInterval` | 30s | Heartbeat send interval |
| `heartbeatTimeout` | 10s | Per-heartbeat response timeout |
| `reconnectBaseDelay` | 2s | Foreground backoff start |
| `reconnectMaxDelay` | 60s | Backoff ceiling |
| `maxReconnectAttempts` | null (unlimited) | Max reconnect attempts |

> For how `pauseForBackground` / `reconnectIfNeeded` cooperate on foreground/background switches, see [Background & Foreground Lifecycle](Background-and-Foreground-Lifecycle).

---

## 7. Note on Reliable Delivery

- The Flutter SDK **does not auto-resend**: `send` silently drops while disconnected; the layer above is expected to resend un-ACKed messages after `authenticated` (based on whether `onMessageSent` arrived).
- Server-side auto-resend (`auto-rewrite`) and ACK tracking are handled by [gim-sdk-java](https://github.com/gogym/gim-sdk-java).
- Recommended: maintain a local "pending-ack queue" — dequeue on `ServerAck.code==0`, resend or mark failed on timeout.

---

Previous: [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat) · Next: [Messaging: Recall, Read Receipts & Presence](Messaging-Recall-Read-Online-Status)
