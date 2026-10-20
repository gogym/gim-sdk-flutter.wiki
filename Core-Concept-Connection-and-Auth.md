# Core Concept: Connection & Auth

[中文](核心概念：连接与认证) | **English**

`ImClient` (`lib/core/im_client.dart`) is the SDK's TCP connection core: connection management, first-packet bind authentication, heartbeat coordination, disconnect-reconnect, kick handling, and message send/receive. `GimImService` wraps it into the public API.

---

## 1. Connection State Machine

```
        connect()
          │
          ▼
   disconnected ──► connecting ──► connected ──► authenticated
                        ▲               │             │
                        │               │(error/done) │(kick)
                        │               ▼             ▼
                        └────────── reconnecting   disconnected
```

| State | Meaning |
|------|------|
| `disconnected` | Not connected |
| `connecting` | TCP connection in progress |
| `connected` | TCP established but not authenticated (BindResponse not yet received) |
| `authenticated` | Bind succeeded, auth passed — **send/receive is now allowed** |
| `reconnecting` | Reconnecting after a disconnect |

Observe it externally via `GimImService.connectionState` (`ValueNotifier`) or the `ImEventListener.onConnectionStateChanged` callback.

---

## 2. First-Packet Bind Authentication Flow

```mermaid
sequenceDiagram
    participant App
    participant Service as GimImService
    participant Client as ImClient
    participant Server as IM Server

    App->>Service: connect(ImConfig)
    Service->>Client: connect(userId, token, device, deviceId)
    Client->>Server: TCP handshake
    Client-->>Service: onStateChanged(connected)
    Client->>Server: BindRequest(userId, token, device, deviceId)
    Server-->>Client: BindResponse(code, serverId)
    alt code == 0
        Client-->>Service: onStateChanged(authenticated)
        Client->>Client: start HeartbeatManager
    else code != 0
        Client-->>Service: onBindFailed(code, message)
        Client-->>Service: onStateChanged(disconnected)
    end
```

Key points:

- **TCP connected ≠ usable**: business messages may only be sent after `authenticated` (`BindResponse.code == 0`) — check `service.isAuthenticated`.
- **Token verification happens server-side**: the SDK simply passes `token` through; the server's `ImTokenVerifier` validates it and extracts the userId. Failure returns `code != 0` and triggers `onBindFailed`.
- **serverId is returned**: after a successful bind, `service.serverId` exposes the server node ID.

---

## 3. deviceId and Multi-Device Kick

`ImConfig.deviceId` is a **client-persisted unique identifier** (e.g. a UUID) which, combined with `device` (`mobile`/`desktop`/`web`/`pad`), determines the takeover policy:

- Same `userId` + same `deviceId` → treated as a same-device reconnect, the server allows takeover;
- Same `userId` + different `deviceId` → a different device logged in, the server sends `KickNotify` (e.g. code=409) to the old connection.

**Kick handling** (`ImClient._handleKickNotify`):

1. Mark `_kicked = true` and **stop all reconnection**;
2. Stop heartbeat, cancel pending reconnect timers;
3. Invoke `ImEventListener.onKicked(code, message)`;
4. Destroy the socket, set state to `disconnected`.

> After being kicked the SDK never auto-reconnects — the business layer must guide the user to log in again. Persisting `deviceId` is strongly recommended, otherwise every cold start looks like a new device and triggers a kick.

---

## 4. Auto Reconnect

Triggers: socket error / socket done / heartbeat timeout.

- **Foreground**: exponential backoff `reconnectBaseDelay × 2^attempts`, capped at `reconnectMaxDelay` (default `2s → 4s → 8s … 60s`); `PacketCodec.resetSequence()` runs before each reconnect.
- **Background**: fixed 5-minute interval (less battery drain, still self-healing).
- **Attempt limit**: `maxReconnectAttempts` (`null` = unlimited).
- **Generation guard**: the `_connectGeneration` counter prevents a stale `disconnect` from clobbering a newer `connect`'s state.

See [Messaging: Heartbeat & Auto-Reconnect](Messaging-Heartbeat-and-Auto-Reconnect) and [Background & Foreground Lifecycle](Background-and-Foreground-Lifecycle) for details.

---

## 5. Sending and Receiving

**Send**:

```dart
void send(proto.Packet packet) {
  // Dropped with a log (no exception) when the socket is null (not connected)
  final payload = PacketCodec.encode(packet);
  final frame = FrameCodec.encode(payload);   // prepend varint32 length
  _socket!.add(frame);
}
```

**Receive** (`_onData`): TCP is a byte stream, so the SDK buffers with a `BytesBuilder`, loops `FrameCodec.decode` to slice out all complete frames, decodes each into a `Packet` via `PacketCodec.decode`, then enters `_handlePacket`:

- `bindResp` → process auth result, start heartbeat;
- `kickNotify` → handle kick;
- `heartbeatResp` → feed the heartbeat manager (reset timeout);
- anything else → passed through to `onPacket`, dispatched by `GimImService` to `ImEventListener`.

---

## 6. Lifecycle Method Quick Reference

| Method | Description |
|------|------|
| `GimImService.connect(config)` | Connect and bind-authenticate |
| `GimImService.disconnect()` | Active disconnect |
| `GimImService.reconnectIfNeeded()` | On returning to foreground: check and reconnect immediately |
| `GimImService.pauseForBackground()` | On entering background: pause reconnecting |
| `GimImService.send(packet)` | The single sending exit |
| `GimImService.dispose()` | Release all resources |

---

Previous: [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec) · Next: [Core Concept: Event Listener](Core-Concept-Event-Listener)
