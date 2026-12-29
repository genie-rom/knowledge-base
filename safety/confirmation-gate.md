# Confirmation gate

**Summary.** Some actions can't be undone or affect other people: sending, paying, booking, deleting, posting,
calling. Before one of these, Genie stops, tells you exactly what will happen, and does it only if you say yes. A
yes is good for that one action, once. No, silence or a locked phone all mean it isn't done. The check is code in
AgentCore: the language model can't skip it, and text on a screen can't answer for you.

## Which actions ask

### Taps

Before `tap` acts, the gate looks at the target's **risk text**: its label plus its view id, with the id split
into words (`send_message_button` becomes "send message button", `sendButton` becomes "send Button"). The view
id matters because icon-only controls, such as a paper-plane Send icon, often have no text at all.

Genie asks if the risk text contains any of these words (whole words, any case):

> send, sending, pay, payment, book, request, confirm, place order, order now, buy, purchase, checkout, delete,
> remove, erase, reset, uninstall, post, publish, share, submit, transfer, subscribe, call, dial, accept,
> agree, sign out, log out

The check covers both ways of tapping (the accessibility click and the fallback gesture). Tapping a text field
only focuses it, so that never asks.

### Enter

In chat apps, pressing Enter can send. So `type` with `submit: true` goes ahead unasked only when the field's risk
text looks like a search or address field and contains no risky word:

> search, query, find, url, address, location, destination, where to, to, recipient, recipients, number, phone,
> contact, name, go

### Tools marked `confirm`

Each tool in `tools.json` has a risk level. A tool marked `confirm` (or with no risk level) asks before it runs.
No tool that ships today is marked `confirm`; the taps above are what you will meet.

### Errs on the side of caution

The word list is broad on purpose. It also asks about some harmless controls, like "Share" menus or "Accept" on
a cookie banner. A needless question costs a moment; a missed one could send a message or a payment.

## How Genie asks

The question is built from the action itself, never from the model's description of it:

```
Tap "Send Message" in Messaging? On screen: "555-0123". Text: "Running 15 minutes late".
```

It names the button, the app, the screen's title (its topmost text, usually the contact or a dialog's question),
what is typed in the fields, and up to three amounts of money.

If you are in a voice conversation, Genie asks aloud, and the question is always on a card with **Yes** and
**No** as well. The first answer counts. After a yes, Genie reads the screen again: if it no longer says the same
thing, nothing is pressed and it has to ask again.

### What counts as a spoken yes

Two things must agree:

1. The voice model reports that you approved.
2. Your own words, transcribed separately, are a clear yes in English or Hindi ("yes", "go ahead", "haan, bhej
   do"). "Yes, but change the time", "send it?" or "ok, what does it say" are not.

You must also have started talking after the whole question was heard. If anything is unclear Genie asks again, up
to three times, then gives up. If you say "no, make it five", the agent gets your words, changes the message and
asks again.

### When nobody is there

A [trigger](../agent/triggers.md) runs while you are away, so it doesn't wait. You get a notification with
**Approve** and **Deny**, and the action runs only if you approve within an hour, with the phone unlocked. In
agent mode, which hides notifications, the request comes up as a card once you unlock the phone.

### The agent can't answer itself

Genie operates apps with real taps, so a tap of its own could land on a Yes. Its work therefore stops while its
question is up, a waiting request is never on a card while it works, and Approve doesn't count then either.

## What the model is told

| Result | When |
| --- | --- |
| The action's normal result | You said yes. |
| `DECLINED: ...` | You said no, or did not answer. Quotes your words if you want a change. |
| `WAITING: ...` | A trigger asked with a notification; nothing has happened yet. |
| `BLOCKED: ...` | You can't be asked now, for example because the phone is locked. |

The same question is never put twice in one task after a no.

## In the source

| Piece | Where |
| --- | --- |
| Word lists | `Gate.java` |
| Risk text, title, typed text and amounts | `Screen.java` |
| Checks and questions for `tap` and `type` | `tools/primitives/ScreenPrimitive.java` |
| Check for `confirm` tools | `tools/Toolbox.java` |
| Asking you: card, voice, waiting | `approval/OwnerApprover.java`, `approval/ApprovalCard.java` |
| Judging a spoken answer | `approval/SpokenAsk.java`, `approval/SpokenAnswer.java` |
| Asking for a trigger | `approval/NotificationApprover.java`, `approval/WaitingCard.java` |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`.

## Limits and plans

- Spotting a final tap is a word list, so it can miss an unusual label, or one in a language other than English.
- The title, text and amounts are read off whatever app is open. An app that hides or misstates them makes for a
  poorer question.
- Genie doesn't recognise voices: anyone near the unlocked phone can say yes.
- An app you gave notification access can press a notification's buttons, Approve included, while the phone is
  unlocked.
- Asking aloud has not been tried in a live voice conversation yet; the card and the notification have been tested
  on the emulator.
- **Planned:** answering with a nod or a shake of the head (front camera), or a tap on the back of the phone.
- **Planned:** a fast classifier that judges risk alongside the word list. It may only add caution: if either says
  risky, Genie asks.

## Related

- [Prompt injection](prompt-injection.md)
- [Tools](../agent/tools.md)
- [Triggers](../agent/triggers.md)
- [Layers](../architecture/layers.md)
