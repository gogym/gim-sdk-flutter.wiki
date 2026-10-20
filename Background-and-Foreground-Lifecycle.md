# Background & Foreground Lifecycle

[中文](前后台与生命周期) | **English**

Mobile apps switch between foreground and background constantly, and OSes impose different limits on background network access and timers. GIM Flutter SDK provides the `pauseForBackground` / `reconnectIfNeeded` hooks — pair them with `WidgetsBindingObserver` for a "battery-friendly in background, instant recovery in foreground" experience.

---

## 1. Lifecycle Hooks

| Method | When | Behavior |
|------|------|------|
| `GimImService.pauseForBackground()` | App enters background | Sets `_backgrounded=true` and **only cancels pending reconnect timers**; does not drop live connections or stop the heartbeat |
| `GimImService.reconnectIfNeeded()` | App returns to foreground | Skips if the connection is still alive; otherwise resets the reconnect counter and reconnects immediately |
| `GimImService.disconnect()` | Explicit logout | Closes the connection, stops the heartbeat, resets the sequence |
| `GimImService.dispose()` | Page/app destroyed | Releases the client, clears listeners, disposes the state `ValueNotifier` |

---

## 2. Design Motivation

- **Keep links alive in background**: some OSes allow short-lived background networking. If the connection is still alive, keep using it (heartbeat maintained) — faster than forcing a disconnect and reconnect;
- **No aggressive reconnecting in background**: broken links don't churn through backoff retries in the background (saves battery, avoids pointless attempts) — only a fixed 5-minute fallback remains;
- **Instant recovery in foreground**: calling `reconnectIfNeeded` on resume cancels stale backoff waits and reconnects + re-authenticates immediately.

Both `pauseForBackground` and `reconnectIfNeeded` are **short-circuited when kicked** (`_kicked==true` → no reconnect), matching the "kick means re-login" semantics.

---

## 3. Standard Integration Template

```dart
class ImLifecycleBinding with WidgetsBindingObserver {
  final GimImService service;
  ImLifecycleBinding(this.service);

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    switch (state) {
      case AppLifecycleState.resumed:
        // Back to foreground: check connection, reconnect immediately if needed
        service.reconnectIfNeeded();
        break;
      case AppLifecycleState.paused:
      case AppLifecycleState.inactive:
      case AppLifecycleState.detached:
      case AppLifecycleState.hidden:
        // Entering background: pause reconnecting (don't drop live connections)
        service.pauseForBackground();
        break;
    }
  }
}

// Register
final binding = ImLifecycleBinding(service);
WidgetsBinding.instance.addObserver(binding);

// Unregister (on destroy)
WidgetsBinding.instance.removeObserver(binding);
```

---

## 4. Connection Lifecycle Overview

```
Login → connect(config)
        │ TCP + BindRequest
        ▼
   authenticated (ready to send/receive, heartbeat started)
        │
   ┌────┴─────────────┬──────────────────┐
   ▼                  ▼                  ▼
Network error /     KickNotify       Enter background
heartbeat timeout     |                  |
   ▼                  ▼                  ▼
reconnecting        disconnected      pauseForBackground
(exp backoff,       (all reconnects    (live link keeps going,
 bg fixed 5min)      stopped,           broken ones not retried)
   |                 onKicked)             |
   └────► resume: reconnectIfNeeded ◄─────┘
                │ immediate reconnect + re-auth
                ▼
            authenticated

Logout / destroy → disconnect() / dispose()
```

---

## 5. Coordinating with App State

Drive login state and message-deliverability hints with `connectionState` (`ValueNotifier`):

```dart
ValueListenableBuilder<ImConnectionState>(
  valueListenable: service.connectionState,
  builder: (context, state, _) {
    if (state == ImConnectionState.authenticated) {
      return ChatPage();
    }
    if (state == ImConnectionState.reconnecting) {
      return ReconnectingBanner();
    }
    return OfflinePlaceholder();
  },
);
```

- `onKicked` → clear login state, navigate to the login page (the SDK has already stopped reconnecting — you just switch pages);
- `onBindFailed` → token expired/invalid: refresh the token, then `connect` again.

---

## 6. Resource Release Order

```dart
Future<void> logout() async {
  await rtcEngine?.dispose();        // 1. Release call engine media resources first
  await groupRtcEngine?.dispose();
  await service.disconnect();        // 2. Disconnect
  service.dispose();                 // 3. Release service and state
  WidgetsBinding.instance.removeObserver(binding);  // 4. Unregister lifecycle observer
}
```

> Release RTC before disconnecting — otherwise the signaling channel would already be closed when a call ends, and the hangup signal couldn't be sent.

---

Previous: [Config Reference: ImConfig](Configuration-Reference-ImConfig) · Back to: [Home](Home-EN)
