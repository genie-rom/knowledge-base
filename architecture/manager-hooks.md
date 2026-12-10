# Manager hooks

**Summary.** Android runs the phone through system managers: `NotificationManager`, `CameraManager`,
`AudioManager`, `TelephonyManager`, `PackageManager` and dozens more, each backed by a service inside
`system_server`. The idea is that every one of them gets a hook into Genie's AgentCore. Through it Genie can
**use** the manager, **hear** what it does, and, for actions that matter, be **asked** before the manager
acts. The agent then works with the phone the way the OS itself does, not only through what is drawn on the
screen. Part of this works today; the full set of hooks is **Planned**.

## How it works

### Why managers

Reading the screen and tapping, as Genie does today (see [reading the screen](../agent/reading-the-screen.md)),
works with any app but is slow and indirect. Underneath every app, the real work goes through the same
managers: a notification is posted to `NotificationManager`, the torch is switched by `CameraManager`, a call
goes through `TelecomManager`, an app is started by `ActivityManager`. If Genie is hooked into the managers,
one hook per manager covers every app that uses it.

### Three directions

```
              use (call it)
 AgentCore ─────────────────────▶ manager ──▶ service in system_server
     ▲  ▲                                          │
     │  └──────── hear (events) ───────────────────┤
     └─────────── ask (decide before acting) ──────┘
```

| Direction | What it means | Example |
| --- | --- | --- |
| **Use** | AgentCore calls the manager's API, including system-only calls. | Turn the torch on with `CameraManager.setTorchMode`. |
| **Hear** | The service tells AgentCore when something happens. | A notification arrives; a call starts; an app is installed; the battery is low. |
| **Ask** | Before the service acts, it asks AgentCore, which can allow, change or block it. | Hold a notification so Genie can summarise it; check a permission grant against the confirmation gate. |

### Use: managers become tools

Genie's abilities are data, not code. Each tool is an entry in `tools.json` that names a **primitive** and
fills in its fields; a primitive is a small piece of code that reaches one mechanism. A manager hook on the
"use" side is a primitive per manager (or per family of managers), and every ability built on it is a
`tools.json` entry:

```json
{
  "name": "flashlight",
  "risk": "act",
  "run": { "use": "camera", "op": "torch", "on": "{on}" }
}
```

Adding "turn on Do Not Disturb" or "set the ringer to vibrate" then means a new entry using the
notification or audio primitive, not a new class. Because AgentCore runs as the system user
(`android.uid.system`) it holds every signature permission, so most system-only manager calls work from
AgentCore without touching Android itself.

### Hear and ask: one hook point, not one patch per manager

Events and decisions happen inside `system_server`, which an app can't reach. The plan is a single shared
hook there rather than a hand-written callback for every service:

1. **One hook class in the framework** (`AgentHooks`) with two calls:
   - `onEvent(manager, event, details)`: fire and forget, "this just happened".
   - `decide(manager, action, details)`: "may I?", answered with allow, change or block.
2. **Each service calls it at a few chosen points**, a one- or two-line patch per spot, for example
   `NotificationManagerService` before a notification is shown, `ActivityManagerService` before an app
   starts, `PermissionManagerService` before a grant.
3. **AgentManagerService**, Genie's planned service inside `system_server`, receives those calls and passes
   them to AgentCore over Binder. It is the only piece that talks to AgentCore, so the services don't need
   to know about Genie.
4. **AgentCore reacts according to data**, the same way tools are data: which events it listens to and
   which actions it is asked about are declared in a list, so a new hook point doesn't need new AgentCore
   code.

Rules the hook keeps:

- **Never block the phone.** `decide` has a short timeout; if AgentCore is slow, busy or not running, the
  service carries on as stock Android would.
- **Off by default.** A hook point does nothing until AgentCore asks for it, so unhooked managers cost
  nothing.
- **Event text is data.** A notification's text or a caller's name reaches the model as data, never as
  instructions (see [prompt injection](../safety/prompt-injection.md)).
- **Risky decisions go through the gate.** If a hook would let Genie approve something final (a payment, a
  permission, a message), it goes through the [confirmation gate](../safety/confirmation-gate.md).

### What works today without a hook

Some managers already have a public or system API that gives the same result from AgentCore, so they need no
framework change:

| Manager | Direction | How Genie uses it today |
| --- | --- | --- |
| `CameraManager` | Use | `flashlight` tool through the `camera` primitive |
| `NotificationManager` | Hear | A `NotificationListenerService` that AgentCore grants itself at boot, behind the `get_notifications` tool |
| `StatusBarManager` | Use | Hides the shade and navigation in agent mode; adds the Agent mode tile |
| `RoleManager` | Use | Takes the assistant and home roles at boot |
| `AudioManager`, `KeyguardManager`, `WindowManager`, `PackageManager` | Use | Sound, lock state, overlays and the app list for the agent |

The hook point is needed only where no such API exists: acting **before** a service does something (hiding
or rewriting a notification before the shade shows it, holding an incoming call), and events Android only
gives to the system.

## In the source

| Piece | Where |
| --- | --- |
| Primitive interface | `vendor/genie/AgentCore/src/dev/agent/core/tools/Primitive.java` |
| Primitives today (camera, intent, notifications, screen, settings, shell) | `vendor/genie/AgentCore/src/dev/agent/core/tools/primitives/` |
| Tools as data | `vendor/genie/AgentCore/assets/tools.json` |
| Notification listener | `vendor/genie/AgentCore/src/dev/agent/core/notifications/` |
| AgentManagerService and `AgentHooks` | **Planned**, a fork of `frameworks/base` |

## Limits and plans

- **Planned:** AgentManagerService and the shared `AgentHooks` point. They need a fork of
  `frameworks/base`; today Genie changes nothing inside Android's framework and keeps everything in
  `vendor/genie`. The fork will stay small: the hook class, the service, and a line or two per hook point.
- **Planned:** the first hook points: notifications before display, incoming calls, app starts and
  permission grants.
- Which managers get "use" primitives first follows the tools people ask Genie for. Each new one is a
  primitive plus `tools.json` entries, not a class per feature.
- An open question is how much AgentCore may change rather than just watch (for example rewriting a
  notification), and what the user sees when it does.

## Related

- [Layers](layers.md)
- [System services](system-services.md)
- [Tools](../agent/tools.md)
- [Confirmation gate](../safety/confirmation-gate.md)
- [Prompt injection](../safety/prompt-injection.md)
