# System services

**Summary.** At boot, `init` starts agentd. When Android finishes booting, AgentCore makes sure long-press
power opens Genie, turns on its own accessibility service, takes the assistant role and, once, the home role.
After that, everything Genie does happens inside the AgentCore process: the assist screen hands the task to the
agent loop, which runs on a background thread next to the accessibility service.

## How it works

### Boot sequence

1. **`init` starts agentd.** Its `.rc` file puts it in the `main` class, running as root in its own SELinux
   domain (`agentd`). It logs its pid, uid and SELinux context, then waits.
2. **The boot animation plays** while `system_server` starts. Genie ships its own animation.
3. **`BOOT_COMPLETED` reaches AgentCore.** Its `BootReceiver` calls `AgentSetup.ensure()`, which:
   - sets the global setting `power_button_long_press` to `5` (assistant), but only if it is unset, so a later
     choice in Settings is respected;
   - adds Genie's accessibility service to `enabled_accessibility_services` and turns accessibility on;
   - takes the assistant role if Genie doesn't hold it;
   - takes the home role once, then remembers it did, so a later choice in Settings is respected.
4. The same receiver also runs on `MY_PACKAGE_REPLACED`, so an updated AgentCore sets itself up again.

AgentCore's home activity also has a HOME intent filter with priority 1, which privileged apps are allowed to
use. On a fresh image that alone can make it the default home.

### First-run setup

Genie's fork of the LineageOS setup wizard adds a page for the OpenAI API key. The wizard starts AgentCore's
`dev.agent.core.SETUP` activity, where the user types the key or scans it from a QR code, or skips and adds it
later in Agent settings. Long-press power only works once setup has finished, because Android ignores the
assist gesture on a phone that isn't provisioned.

### How the parts talk

```
long-press power
      │
      ▼
AssistActivity ── chime, record, transcribe ──▶ AgentLoop.start(text)
      │                                              │
      │ finishes, so the app underneath is on top    ▼
      │                                    agent-loop thread
      │                                    (model calls, tool calls)
      ▼                                              │
HomeActivity ◀── AgentState (phase, mic level) ──────┤
 (the orb)                                           ▼
                                   GenieAccessibilityService
                                   (screen reads, actions, status line)
```

- **AssistActivity → AgentLoop.** A direct call inside the AgentCore process. The loop refuses to start if
  the accessibility service isn't connected or a task is already running.
- **AgentState.** A small in-process state holder. The recorder, the assist screen and the loop write the
  phase (idle, listening, thinking, working, done, error) and the mic level; the home screen's orb listens.
  Done and error fall back to idle after 2.5 seconds.
- **Status line.** While a task runs, a one-line overlay at the top of the screen shows the task and each
  step. It is an accessibility overlay that can't take focus or touches, and the screen reader skips Genie's
  own windows, so the agent never reads its own status line.
- **agentd.** No connection to AgentCore yet. **Planned:** an IPC channel for gated actions and low-level
  input, screen and audio.

## In the source

| Piece | Where |
| --- | --- |
| agentd service definition | `vendor/genie/agentd/agentd.rc` |
| agentd SELinux policy | `vendor/genie/sepolicy/` |
| Boot setup | `BootReceiver.java`, `AgentSetup.java` |
| Setup wizard page | `GenieSetupActivity.java`, `QrScanActivity.java` |
| Assist screen | `AssistActivity.java` |
| Shared state | `AgentState.java` |
| Status line | `StatusOverlay.java` |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. The setup wizard fork is
`packages/apps/SetupWizard`. These repositories aren't public yet.

## Limits and plans

- Long-press power uses Android's stock assistant hook. **Planned:** handling the power key directly in the
  framework.
- agentd does no work yet, and its SELinux policy is still being written.

## Related

- [Layers](layers.md)
- [Invocation](../agent/invocation.md)
- [The agent loop](../agent/agent-loop.md)
