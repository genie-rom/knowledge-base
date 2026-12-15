# Privacy and data flow

**Summary.** Genie sends data to one place: OpenAI's API, called directly from the phone with the user's own
API key. Two kinds of request leave the phone: your voice recording, for transcription, and the agent loop's
steps, which carry your request and text snapshots of the screens Genie works on. There is no Genie server in
between. The key is entered on the phone and stored only in AgentCore's private storage.

## How it works

### What leaves the phone

| When | What is sent | Where |
| --- | --- | --- |
| After you speak | The recording, as a WAV file | `api.openai.com/v1/audio/transcriptions` |
| Each agent step | System prompt, your request, the conversation so far (tool calls, results, encrypted reasoning), and text snapshots of the screens Genie acted on | `api.openai.com/v1/responses` |
| A [trigger](../agent/triggers.md) fires | The trigger's task and the event that matched it: the notification's app, title and text (one-time codes hidden), or the caller's name and number, or the time | `api.openai.com/v1/responses` |
| "Test key" in settings | Only the model names, to check they exist | `api.openai.com/v1/models/...` |

Notes:

- **Screens are sent as text, not images.** A snapshot is the numbered list described in
  [reading the screen](../agent/reading-the-screen.md). It includes whatever text is visible in the app
  Genie is operating, which can include other people's messages.
- **Only recent screens are sent in full.** The last two tool results keep their full screen; older ones are
  cut to a one-line summary.
- **Password fields are never read.** They appear as `(password field)`.
- **No conversation storage requested.** Every model call sets `store: false`. OpenAI's own API data policies
  still apply to what is sent.
- **Triggers send only what matched.** Events are matched on the phone first. A notification or call that
  matches no trigger is never sent.
- **Direct connection.** Requests go over HTTPS straight to `api.openai.com`. There is no Genie server,
  analytics or telemetry.

### What stays on the phone

- **The API key.** Typed or scanned in Agent settings or the setup wizard and saved in AgentCore's private
  app storage. It is never built into the image, and AgentCore opts out of Android backups. Settings show only
  a hint such as `sk-…abcd`.
- **Audio.** Recorded into memory, sent for transcription, and not written to storage.
- **Triggers.** What each trigger waits for, its task and tools, and a week of its firings, in AgentCore's
  private storage (`triggers.db`).
- **Logs.** AgentCore writes the task text, the transcript and a one-line summary of each step to the system
  log (`logcat`, tag `AgentCore`) for debugging. The system log stays on the device.

### Where a task's data goes, step by step

```
you speak ──▶ WAV in memory ──▶ OpenAI transcription ──▶ text
                                                          │
                     ┌────────────────────────────────────┘
                     ▼
     request + screen text ──▶ OpenAI Responses ──▶ next tool call
                     ▲                                    │
                     └──────── new screen text ◀──────────┘
```

## In the source

| Piece | Where |
| --- | --- |
| All network requests | `OpenAi.java` |
| Key storage and hint | `AgentConfig.java` |
| Key entry | `SettingsActivity.java`, `GenieSetupActivity.java`, `QrScanActivity.java` |
| Screen trimming | `AgentLoop.java` (`trimOldScreens`) |
| No backups | `vendor/genie/AgentCore/AndroidManifest.xml` (`allowBackup="false"`) |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. These repositories aren't public yet.

## Limits and plans

- Today all reasoning and transcription happen in the cloud.
- **Planned:** the curiosity loop's memory (people, places and facts Genie learns about you) stored on the
  phone in an encrypted database, with a small on-device model doing the nightly extraction so other people's
  messages stay off the cloud.
- **Planned:** a fast classifier for the gate and for routing. It would be another provider, so screen text
  would also go there; this page will be updated if that ships.

## Related

- [Invocation](../agent/invocation.md)
- [The agent loop](../agent/agent-loop.md)
- [Prompt injection](../safety/prompt-injection.md)
