# Layers

**Summary.** Genie OS has four layers: your apps on top, Genie in the middle, a native service underneath,
and LineageOS (Android 17) at the base. Genie reads and operates your apps through Android's accessibility
layer, and is built into the system image as a privileged system app. A native service, agentd, starts with
the phone and is where low-level abilities and the hard confirmation gate are planned to live.

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│ Your apps                    anything with a screen          │
└──────────────────────────────▲───────────────────────────────┘
                               │ reads and operates them through accessibility
┌──────────────────────────────┴───────────────────────────────┐
│ Genie (AgentCore)            the phone's assistant           │
│   home screen · listening · agent loop · phone tools · gate  │
└──────────────────────────────▲───────────────────────────────┘
                               │ risky actions will route through here (planned)
┌──────────────────────────────┴───────────────────────────────┐
│ agentd                       native system service           │
└──────────────────────────────▲───────────────────────────────┘
┌──────────────────────────────┴───────────────────────────────┐
│ LineageOS 24                 Android 17                      │
└──────────────────────────────────────────────────────────────┘
```

### Your apps

Genie doesn't need apps to integrate with it. Any app that shows an interface can be read and operated,
because Android exposes every app's interface to accessibility services. Apps that draw their own pixels
without accessibility information (some games, maps, canvases) can't be read yet.

### Genie (AgentCore)

AgentCore, package `dev.agent.core`, is one app with several jobs:

- **Assistant.** It holds Android's assistant role, so long-press power opens it.
- **Home screen.** It is the default home app: no app grid and no icons, only an animated orb that shows
  what the agent is doing. Tap the orb to summon Genie; long-press it for Agent settings.
- **Agent loop.** It calls the language model, runs the tools the model asks for, and feeds back the new
  screen. See [the agent loop](../agent/agent-loop.md).
- **Phone tools.** Its accessibility service reads the screen and performs taps, typing and scrolling. See
  [tools](../agent/tools.md).
- **Gate.** It checks every tap and every Enter press for final actions. See
  [confirmation gate](../safety/confirmation-gate.md).
- **Settings and setup.** It stores the user's OpenAI API key and model choices, and adds a page to the setup
  wizard to enter or scan the key.

AgentCore is a **privileged system app**: installed in `/system_ext/priv-app`, signed with the platform key
and running as the system user (`android.uid.system`). That lets it do things a store app can't:

- turn on its own accessibility service, with no user toggle;
- take the assistant and home roles;
- set long-press power to open the assistant;
- write secure system settings.

### agentd

agentd is a native daemon in `/system/bin`, started by `init` at boot in its own SELinux domain. Today it
starts, logs who and where it is, and idles. **Planned** responsibilities:

- the hard confirmation gate, so that final actions need your confirmation at a level the language model
  can't reach;
- input injection and screen capture for apps the accessibility layer can't handle;
- call audio, so Genie can answer phone calls.

### LineageOS 24

Genie OS follows LineageOS 24 (Android 17). Genie's code lives in its own folder, `vendor/genie`, and hooks
into the build through a file LineageOS already looks for, so LineageOS itself isn't patched. See
[system services](system-services.md) and [building Genie OS](../building/building-genie-os.md).

### No navigation bar

There are no back, home or recents buttons and no navigation gestures. Leaving an app goes through the
agent's `back` and `home` tools; the power button is the only system control. The build sets
`qemu.hw.mainkeys=1`, which Android's window manager reads on every device to decide there is no navigation
bar.

## In the source

| Piece | Where |
| --- | --- |
| AgentCore manifest (roles, services, activities) | `vendor/genie/AgentCore/AndroidManifest.xml` |
| AgentCore build rule (platform key, privileged) | `vendor/genie/AgentCore/Android.bp` |
| Home screen and orb | `HomeActivity.java`, `GenieOrbView.java`, `AgentState.java` |
| Roles and settings at boot | `AgentSetup.java`, `BootReceiver.java` |
| agentd | `vendor/genie/agentd/` |
| Product settings | `vendor/genie/genie.mk` |

Java files are in `vendor/genie/AgentCore/src/dev/agent/core/`. These repositories aren't public yet.

## Limits and plans

- agentd is a stub. Its SELinux policy is still being written; a strict policy will come before it does real
  work.
- The gate lives in AgentCore today. Moving the hard gate into agentd is **planned**.
- **Planned:** a framework service inside `system_server` (AgentManagerService) for power-key handling,
  notifications and call control, replacing today's use of the stock assistant hook. It is also where every Android manager hooks into Genie;
  see [manager hooks](manager-hooks.md).
- During boot, the launcher can briefly draw a navigation bar before the system tells it there is none.

## Related

- [System services](system-services.md)
- [Manager hooks](manager-hooks.md)
- [The agent loop](../agent/agent-loop.md)
- [Confirmation gate](../safety/confirmation-gate.md)
