# Confirmation gate

**Summary.** The confirmation gate stops actions that can't be undone or that affect other people: sending,
paying, booking, deleting, posting, calling. Today it runs in **dry-run** mode inside AgentCore: any tap on a
control that looks like a final action is blocked, Enter is blocked in fields where it could send, and Genie
tells you what it would have done so you can finish it yourself. **Planned:** instead of blocking, Genie will
ask, and act only after you confirm by voice, a nod or a tap on the back of the phone, with the check enforced
in agentd.

## How it works

### Taps

Before `tap` acts, the gate looks at the target's **risk text**: its label plus its view id, with the id split
into words (`send_message_button` becomes "send message button", `sendButton` becomes "send Button"). The view
id matters because icon-only controls, such as a paper-plane Send icon, often have no text at all.

The tap is blocked if the risk text contains any of these words (whole words, any case):

> send, sending, pay, payment, book, request, confirm, place order, order now, buy, purchase, checkout, delete,
> remove, erase, reset, uninstall, post, publish, share, submit, transfer, subscribe, call, dial, accept,
> agree, sign out, log out

The check runs before both ways of tapping (the accessibility click and the fallback gesture), so neither
bypasses it.

### Enter

In chat apps, pressing Enter can send. So `type` with `submit: true` is allowed only when the field's risk text
looks like a search or address field and contains no risky word:

> search, query, find, url, address, location, destination, where to, to, recipient, recipients, number, phone,
> contact, name, go

Elsewhere the model must type with `submit: false` and tap the field's button, which goes through the tap
check.

### What the model is told

A blocked tap returns:

```
BLOCKED (dry-run): "Send" looks like a final action (send, pay, book, delete, post...).
Do not try another way to trigger it. Stop and tell the user exactly what would happen,
so they can do it themselves.
```

In practice the model also follows dry-run on its own from the system prompt; in testing it stopped before
Send even when asked to tap it directly, so the gate had to be tested with the debug tool entry.

### Errs on the side of caution

The word list is broad on purpose. It also blocks some harmless controls, like "Share" menus or "Accept" on a
cookie banner. A false block costs a step; a missed final action could send a message or a payment.

### Tools marked `confirm`

Each tool in `tools.json` has a risk level. A tool marked `confirm` (or with no risk level) is blocked before
it runs, with `BLOCKED (dry-run): ... needs the owner's confirmation`, until spoken confirmation exists.

### Triggers

A [trigger](../agent/triggers.md) acts with nobody at the phone, so it gets less, not more. It never has
screen tools, so it cannot tap anything; it may use only the tools it was given when it was set up, among those
marked safe to run unattended; and `confirm` tools stay blocked. **Planned:** a trigger that needs your OK
will ask with a notification you can approve.

## The planned hard gate

The design (decided 2026-12-02) splits the gate in two, because a tap made through accessibility would
otherwise never pass through agentd:

1. **Semantic actions go through agentd.** Tools such as `send_sms`, `call`, payments and deletions run
   through agentd, which acts only after a spoken or nodded confirmation. The language model can't skip it.
2. **Touch actions are checked where they happen.** The tap check above stays in AgentCore, but instead of
   blocking, it routes a risky tap to the confirmation step.
3. **A model may only add caution.** A fast classifier may later judge risk alongside the word list. If either
   says risky, Genie asks; the classifier saying "safe" never skips a confirmation.

**Planned** ways to confirm or cancel: say yes or no, nod or shake your head (front camera), or tap the back of
the phone (motion sensors).

## In the source

| Piece | Where |
| --- | --- |
| Word lists and messages | `Gate.java` |
| Risk text (label plus view id) | `Screen.java` |
| Checks in tools | `PhoneTools.java` (`tap`, `type`) |
| Dry-run rule in the prompt | `AgentLoop.java` (`INSTRUCTIONS`) |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. These repositories aren't public yet.

## Limits and plans

- Keyword matching is heuristic. It can miss a final action with an unusual label, or one in a language the
  list doesn't cover.
- Today nothing final can be completed by the agent at all; you finish those steps yourself.
- The hard gate in agentd and the confirm and cancel inputs are **planned**.

## Related

- [Prompt injection](prompt-injection.md)
- [Tools](../agent/tools.md)
- [Layers](../architecture/layers.md)
