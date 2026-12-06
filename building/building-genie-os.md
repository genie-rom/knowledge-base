# Building Genie OS

**Summary.** Genie OS builds like LineageOS 24: sync the source with `repo` from Genie's manifest, pick a
target, and run the build. Genie's manifest is LineageOS's manifest plus one include file that adds Genie's own
repositories. Full images build on a Linux machine; the Genie app can be rebuilt and installed on its own
without a full image.

## How it works

### Requirements

- A 64-bit Linux machine with several hundred GB of free disk space and plenty of RAM. LineageOS's build
  guides list current numbers.
- The usual Android build packages, `repo` and git.
- Access to Genie's repositories. They aren't public yet.

### Branches and repositories

- Genie's branches follow LineageOS's: `genie-24.0` tracks `lineage-24.0`.
- The manifest repository is a fork of LineageOS's manifest. `default.xml` is LineageOS's with two small
  changes, one of which includes `snippets/genie.xml`.
- `snippets/genie.xml` adds Genie's remote, Genie's projects, and swaps in Genie's forks where code had to
  change (it removes LineageOS's copy of a project and adds Genie's at the same path).
- Devices that aren't in LineageOS get their own snippet, for example `snippets/genie-<codename>.xml`.

### Sync and build

```bash
repo init -u https://github.com/genie-rom/android -b genie-24.0
repo sync -c -j8
source build/envsetup.sh
```

Emulator (x86_64):

```bash
lunch lineage_sdk_phone_x86_64-cp2a-userdebug
m emu_img_zip
```

A phone:

```bash
breakfast <codename>
m bacon
```

Always build `userdebug`. `m bacon` produces a flashable zip that installs through LineageOS Recovery.

### Rebuilding just the Genie app

AgentCore is signed with the platform key, so a rebuilt APK installs as an update over the system copy:

```bash
m AgentCore
adb install -r out/target/product/<device>/system_ext/priv-app/AgentCore/AgentCore.apk
```

Other modules:

| Component | Build | Apply |
| --- | --- | --- |
| agentd | `m agentd` | push to `/system/bin/agentd`, then `adb shell setprop ctl.restart agentd` |
| SELinux policy | `m selinux_policy` | push the policy and reboot |
| Several modules | `m` | `adb sync system`, then restart or reboot |

### One-time device setup for development

On LineageOS, `adb root` is refused until **Rooted debugging** is on in Settings, System, Developer options,
even on userdebug builds. Then:

```bash
adb root
adb disable-verity
adb reboot
adb root
adb remount
```

### Following LineageOS

1. Merge LineageOS's `lineage-24.0` into the manifest's `genie-24.0` (conflicts are rare, since only two
   lines differ).
2. Rebase each fork's `genie:` commits onto its new upstream.
3. `repo sync` and build.

After a build worth keeping, `repo manifest -r -o releases/<date>.xml` records the exact commit of every
project.

## In the source

| Piece | Where |
| --- | --- |
| Manifest | `default.xml`, `snippets/genie.xml` (repository `android`) |
| Genie's layer | `vendor/genie` (repository `android_vendor_genie`) |
| Build hook | `vendor/genie/extra/product.mk` |
| Product config | `vendor/genie/genie.mk` |

These repositories aren't public yet.

## Limits and plans

- Builds aren't public yet. When they are, they will be listed on [genieos.si/devices](https://genieos.si/devices/).
- Release builds should be signed with private keys rather than the public AOSP test keys.

## Related

- [How a ROM works](how-a-rom-works.md)
- [Porting to a new device](../devices/porting.md)
- [Contributing](../contributing.md)
