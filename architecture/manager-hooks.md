# Manager hooks

**Summary.** Android runs the phone through system managers: `NotificationManager`, `CameraManager`,
`AudioManager`, `TelephonyManager`, `PackageManager` and dozens more, each backed by a service inside
`system_server`. The idea is that every one of them gets a hook into Genie's AgentCore. Through it Genie can
**use** the manager, **hear** what it does, and, for actions that matter, be **asked** before the manager
acts. The agent then works with the phone the way the OS itself does, not only through what is drawn on the
screen. The shared hook point and its first hook, wake locks, are built; more hook points are **Planned**.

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
| **Ask** | Before the service acts, it checks the owner's rules, which AgentCore set, and may refuse. | Stop a blocked app's wake locks from keeping the phone awake; later, refuse an app the mic. |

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

Events and decisions happen inside `system_server`, which an app can't reach. Genie adds one shared hook
there rather than a hand-written callback for every service. It lives in Genie's fork of `frameworks/base`
(`genie-rom/android_frameworks_base`):

1. **One hook class, `AgentHooks`.** Services call it at a few chosen spots, one line each.
   - **Hear:** a service reports what happened. The record stays in `system_server` and is read when
     asked, so nothing is sent to AgentCore per event.
   - **Ask:** `allow(hook, package)` says whether something may go ahead, answered from the owner's rules,
     which are also kept in `system_server`.
2. **`AgentManagerService`**, Genie's service in `system_server`, keeps the rules (saved in
   `/data/system/genie/rules.txt`) and answers questions about what the hooks heard. It is published as
   `genie_agent`, and AgentCore uses it with `cmd genie_agent ...` through the `shell` primitive. That makes
   each ability a `tools.json` entry, with no AIDL and no framework stubs in AgentCore.
3. **Each service calls `AgentHooks` at its own spots**, a line or two per spot.

Rules the hook keeps:

- **Never wait on AgentCore.** Hook points sit on hot, synchronous paths: a wake lock is taken while
  `PowerManagerService` holds its lock. So `AgentHooks` never calls out over Binder, takes no lock but its
  own, and never throws. "Ask" is answered from rules AgentCore set earlier, not by asking AgentCore in
  the moment.
- **Off by default.** With no rules, every `allow` is yes and the phone behaves like stock Android.
- **Only Genie and adb.** `genie_agent` accepts only the root, system (AgentCore) and shell (adb) uids, and
  SELinux lets only `system_app` and `shell` find it.
- **Event text is data.** Anything a hook hears reaches the model as data, never as instructions (see
  [prompt injection](../safety/prompt-injection.md)).

### The first hook: wake locks

A partial wake lock keeps the CPU awake with the screen off; an app holding one too long drains the battery.
Android has no API, even for system apps, to watch other apps' wake locks as they happen or to refuse them,
so this is where the fork starts.

- **Hear:** `PowerManagerService` reports when a partial wake lock starts and stops keeping the phone awake.
  The time is charged to the app the lock works for (its WorkSource), so a job or alarm the system holds
  for an app counts for that app. `cmd genie_agent wakelocks 60` lists the apps that kept the phone awake
  in the last hour, longest first, with the locks' names.
- **Ask:** while the owner blocks an app (`cmd genie_agent block power.wakelock com.example.app`), that
  app's own partial wake locks are disabled, the same way Android disables a cached app's. Its background
  work (music, downloads, syncing) may stop while the screen is off. Unblocking re-enables them at once.
- **Tools:** `wake_locks(minutes)` (task, voice, trigger) and `block_wake_locks(package, blocked)` (task,
  voice), both on the `shell` primitive. See [tools](../agent/tools.md).

### What works today without a hook

Most managers already have a public or system API that gives the same result from AgentCore, and those stay
outside the fork. Checked against Android 17's system API:

| Manager | Direction | Existing API |
| --- | --- | --- |
| `CameraManager` | Use | `flashlight` tool through the `camera` primitive |
| `NotificationManager` | Hear | A `NotificationListenerService` that AgentCore grants itself at boot, behind the `get_notifications` tool |
| `NotificationManager` | Ask | The notification assistant (`NotificationAssistantService`) sees each notification before the shade and can hide, classify or summarise it. Not used yet |
| `StatusBarManager` | Use | Hides the shade and navigation in agent mode; adds the Agent mode tile |
| `RoleManager` | Use | Takes the assistant and home roles at boot |
| `AudioManager`, `KeyguardManager`, `WindowManager`, `PackageManager` | Use | Sound, lock state, overlays and the app list for the agent |
| Telecom | Ask | `CallScreeningService` can reject or silence a call |
| `ActivityManager` | Ask | `IActivityController` (hidden API) can block an app start |
| Permissions | Hear | `OnPermissionsChangedListener` reports grants |
| `AppOpsManager` | Hear | `startWatchingActive` reports mic, camera and location use |
| Clipboard | Hear | A platform-signed app may hold `READ_CLIPBOARD_IN_BACKGROUND` |

A hook point is added only where no such API exists.

## In the source

| Piece | Where |
| --- | --- |
| `AgentHooks`, `AgentManagerService` | `frameworks/base`: `services/core/java/com/android/server/genie/` |
| Wake lock hook | `frameworks/base`: `services/core/java/com/android/server/power/PowerManagerService.java` |
| Starting the service | `frameworks/base`: `services/java/com/android/server/SystemServer.java` |
| SELinux for `genie_agent` | `vendor/genie/sepolicy/genie_agent.te`, `service_contexts` |
| Primitive interface | `vendor/genie/AgentCore/src/dev/agent/core/tools/Primitive.java` |
| Primitives | `vendor/genie/AgentCore/src/dev/agent/core/tools/primitives/` |
| Tools as data | `vendor/genie/AgentCore/assets/tools.json` |
| Notification listener | `vendor/genie/AgentCore/src/dev/agent/core/notifications/` |

The fork's history is Lineage's own `lineage-24.0` commits on a snapshot of the AOSP commit they start from,
because AOSP's full history holds files over 100 MB that GitHub refuses (`tools/replay-history` in the scripts
repo).

## Limits and plans

- **Planned:** more hook points where Android has no API: refusing an app's mic, camera or location use at
  the moment it starts (`AppOpsService`), and refusing clipboard reads (`ClipboardService`).
- **Planned:** live events. Today a hook's record is read when asked; a trigger on "an app held a wake lock
  for over 10 minutes" needs `AgentManagerService` to tell AgentCore, rate-limited.
- Wake lock rules are per app and always on. Conditions such as "only at night" are not supported yet.
- The record keeps the last 20,000 wake locks; on a busy phone that may be less than a day.
- An open question is how much AgentCore may change rather than just watch (for example rewriting a
  notification), and what the user sees when it does.

## Related

- [Layers](layers.md)
- [System services](system-services.md)
- [Tools](../agent/tools.md)
- [Confirmation gate](../safety/confirmation-gate.md)
- [Prompt injection](../safety/prompt-injection.md)
