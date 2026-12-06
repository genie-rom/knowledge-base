# Reading the screen

**Summary.** Genie doesn't take screenshots or guess from pixels. Its accessibility service reads the
frontmost app's interface straight from Android, as the tree of elements the app exposes, and turns it into a
short numbered list: one line per useful element, with its role, its text and its state. The model refers to
elements by number, and the number points to exactly that element. The whole list is wrapped in a tag that
marks it as untrusted data.

## How it works

### Which window

Android lists windows top first. Genie takes:

1. the active window, if it is an app or system window that isn't Genie's own;
2. otherwise the topmost app window;
3. otherwise the root of the active window.

SystemUI windows are skipped unless active, and Genie's own windows (the status line, the assist panel) are
always skipped, so the agent never reads itself.

### Walking the tree

Genie walks the window's tree depth first, keeping an element when it is visible, has a size on screen, and is
either actionable (clickable, long-clickable, editable, checkable or scrollable) or carries text.

- **Label.** The element's text, else its content description, else its hint. A clickable element without
  text of its own takes its children's text joined with `·`. Labels are cut at 80 characters.
- **Duplicates.** Plain text that only repeats its clickable parent's label is dropped.
- **Passwords.** A password field shows as `(password field)`; its contents are never read.
- **Icon-only controls.** If an element has no label, its view id is shown instead, for example
  `(send_message_button)`.
- **Limits.** At most 120 elements, 1,500 visited nodes and a depth of 40. If elements are cut, the list says
  so and suggests scrolling.

### The format

An illustrative snapshot, as the model receives it after a tap:

```
Tapped [4] "Messages".
<screen untrusted="true">
app: com.android.messaging
[1] button (back_button) {click}
[2] text "Mum"
[3] list {scroll}
[4] text "Are you coming for dinner?"
[5] field "Text message" {click,edit,focused}
[6] button (send_message_button) {click,disabled}
</screen>
```

- The first line is the result of the action that produced this screen.
- `app:` is the package name of the frontmost app.
- Each element is `[id] role "label" {flags}`.
- **Roles:** `field`, `switch`, `checkbox`, `radio`, `button`, `list`, `image`, `item`, `text`.
- **Flags:** `click`, `edit`, `scroll`, `on`/`off` (for checkable elements), `selected`, `focused`,
  `disabled`.

### Ids and staleness

Ids are positions in the latest snapshot. When a tool gets an id, Genie refreshes that element first. If it
no longer exists because the screen changed, the tool doesn't guess: it returns an error and a fresh screen,
and the model picks again.

### Waiting for the screen to settle

After an action, Genie waits at least 300 ms, then until no window events have arrived for 350 ms, at most
2.5 seconds, before reading the screen again. This lets animations and page loads finish.

### Why not screenshots

- **Exact.** The tree says what each element is and whether it is clickable, editable or disabled. A
  screenshot only shows pixels.
- **Small and fast.** A screen is a few hundred tokens of text instead of an image.
- **Precise taps.** Tapping `[6]` acts on that element, not on coordinates the model estimated.
- **Works across toolkits.** Classic Android views, Jetpack Compose, Flutter and web views all expose
  accessibility trees.

## In the source

| Piece | Where |
| --- | --- |
| Snapshot and format | `Screen.java` |
| Settling after actions | `GenieAccessibilityService.java` (`settle`) |
| Wrapping as untrusted | `PhoneTools.java` (`look`) |
| Service configuration | `vendor/genie/AgentCore/res/xml/genie_accessibility.xml` |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. These repositories aren't public yet.

## Limits and plans

- Apps that draw their own interface without accessibility information (some games, maps, image editors)
  show few or no elements. **Planned:** a vision fallback for those screens only.
- Very long screens are cut at 120 elements; the model has to scroll to see the rest.

## Related

- [Tools](tools.md)
- [Prompt injection](../safety/prompt-injection.md)
