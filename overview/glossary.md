# Glossary

**Summary.** Terms used across the Genie OS knowledge base, in alphabetical order. Android and ROM-building
terms are covered in more depth in [how a ROM works](../building/how-a-rom-works.md).

| Term | Meaning |
| --- | --- |
| Accessibility service | An Android service that can read every app's interface and act on it. Genie's eyes and hands. See [reading the screen](../agent/reading-the-screen.md). |
| Accessibility tree | The tree of interface elements (`AccessibilityNodeInfo`) an app exposes: text, buttons, fields, with their roles and states. |
| AgentCore | Genie's system app, package `dev.agent.core`. The assistant, home screen, agent loop and phone tools. |
| agentd | Genie's native system service, started by `init` at boot. A stub today; planned home of more low-level abilities. |
| Agent loop | The cycle of model call, tool call and new screen that carries out a task. See [the agent loop](../agent/agent-loop.md). |
| AgentState | The agent's current phase (idle, listening, thinking, working, done, error), which drives the orb on the home screen. |
| AOSP | The Android Open Source Project, Google's public Android source. |
| Assistant role | The Android role that decides which app opens on the assist gesture. Genie holds it, so long-press power opens Genie. |
| Confirmation gate | The check that asks you before a final action (send, pay, book, delete, post) and does it only if you say yes. See [confirmation gate](../safety/confirmation-gate.md). |
| Curiosity loop | **Planned.** Genie notices what it doesn't know about how you live, asks at a good moment and remembers the answer. |
| DebugAsk | A debug entry point that runs a task from typed text over adb, skipping the microphone. Guarded by the `DUMP` permission. |
| Dry-run | How the gate worked at first: final actions were always blocked, and Genie described what it would have done. It now asks. |
| Element id | The number in front of each element in a screen snapshot, for example `[7]`. Tools refer to elements by this id. |
| Final action | An action that can't be undone or that affects other people: sending, paying, booking, deleting, posting, calling. |
| LineageOS | The open-source Android distribution Genie OS is built on. |
| Orb | The animated shape on Genie's home screen. It reflects what the agent is doing. |
| Privileged system app | An app installed in a system partition and signed with the platform key, so it can hold permissions normal apps can't. |
| Prompt injection | Text in an app, message or web page that tries to give the agent instructions. See [prompt injection](../safety/prompt-injection.md). |
| Responses API | The OpenAI API Genie's agent loop calls for each step. |
| Screen snapshot | One reading of the frontmost app's interface, rendered as a numbered list. Built by `Screen.java`. |
| Primitive | A small piece of code tools are built from, such as `screen`, `intent` or `triggers`. See [tools](../agent/tools.md). |
| Tool | A function the model can call, such as `tap` or `set_alarm`: an entry in `tools.json` naming a primitive. See [tools](../agent/tools.md). |
| `tools.json` | The file in AgentCore that lists every tool as data. |
| Trigger | Something Genie does later or when something comes in: an event (a time, a notification from one app, a call) and a task it runs unattended with a few tools. See [triggers](../agent/triggers.md). |
| Tier 1, 2, 3 | Ways to act, cheapest first: 1 skips the UI (intents, deep links, APIs), 2 uses the accessibility tree, 3 uses vision. Tier 3 is **planned**. |
| `vendor/genie` | The folder in the source tree that holds everything Genie adds to LineageOS. |

## Related

- [What is Genie OS](what-is-genie-os.md)
- [How a ROM works](../building/how-a-rom-works.md)
