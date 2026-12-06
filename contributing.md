# Contributing

**Summary.** You can contribute to Genie OS by fixing or extending these docs, suggesting ideas, or
maintaining a device. The docs take issues and pull requests here. Genie's code repositories aren't public
yet; for ideas and devices, get in touch through the website.

## How it works

### These docs

- Open an **issue** for anything wrong, unclear or missing.
- Open a **pull request** for fixes. Follow the page shape in the [README](README.md): a summary, how it
  works, where it is in the source, limits and plans.
- Describe what the code does today. Label anything not built yet as **Planned**.
- Write plainly: short sentences, no hype.
- Never include secrets, keys, server names or personal data.

### Ideas and devices

- **A new idea**, such as Genie-to-Genie communication or a new tool: see
  [genieos.si/#contribute](https://genieos.si/#contribute).
- **A new device** you want to maintain: see [genieos.si/devices](https://genieos.si/devices/) and
  [porting to a new device](devices/porting.md).

### Code conventions

For when the code repositories open:

1. **Additive first.** Put changes in `vendor/genie` (packages, overlays, properties) when possible. Fork a
   LineageOS or AOSP project only when code must change.
2. **Every fork** gets a `genie-24.0` branch, small commits, an entry in the manifest's `snippets/genie.xml`,
   and a line saying why it couldn't be additive.
3. **Forks stay device-neutral.** A device-specific fix goes in the shared manifest only if it is harmless on
   every other device.
4. **No secrets in the tree.** The OpenAI key is entered on the phone and never built in.
5. **Agent safety stays.** Screen and notification text is data, never instructions. Final actions go through
   the confirmation gate. See [prompt injection](safety/prompt-injection.md) and
   [confirmation gate](safety/confirmation-gate.md).
6. **Commit messages start with the area,** for example `AgentCore: ...` or `genie.mk: ...`. In forks, start
   with `genie:`.

## Related

- [README](README.md)
- [Porting to a new device](devices/porting.md)
- [Building Genie OS](building/building-genie-os.md)
