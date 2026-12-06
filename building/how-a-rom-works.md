# How a ROM works

**Summary.** An Android ROM is a set of partition images (boot, system, vendor and others) written onto
named regions of a phone's storage. Building one means turning about a thousand git repositories of source
code into those images. This page explains the machinery: the source tree, the layers, closed vendor
binaries, the build system, the system/vendor split, the boot sequence, SELinux and signing, and where Genie
plugs in.

## How it works

### 1. The big picture

```
 source code                       images                    phone storage
 ┌──────────────────────┐  build   ┌───────────────┐  flash  ┌─────────────┐
 │ AOSP + LineageOS     │ ───────▶ │ boot.img      │ ──────▶ │ boot        │
 │ device tree          │          │ system.img    │         │ system      │
 │ vendor binaries      │          │ vendor.img    │         │ vendor      │
 │ kernel               │          │ vbmeta.img    │         │ vbmeta      │
 │ vendor/genie         │          │ ...           │         │ ...         │
 └──────────────────────┘          └───────────────┘         └─────────────┘
```

### 2. The source tree

There is no single Android repository. The tree is about 1,000 git repositories, each checked out at a path:

| Path | What it is |
| --- | --- |
| `frameworks/base` | The Java framework: activity and package managers, SystemUI |
| `system/core` | `init`, `adbd`, `logd`, core native libraries |
| `build/make`, `build/soong` | The build system |
| `packages/apps/*` | Settings, launcher, dialer and other apps |
| `vendor/lineage` | LineageOS's features and build helpers |
| `device/<oem>/<codename>` | One phone's configuration |
| `kernel/<oem>/<chip>` | The Linux kernel for that chip |
| `vendor/<oem>/<codename>` | Closed-source binaries for that phone |
| `vendor/genie` | Everything Genie adds |

`repo`, a wrapper around git, clones them all from a **manifest**: an XML file listing every project, its
path, its remote and its revision. Pinning a project to a commit makes builds repeatable.

### 3. Layers

```
 Genie (vendor/genie)          the agent, home screen, settings
 LineageOS                     extra features, device support helpers
 AOSP                          the operating system itself
 Device tree, vendor binaries, kernel     this phone's hardware
 Firmware (not built)          bootloaders, modem; stays from the manufacturer
```

The **device tree** glues a phone to the build: which kernel to compile, partition sizes, which binaries to
copy, which settings to override. Key files:

- `BoardConfig.mk`: hardware facts such as CPU architecture, kernel config and partition layout.
- `device.mk`: what goes into the product: packages, copied files, properties, overlays.
- `lineage_<codename>.mk`: the product. It inherits the device, LineageOS's config and AOSP's phone config.
- `proprietary-files.txt` and `extract-files.py`: the list of closed binaries and the tool that extracts them.

Phones that share a chip often share a **common tree** and add only their differences.

### 4. Vendor binaries

Camera stacks, GPU drivers, audio DSP code and modem services ship as compiled libraries and firmware without
source. The device tree lists them, an extraction script copies them from a phone or an official image, and
the build installs them like any other module. They are compiled against a specific Android version's
interfaces, which is the main reason old phones stop being supported: a newer Android changes something a
binary depends on, and nobody can recompile it. Maintainers work around this with shims and patches.

### 5. The build system

```bash
source build/envsetup.sh       # adds lunch, breakfast, m, mm, croot...
breakfast <codename>           # choose a device (and fetch its dependencies)
m bacon                        # build everything and a flashable zip
```

- **Soong** reads `Android.bp` files (modules such as `cc_binary` and `android_app`).
- **Kati** reads the older makefiles, including product configuration.
- Both produce **Ninja** files, an exact list of build steps, and Ninja runs them in parallel, rebuilding only
  what changed. The first build takes hours; a small change takes minutes.

Build variants:

- `user`: production, debugging locked down.
- `userdebug`: like `user`, but `adb root` works. Genie OS development uses this.
- `eng`: everything open, for platform engineers.

Each module lands in a partition: framework and core apps in `system`; ROM additions such as Genie in
`system_ext` or `product`; vendor binaries and hardware services in `vendor`; the kernel and first-stage
ramdisk in `boot`.

### 6. Properties and overlays

- **System properties** are key/value strings readable everywhere (`adb shell getprop`). `ro.*` are fixed
  after boot; `persist.*` survive reboots.
- **Resource overlays (RROs)** replace individual framework config values, such as corner radius or
  brightness curve, without touching framework code.

### 7. Treble: the system/vendor split

Since Android 8, the framework (system side) talks to hardware services (vendor side) through stable,
versioned **HAL** interfaces over **Binder**, Android's IPC. Manifests on each side declare what they provide
and need. As long as the old vendor side still provides interfaces the new framework accepts, a phone can run
a much newer Android than it shipped with.

### 8. Booting

1. **Firmware.** The chip's boot ROM loads the manufacturer's bootloaders, which load `boot.img`. On an
   unlocked phone, verified boot warns but continues.
2. **Kernel.** Loads with its ramdisk and a hardware description (device tree blob), then starts `/init`.
3. **init.** Mounts partitions, loads the SELinux policy, activates APEX modules, then reads every `.rc` file
   and starts services. Genie's agentd starts here.
4. **Zygote and system_server.** Zygote is a pre-loaded Java runtime that every app is forked from. It starts
   `system_server`, which hosts the core services. The boot animation plays meanwhile.
5. **Home.** System UI and the home app start, `BOOT_COMPLETED` is sent, and the boot animation ends. Genie's
   home screen and boot setup run here.

**APEX** modules are signed containers for updatable parts of the OS (the runtime, media codecs, TLS, time
zone data). `apexd` mounts them early in boot; nothing after that point runs until it finishes.

### 9. SELinux

Every process and file carries a label, and the policy lists what each label may do to each other label.
Anything not allowed is denied and logged as `avc: denied`. **Enforcing** blocks denied actions;
**permissive** only logs them, which is useful while writing a policy. Genie's agentd has its own label,
`agentd`.

### 10. Signing

Every APK, APEX and image is signed. Apps signed with the **platform key** can hold signature-level
permissions; this is how Genie's AgentCore gets abilities a store app can't. The default test keys in AOSP are
public, so a release build should be signed with private keys.

### 11. Where Genie plugs in

- LineageOS's `common.mk` inherits `vendor/extra/product.mk` if it exists. Genie's manifest copies its own
  file there, and that file inherits `vendor/genie/genie.mk`. So Genie joins every LineageOS product without
  patching LineageOS.
- `genie.mk` adds AgentCore and agentd, agentd's SELinux policy, the no-navigation-bar property and the boot
  animation.
- Projects are forked only when code must change, and forks stay device-neutral. See
  [building Genie OS](building-genie-os.md).

### 12. Debugging

| Tool | Shows | When |
| --- | --- | --- |
| `adb logcat` | Android logs | Booted far enough for adb |
| `adb shell dmesg` | Kernel log, SELinux denials | Same |
| `/sys/fs/pstore/console-ramoops*` | Kernel log of the previous boot | Bootloops: read from recovery or the next boot |
| Recovery with `adb shell` | A shell when Android won't boot | Inspecting partitions |
| `fastboot getvar all` | Bootloader state | Before flashing |
| `fastboot boot boot.img` | Boots an image once without flashing | Testing kernels |

## In the source

| Piece | Where |
| --- | --- |
| Genie's build hook | `vendor/genie/extra/product.mk`, `vendor/genie/genie.mk` |
| Manifest | `default.xml` and `snippets/` in the manifest repository |

These repositories aren't public yet.

## Limits and plans

This page is an overview. For a specific phone, its device tree and its maintainers' notes are the source of
truth.

## Related

- [Building Genie OS](building-genie-os.md)
- [Porting to a new device](../devices/porting.md)
- [Glossary](../overview/glossary.md)
