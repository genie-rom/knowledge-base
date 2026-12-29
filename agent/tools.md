# Tools

**Summary.** The model never touches Android directly. It calls tools, and every tool is data: an entry in
one file, `assets/tools.json`, naming a primitive (a small piece of code such as `screen` or `intent`) and
filling in its fields. Adding a tool built from an existing primitive needs no code. Each tool says which
models may use it (the agent loop, the voice model, or a [trigger](triggers.md) acting unattended) and how
risky it is. Every result is a line the model reads; screen and notification text comes back marked as
untrusted.

## How it works

### Rules every tool follows

1. **Shortcuts first, touch as fallback.** If an intent or API can do the job (`set_alarm`, `youtube_search`),
   Genie uses it instead of operating the app's screens.
2. **Every screen action returns the new screen.** The result starts with a one-line summary, then the screen
   snapshot (see [reading the screen](reading-the-screen.md)).
3. **Ids refer to the last snapshot.** If the element is gone, the tool returns an error and a fresh screen.
4. **Results are untrusted data.** Screen text comes back inside `<screen untrusted="true">`, notifications
   inside `<notifications untrusted="true">`.
5. **Errors are results, not crashes.** A failing tool returns `ERROR: ...` so the model can recover.
6. **Strict schemas.** Every parameter is required and no extra parameters are allowed.

### An entry in `tools.json`

```json
{
  "name": "set_alarm",
  "description": "Set an alarm in the Clock app without opening it; ...",
  "params": {
    "hour": { "type": "integer", "description": "Hour, 0-23 (24-hour clock)" },
    "minute": { "type": "integer", "description": "Minute, 0-59" },
    "label": { "type": "string", "description": "Short label shown when it rings" }
  },
  "for": ["task", "trigger"],
  "risk": "act",
  "run": {
    "use": "intent",
    "action": "android.intent.action.SET_ALARM",
    "extras": {
      "android.intent.extra.alarm.HOUR": "{hour}",
      "android.intent.extra.alarm.MINUTES": "{minute}",
      "android.intent.extra.alarm.MESSAGE": "{label}",
      "android.intent.extra.alarm.SKIP_UI": true
    }
  },
  "says": "Alarm set in Clock: hour {hour}, minute {minute}, label \"{label}\"."
}
```

| Field | Meaning |
| --- | --- |
| `name`, `description` | What the model calls, and what it reads to choose the tool. |
| `params` | Parameter schemas; all are required. |
| `for` | Who may use it: `task` (the agent loop), `voice` (the live voice model, for quick tools it calls itself), `trigger` (a trigger acting with nobody at the phone; never screen tools). |
| `risk` | `read`, `act` or `confirm`. Anything else counts as `confirm`. A `confirm` tool runs only after the owner says yes; see the [gate](../safety/confirmation-gate.md). No shipped tool is `confirm` yet. |
| `asks` | For `confirm`: the question put to the owner, with `{placeholders}`. Without it they are asked with the tool's name and arguments. |
| `run` | The primitive call: `use` names the primitive, the other fields are its inputs, with `{placeholders}` for arguments. A placeholder alone in a string keeps the argument's type (a number stays a number). Arguments are only ever substituted as values, never parsed again, so they cannot inject commands. |
| `says` | Optional reply on success. |
| `then` | Optional `screen`: also return the new screen. |
| `context` | Optional label: the tool runs when a session starts and its output goes into the instructions (the time, as `Now: ...`). |

A broken entry is logged and skipped, so one typo cannot take the agent down.

### Primitives

The only code. A new primitive is written only for something no existing one can reach.

| Primitive | What it does |
| --- | --- |
| `screen` | Accessibility: read the screen, tap, type, scroll, back, home, open an app |
| `intent` | Starts an activity from an intent, with typed extras |
| `settings` | Reads or writes one Android setting (system, secure or global) |
| `shell` | Runs a program with no shell, as AgentCore's system uid or as root through agentd's allowlist. A tool can list several `steps`; each comes back under its label, and one that fails reads "unavailable" without failing the rest |
| `camera` | The torch |
| `notifications` | Reads the notification log |
| `triggers` | Sets up, lists and removes [triggers](triggers.md) |

### Today's tools

| Tool | For | What it does |
| --- | --- | --- |
| `read_screen` | task | Returns the current screen. Used only when there is no screen yet. |
| `tap` | task | Taps an element. Checked by the [gate](../safety/confirmation-gate.md) first. |
| `type` | task | Replaces the text in a field; `submit` presses Enter or Search, allowed only in search-like fields. Refuses password fields. |
| `scroll` | task | Scrolls a list up or down. |
| `back`, `home` | task | The system back and home actions. |
| `open_app` | task | Opens an installed app by its launcher name; if none matches, the error lists every app. |
| `youtube_search` | task | Opens YouTube search results through a URL intent. |
| `flashlight` | task, voice, trigger | Turns the torch on or off. |
| `time` | task, voice, trigger | The date, time and time zone; also given to every model at the start as `Now: ...`. |
| `get_notifications` | task, voice, trigger | What came in during the last N minutes, including dismissed notifications. |
| `resource_usage` | task, voice, trigger | CPU and memory (totals and the busiest processes, read as root through agentd), GPU load on Adreno GPUs, battery and free storage. |
| `wake_locks` | task, voice, trigger | Which apps kept the phone awake with the screen off, from Genie's [hook](../architecture/manager-hooks.md) in the power manager. |
| `block_wake_locks` | task, voice | Stops one app's own wake locks from keeping the phone awake, or lets them again. |
| `set_alarm` | task, trigger | Sets a Clock alarm at the next occurrence of an hour and minute, with a label, without opening Clock. |
| `cancel_alarm` | task, trigger | Turns off the Clock alarm with a label. Moving an alarm is cancel, then set. |
| `add_time_trigger` | task | A [trigger](triggers.md) at a time or on a cron schedule. |
| `add_notification_trigger` | task | A trigger on notifications from one app. |
| `add_call_trigger` | task | A trigger on a missed or incoming call. |
| `list_triggers` | task, voice | The triggers Genie is waiting on. |
| `remove_trigger` | task, voice | Removes a trigger by number. |

The voice model also has three controls of its own, outside `tools.json`: `run_task` (hand a task to the agent
loop), `cancel_task` and `end_conversation`.

### Results the model sees

| Prefix | Meaning |
| --- | --- |
| `Tapped`, `Typed into`, `Opened`, `Alarm set`, ... | The action ran. |
| `ERROR:` | The action couldn't run (unknown tool, element gone, bad input, no such app). |
| `DECLINED:` | The owner said no or did not answer, so a final action was not done. It may quote a change they want. |
| `WAITING:` | A trigger's final action waits for the owner to approve it. It has not happened. |
| `BLOCKED:` | A final action needs the owner's yes and they cannot be asked now, for example because the phone is locked. |
| `REFUSED:` | The action is never allowed, such as typing into a password field. |

## In the source

| Piece | Where |
| --- | --- |
| Every tool | `vendor/genie/AgentCore/assets/tools.json` |
| Reading the file | `tools/ToolCatalog.java`, `tools/ToolSpec.java` |
| Filling in arguments | `tools/Template.java` |
| The set one model may use, the risk rule | `tools/Toolbox.java` |
| Primitives | `tools/primitives/` |
| Gate checks | `Gate.java` |

Java paths are under `vendor/genie/AgentCore/src/dev/agent/core/`.

## Limits and plans

**Planned** tools, grouped by what they do:

| Group | Tools |
| --- | --- |
| Look | `screenshot` (only when the screen has no elements), `current_app` |
| Touch | `long_press`, `wait_for(text)` |
| Shortcuts | `open_link`, `call`, `send_sms`, calendar add and query, `navigate_to`, `play_media`, toggles (Wi-Fi, Bluetooth, Do Not Disturb), `set_volume` |
| Know | `find_contact`, `calendar_today`, `location`, `battery` |
| Find | `find_tool(query)` over the catalog, every app's exported intents and app functions |
| Talk | `ask_user` |
| Remember | `remember`, `recall` |

The aim is a small core set per call, with the long tail reached through `find_tool`.

## Related

- [The agent loop](agent-loop.md)
- [Triggers](triggers.md)
- [Reading the screen](reading-the-screen.md)
- [Confirmation gate](../safety/confirmation-gate.md)
