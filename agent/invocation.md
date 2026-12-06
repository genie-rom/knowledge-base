# Invocation

**Summary.** Holding the power button opens Genie's assist screen. Genie plays a short chime, records 16 kHz
mono audio until you stop talking, sends the recording to OpenAI for transcription, and hands the text to the
agent loop. The assist screen then closes, so the agent sees and operates the app underneath. Tapping the orb
on the home screen does the same as holding power.

## How it works

### 1. Opening

Genie holds Android's assistant role and sets long-press power to "assistant" (see
[system services](../architecture/system-services.md)). Long-press power makes the system start
`AssistActivity`, a small panel at the bottom of the screen with a light dim, so the home orb stays visible
above it. Tapping outside the panel, or leaving it, cancels listening.

If no API key is saved, the panel says so and points to Agent settings.

### 2. Listening

The orb switches to its listening state, Genie plays a short acknowledgement tone, and the recorder starts:

| Setting | Value |
| --- | --- |
| Format | 16 kHz, mono, 16-bit PCM, from the voice recognition audio source |
| Chunk size | 100 ms |
| Noise floor | Measured over the first 300 ms; the speech threshold is 2.5 times the floor, at least 400 RMS |
| End of speech | 1 second of quiet after speech has started |
| No speech | Gives up after 5 seconds without speech |
| Hard cap | 15 seconds |

Each chunk's loudness is passed to the home screen, so the orb swells as you speak. The result is packed into
a WAV file in memory. Nothing is written to storage.

### 3. Transcribing

The WAV file is sent to OpenAI's transcription endpoint (`/v1/audio/transcriptions`) with the user's own API
key. The default model is `gpt-transcribe`, changeable in Agent settings. The agent is instructed that the
owner speaks English, Hindi, or a mix of both.

An empty transcript ends the turn with "Didn't catch that".

### 4. Handing off

The transcript goes to `AgentLoop.start()`. If the loop starts, the assist panel closes right away, so the app
the user was in, or the home screen, is on top for the agent to read. Progress is then shown in the status line
at the top of the screen. See [the agent loop](agent-loop.md).

### Testing without a microphone

A debug entry runs a task from typed text, skipping recording and transcription. It is an activity alias
guarded by the `DUMP` permission, which `adb shell` holds and normal apps can't get:

```bash
adb shell am start -n dev.agent.core/.DebugAsk --es text 'Open Settings and tell me the Android version'
```

The same entry can run a single tool with no model involved:

```bash
adb shell am start -n dev.agent.core/.DebugAsk --es tool read_screen --es args '{}'
adb shell am start -n dev.agent.core/.DebugAsk --es tool tap --es args '{"id":7}'
```

Results go to logcat under the tag `AgentCore`.

## In the source

| Piece | Where |
| --- | --- |
| Assist panel and turn | `AssistActivity.java` |
| Recording and end of speech | `Recorder.java` |
| Transcription request | `OpenAi.java` (`transcribe`) |
| Models and key | `AgentConfig.java` |
| Orb states | `AgentState.java`, `GenieOrbView.java` |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. These repositories aren't public yet.

## Limits and plans

- Genie doesn't speak replies yet; results appear as text in the status line. **Planned:** text to speech.
- End of speech is a simple loudness check, so a noisy room can keep the recording going until the cap.
- **Planned:** other ways in besides voice, such as gestures.

## Related

- [The agent loop](agent-loop.md)
- [Privacy and data flow](../privacy/data-flow.md)
