# Porting to a new device

**Summary.** Genie's own layer has nothing device-specific, so porting Genie OS to a phone mostly means
getting LineageOS 24 (Android 17) to build and boot on it. If the phone has a working LineageOS 24 device
tree, Genie joins the build automatically. If not, you need Android 17 device sources from somewhere else,
such as another LineageOS-based ROM, plus any fixes an older kernel or older vendor binaries need.

## How it works

### What you need

- **The phone,** with an unlockable bootloader, to build for and test every release on.
- **Device sources for Android 17:** the device tree (and common tree, if the phone shares a chip family), a
  kernel, and the vendor binaries. LineageOS's own trees are best; another LineageOS-based ROM's Android 17
  trees also work.
- **Time** to keep builds current as Genie OS and LineageOS move forward.

### Steps

1. **Check LineageOS first.** If LineageOS 24 supports the phone, its trees come in through the normal
   manifest and `breakfast <codename>` fetches them. Skip to step 4.
2. **Write a device snippet.** Add `snippets/genie-<codename>.xml` to the manifest with the device tree,
   common tree, kernel and vendor repositories, each pinned to an exact commit so builds are repeatable.
3. **Get the vendor binaries.** If no repository hosts them for Android 17, extract them from an official
   image of the ROM the device sources come from, using that tree's own `extract-files.py`, and check them
   against the hashes in its `proprietary-files.txt`.
4. **Build.** `breakfast <codename>` and `m bacon`. See [building Genie OS](../building/building-genie-os.md).
5. **Flash** through the LineageOS Recovery built with the ROM. Switching from another ROM usually needs
   Format data.
6. **Check Genie** with the list below.

### Checklist after the first boot

- [ ] The phone boots to Genie's home screen (the orb), with no navigation bar.
- [ ] The setup wizard shows Genie's API key page.
- [ ] After setup, long-press power opens Genie and the chime plays.
- [ ] The orb reacts to your voice while listening, and transcription returns your words.
- [ ] `adb shell am start -n dev.agent.core/.DebugAsk --es text 'Open Settings and tell me the Android version'`
      finishes with a correct answer.
- [ ] `--es tool read_screen --es args '{}'` on the debug entry logs a numbered screen under tag `AgentCore`.
- [ ] A tap on a Send button through the debug tool entry shows a card asking first, and No
      returns `DECLINED`.
- [ ] `adb shell dmesg | grep agentd` or logcat shows agentd started.

### Common problems on older phones

- **Kernel features.** Android 17 expects features older kernels lack. A missing feature can stop boot very
  early, for example during cgroup setup or APEX activation, before adb is available. Read the previous boot's
  kernel log from `/sys/fs/pstore/` to see where it stopped.
- **Vendor binaries.** A binary built for an older Android may need a shim or a patched library to link.
- **Bootloops on the logo.** Try the device sources' own official build first. If that boots and yours
  doesn't, the difference is on the system side, not firmware.

### Rules for device fixes

- A fix that changes a LineageOS or AOSP project goes in a fork with a `genie-24.0` branch and small commits
  prefixed `genie:`, and is listed with the reason it couldn't be additive.
- **Forks stay device-neutral.** A device-specific fix goes in the shared manifest only if it is harmless on
  every other device. Otherwise it belongs in the device's own snippet or trees.

### Example: the first device

The first phone to run Genie OS is no longer supported by LineageOS, whose trees for it stop at older Android
versions. Another LineageOS-based ROM maintains it on Android 17, so Genie uses that ROM's device sources
pinned to exact commits, vendor binaries extracted from its official image, and one `system/core` fork that
lets Android 17 boot on the phone's older kernel.

## In the source

| Piece | Where |
| --- | --- |
| Device snippets | `snippets/` in the manifest repository |
| Forks and why | the "Forked projects" table in Genie's design document |

These repositories aren't public yet.

## Limits and plans

- Genie OS supports one phone today, plus the emulator. Supported devices are listed on
  [genieos.si/devices](https://genieos.si/devices/).
- Want to maintain a device? See [genieos.si/devices](https://genieos.si/devices/) to get in touch.

## Related

- [Building Genie OS](../building/building-genie-os.md)
- [How a ROM works](../building/how-a-rom-works.md)
- [Contributing](../contributing.md)
