# What is Genie OS

**Summary.** Genie OS is an Android distribution where an AI agent is the main way you use the phone. It is
built on LineageOS 24 (Android 17). You give Genie a task, today by holding the power button and speaking,
and it carries the task out across your apps by itself: it reads each app's interface, taps, types and
scrolls, and stops to ask before anything that can't be undone. Genie is part of the operating system, not an
app installed on top of it.

## How it works

Genie OS is LineageOS plus one additive layer, `vendor/genie`, that adds:

- **AgentCore** (`dev.agent.core`): a privileged system app that is the assistant, the home screen, the agent
  loop and the phone tools. See [layers](../architecture/layers.md).
- **agentd**: a native system service that starts with the phone. It is a stub today; it is where
  low-level abilities and the hard confirmation gate will live.
- **Product settings**: no navigation bar, the Genie boot animation, and the build glue that pulls all of this
  into every LineageOS product without patching LineageOS.

A task goes through four stages:

1. **Listen.** Long-press power. Genie chimes, records until you stop talking, and transcribes what you said.
   See [invocation](../agent/invocation.md).
2. **Plan and act.** A language model gets your request and a small set of phone tools. It takes one step,
   gets the new screen back, and decides the next. See [the agent loop](../agent/agent-loop.md).
3. **Read the screen.** Genie reads the app's own interface from Android's accessibility layer as a short
   numbered list, not from screenshots. See [reading the screen](../agent/reading-the-screen.md).
4. **Stay safe.** Screen text is treated as data, never as instructions, and final actions (send, pay, book,
   delete, post) are stopped before they happen. See [safety](../safety/).

### Design principles

- **The agent is the interface.** The home screen has no app grid, only Genie's orb. There is no navigation
  bar; the agent goes back and home with its own tools.
- **Skip the UI when possible.** A direct shortcut (an intent, a deep link, a system API) beats operating an
  app's screens. Driving the UI is the fallback.
- **No per-app scripts.** Genie reads whatever is on screen and decides each step. Nothing is hardcoded for a
  specific app, so app updates don't break it.
- **Additive first.** Genie lives in its own layer and forks a LineageOS or AOSP project only when code must
  change, so it can follow LineageOS updates.

### What Genie OS is not

- Not an app from a store. It needs the system-level access only an OS image can give.
- Not a voice assistant that only answers questions. It operates the phone.
- Not tied to voice. Voice is today's way in; gestures and other inputs are planned.

## In the source

| Piece | Where |
| --- | --- |
| Genie's layer | `vendor/genie` (repository `android_vendor_genie`) |
| Product config | `vendor/genie/genie.mk` |
| The app | `vendor/genie/AgentCore/` |
| The native service | `vendor/genie/agentd/` |

These repositories aren't public yet.

## Limits and plans

Working today:

- Long-press power, listening, transcription, and the multi-step agent loop operating real apps.
- Screen reading through accessibility, and the phone tools listed in [tools](../agent/tools.md).
- A dry-run safety gate: final actions are blocked and Genie describes what it would do.

**Planned:**

- A hard confirmation gate in agentd, with confirm or cancel by voice, a nod, or a tap on the back of the phone.
- Spoken replies (text to speech).
- A curiosity loop: Genie notices what it doesn't know about how you live, asks at a good moment and remembers
  the answer, stored on the phone.
- Replies to messages for people you choose.
- Answering phone calls.

## Related

- [Glossary](glossary.md)
- [Layers](../architecture/layers.md)
