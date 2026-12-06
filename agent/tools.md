# Tools

**Summary.** The model never touches Android directly. It calls tools from one registry in AgentCore. Each
tool has a name, a description, a strict JSON schema and a handler. Every action returns a one-line result
followed by the new screen, so the model doesn't need a separate look step after each action. Eight tools
exist today: `read_screen`, `tap`, `type`, `scroll`, `back`, `home`, `open_app` and `youtube_search`.

## How it works

### Rules every tool follows

1. **Shortcuts first, touch as fallback.** If an intent or API can do the job, Genie uses it instead of
   operating the app's screens.
2. **Every action returns the new screen.** The result starts with a one-line summary, then the screen
   snapshot (see [reading the screen](reading-the-screen.md)).
3. **Ids refer to the last snapshot.** If the element is gone, the tool returns an error and a fresh screen.
4. **Results are untrusted data.** Screen text comes back inside `<screen untrusted="true">`.
5. **Errors are results, not crashes.** A failing tool returns `ERROR: ...` so the model can recover.
6. **Strict schemas.** Every parameter is required and no extra parameters are allowed.

### Today's tools

| Tool | Parameters | What it does |
| --- | --- | --- |
| `read_screen` | none | Returns the current screen. Used only when there is no screen yet, since every action already returns one. |
| `tap` | `id` | Taps an element. Uses the accessibility click action on the element or its nearest clickable parent, else a short tap gesture at the element's centre. Checked by the gate first. |
| `type` | `id`, `text`, `submit` | Replaces the text in an editable field. With `submit: true` it also presses the keyboard's Enter or Search key, which the gate allows only in search-like fields. Refuses password fields. |
| `scroll` | `id`, `direction` (`down` or `up`) | Scrolls a list. `id: 0` scrolls the first scrollable list on screen. |
| `back` | none | Presses the system back action. |
| `home` | none | Goes to the home screen. |
| `open_app` | `name` | Opens an installed app by its launcher name: an exact match first, else the first name containing it. If nothing matches, the error lists every installed app so the model can try again. |
| `youtube_search` | `query` | Opens YouTube search results for the query through a URL intent, skipping the YouTube interface. |

### Results the model sees

| Prefix | Meaning |
| --- | --- |
| `Tapped`, `Typed into`, `Scrolled`, `Opened`, ... | The action ran; the new screen follows. |
| `ERROR:` | The action couldn't run (unknown tool, element gone, nothing to scroll, no such app). |
| `BLOCKED (dry-run):` | The gate stopped a final action. See [confirmation gate](../safety/confirmation-gate.md). |
| `REFUSED:` | The action is never allowed, such as typing into a password field. |

### Adding a tool

A tool is a subclass of `Tool` registered in `PhoneTools.register()`:

```java
add(new Tool("open_link",
        "Open a web link in the browser.",
        Tool.schema("url", "string", "The full https:// link")) {
    @Override String run(JSONObject a) {
        // do the work, then return a one-line summary plus the new screen
        return afterAction("Opened " + a.optString("url") + ".");
    }
});
```

`Tool.schema()` builds a strict schema from name, type and description triples; `Tool.enumProp()` restricts a
string to fixed values. The tool's description is what the model reads, so it should say when to use it. Any
tool that can complete a final action must go through the gate.

## In the source

| Piece | Where |
| --- | --- |
| Registry and tools | `PhoneTools.java` |
| Tool base class and schemas | `Tool.java` |
| Gate checks | `Gate.java` |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. These repositories aren't public yet.

## Limits and plans

**Planned** tools, grouped by what they do:

| Group | Tools |
| --- | --- |
| Look | `screenshot` (only when the screen has no elements), `current_app`, `get_notifications` |
| Touch | `long_press`, `wait_for(text)` |
| Shortcuts | `open_link`, `call`, `send_sms`, `set_alarm`, calendar add and query, `navigate_to`, `play_media`, toggles (Wi-Fi, Bluetooth, Do Not Disturb, torch), `set_volume` |
| Know | `find_contact`, `calendar_today`, `location`, `battery`, `time` |
| Find | `find_app_action(query)`: search every app's exported intents and app functions |
| Talk | `say`, `ask_user`, `confirm` (routed to the hard gate) |
| Remember | `remember`, `recall` |

The aim is a small core set of about 15 tools per call, with the long tail of app actions reached through
`find_app_action`.

## Related

- [The agent loop](agent-loop.md)
- [Reading the screen](reading-the-screen.md)
- [Confirmation gate](../safety/confirmation-gate.md)
