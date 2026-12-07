# Ryan Musante · Systems Engineering

**Version 1.6.0** · [Changelog](CHANGELOG.md) · [Published index](https://ryanmusante.github.io/) · [GitHub profile](https://github.com/ryanmusante)

<a id="systems-field-notes"></a>The reference workstation is a Beelink GTR9 Pro with an AMD Ryzen AI Max+ 395 and Radeon 8060S graphics, running CachyOS. Four projects cover its working life, from installing a profile to diagnosing a boot. The rest of the collection includes firmware references, network and peripheral tools, Linux game guides, and illustrated buying and collecting guides.

This index covers the 23 public projects listed alongside it on December 6, 2026. [Browse the current repository list](https://github.com/ryanmusante?tab=repositories).

[Start here](#start-here) · [CachyOS on the GTR9 Pro](#cachyos-on-the-gtr9-pro) · [Builds and reference guides](#builds-and-reference-guides) · [Network](#network) · [Input and audio](#input-and-audio) · [Games and other devices](#games-and-other-devices) · [Reading and collecting](#reading-and-collecting) · [Engineering conventions](#engineering-conventions)

## Start here

| Goal | Where to start |
| --- | --- |
| Apply the GTR9 Pro profile to an installed system | Read the [installer requirements](https://github.com/ryanmusante/ry-install#requirements), apply the profile, and check the installer’s verdict. After a successful run, reboot and run the [verifier][ry-verify]. |
| Apply the profile during a fresh CachyOS installation | Build the [installation media][cachyos-gtr9-iso] on a GTR9 Pro that passes verification at the kit’s pinned release. The target needs internet access during installation. |
| Investigate a workstation problem | Use the [dashboard][ry-dashboard] for current readings or the [log report][gtr9-postboot-log-analysis] for evidence from a boot. |
| Look up a GTR9 Pro firmware setting | Check the board revision first. The [UEFI catalog][gtr9-pro-bios-reference] covers v2.2. |
| Manage an ASUS RT-BE92U network | Use the [SSH audit][rt-be92u-ssh-audit] for the router or the [Wi-Fi expansion report][rt-be92u-wifi-expansion-report] to plan coverage. |
| Choose or configure a keyboard | Start with the [buying and Mecha 65 guide][mechanical-keyboards-and-accessories], [Keychron Launcher access][keychron-udev], or the [Proton input check][joystick-ignore-check]. |
| Play on an Apple TV 4K | Open the [Steam Link guide][pc-to-tv-game-streaming-1440p] to stream from a PC. For local emulation, start with the [RetroArch setup][retroarch-appletv4k] and add [per-core settings][retroarch-configs] as needed. |
| Play a PC strategy game on CachyOS | Use the [Vox Populi guide][vox-populi-linux-guide] for Civilization V under Proton or the [Zero Hour Reforged guide][zero-hour-reforged-linux-guide] for a native build. |
| Choose a comic or identify a hardcover | Use the [horror and Rome catalog][reading-collecting-horror-rome-comics] for reading paths, edition details, and dated prices. |

## CachyOS on the GTR9 Pro

- [ry-install] — **Deploy the workstation profile.** The fish installer upgrades the system, installs and removes packages, writes managed configuration files and `fstab`, changes systemd units, and rebuilds boot files. Start it as the normal user. Its hardware check expects a Ryzen AI Max CPU.
- [ry-verify] — **Verify after a reboot.** The fish verifier independently regenerates the expected files in memory and compares their bytes with the installed copies. It also checks the running kernel, hardware, services, mounts, swap, and session. Use `--verify` for the full report. The silent `--check` probes a subset, including managed files, boot parameters, and service states. In fish, read `$status` immediately afterward. For a valid probe, `0` means the checked settings matched, `10` means drift, and `3` means the verifier could not establish a result.
- [ry-dashboard] — **Observe the running host.** Six terminal panels cover CPU, GPU, network, storage, systemd, and thermals. Compare the governor and service state with profile expectations, or watch temperature and socket power under load. The Bash monitor runs as a normal user and supports logging.
- [gtr9-postboot-log-analysis] — **Diagnose a boot.** The Python report builder reads a CachyOS bug report and the JSONL log from `ry-verify.fish --verify`. It can also read an installer JSONL log. The PDF ties findings to log evidence and commands. Use `--json PATH` for a machine-readable summary. The PDF embeds the original, unmasked inputs by default. Use `--no-attach` to omit them and review the report before sharing.

## Builds and reference guides

- [cachyos-gtr9-iso] — **Build workstation installation media.** The kit stages the profile from a verified build host. Calamares downloads packages for the target, applies the pinned profile, and leaves the installer and verifier on the installed system for maintenance.
- [gtr9-pro-bios-reference] — **Find a UEFI setting.** The PDF organizes the GTR9 Pro v2.2 settings by firmware menu. It gives each setting’s type, summarizes its available values, and records a compiled default where one exists. The coverage notes identify menus supplied by shared drivers.
- [cachyos-tuning-audit] — **Evaluate a tuning change.** A research brief orders changes by implementation risk, starting with observation. It ranks gaming candidates by expected frametime effect and identifies the installer and verifier release it evaluated.
- [cachyos-kvm-configuration] — **Build and recover a KVM guest.** The procedure covers host prerequisites, the VM definition, virtio devices, network containment, snapshots, and recovery. It provisions the guest workspace before applying network restrictions and gives rollback steps for changes.
- [strix-halo-guide] — **Run local language models.** The fork preserves a July 29, 2026 source snapshot covering Ubuntu 24.04, Ollama, llama.cpp, GPU backends, and published benchmarks on Ryzen AI Max+ 395 systems with Radeon 8060S graphics. Follow the [upstream guide](https://github.com/hogeheer499-commits/strix-halo-guide) for subsequent development.

## Network

- [rt-be92u-ssh-audit] — **Audit a router over SSH.** The runbook covers stock Asuswrt on the ASUS RT-BE92U. Its 20 graded checks pair commands with pass criteria and fixes. Four additional items record a baseline. Topics include WAN exposure, firmware, DNS over TLS, file-sharing permissions, and USB SSD TRIM.
- [rt-be92u-wifi-expansion-report] — **Extend coverage.** A decision report compares 20 mesh, router, and access-point options against the requirements of one RT-BE92U network. It explains how Ethernet, coax, or wireless backhaul affects the deployment choice.

## Input and audio

- [mechanical-keyboards-and-accessories] — **Choose a keyboard or service a Mecha 65.** An illustrated US buying guide compares accessories, assembled keyboards, and KBDfans builds. The Dry Studio Mecha 65 field guide covers connection modes, lighting, key testing, and switch inspection.
- [keychron-udev] — **Use Keychron Launcher on Linux.** A fish script grants the active local user access to supported Keychron and Lemokey USB devices and supported DFU bootloaders through a udev rule. Installation requires udev 258 or later. The project documents verification and native Chrome, Chromium, and Edge support.
- [joystick-ignore-check] — **Keep a keyboard or mouse out of a Proton game’s controller list.** A read-only Python tool identifies devices Linux exposes as joysticks, checks the game’s launch options and Steam Input setting, and uses Proton’s log to verify the result.
- [reconnect-soundbar] — **Reconnect a Yamaha SR-C20A.** A fish script and systemd user unit reconnect one paired, bonded, and trusted Bluetooth device at its configured address. The script reports success when BlueZ shows the device connected. Check for the soundbar’s output in `pw-cli ls Node` to verify A2DP audio. The unit runs when the user manager starts, usually at login. With lingering enabled, it can run before the user’s audio services are ready.

## Games and other devices

### RetroArch on Apple TV 4K

The two projects share a v5.8 configuration for the third-generation Apple TV 4K on tvOS 27. The setup guide has its own documentation edition, and the per-core package has its own revision.

- [retroarch-appletv4k] — **Set up RetroArch.** The guide and baseline `retroarch.cfg` cover file transfer, systems and BIOS files, controllers, shaders, and recovery. The backup procedure uses WebDAV to copy saves off the Apple TV because tvOS can purge local storage.
- [retroarch-configs] — **Tune an emulator core.** Seven profiles supply 14 configuration files. Each pair combines a RetroArch frontend override (`.cfg`) with the emulator core’s options (`.opt`). The guide shows where each file belongs on the device and how game-specific settings take precedence.

### Steam Link on Apple TV 4K

- [pc-to-tv-game-streaming-1440p] — **Stream a PC game to the TV.** The baseline sends a 2560 × 1440 SDR stream at 60 fps from a CachyOS PC through an ASUS RT-BE92U to Steam Link on Apple TV 4K. For a compatible Sony BRAVIA, the guide sets the Apple TV’s HDMI output to 4K SDR at 60 Hz. The guide uses the Steam Link overlay to check the stream and includes codec choices, host diagnostics, and a test sheet.

### Civilization V on CachyOS

<a id="platform-guides"></a>

- [vox-populi-linux-guide] — **Install Vox Populi under Proton.** The illustrated guide covers Civilization V’s Windows build on Linux, the ten required DLC folders, installer and profile paths, and a save-and-reload test. It also covers add-ons, multiplayer packs, and campaign recovery. The README includes commands for alternate Steam setups and links to the edition comparison.

### Zero Hour Reforged on CachyOS

- [zero-hour-reforged-linux-guide] — **Build and play Zero Hour Reforged.** The guide covers a native source build on x86-64 CachyOS with KDE Plasma and Vulkan, game settings, LAN and online play, and profile backups. It requires licensed data from both Command & Conquer: Generals and Zero Hour.

### Other devices

- [ry-crostini] — **Set up a Chromebook.** The Bash bootstrap provisions a Debian Crostini container on the ARM64 Lenovo IdeaPad Duet 5. It installs desktop and gaming tools and records checkpoints so an interrupted run can resume.
- [kenwood-ddx57-firmware-update-guide] — **Check a head unit before updating.** The PDF identifies eligible DDX5707S and DDX57S units by their installed APP and MCU versions. It covers USB preparation on Linux, macOS, and Windows, the update sequence for the eligible unit, and the version checks afterward.

## Reading and collecting

- [reading-collecting-horror-rome-comics] — **Find a comic or identify an edition.** One illustrated PDF pairs horror and Roman-history reading paths with collector catalogs. Title and creator indexes help locate a work. Edition records distinguish asking prices from completed sales, and a printable worksheet helps match a hardcover in hand to a listing.

## Engineering conventions

- **Match the release to the task.** The workstation installer and verifier release as a pair. The ISO kit and tuning brief each identify the pair they target. Check those pins before using a newer installer with an older guide.
- **Check the effect of a run.** The installer changes system state. The verifier checks it independently, and the dashboard observes it between checks. The verifier and dashboard can write logs. Their READMEs describe privileges, output, and exit behavior.
- **Verify the document you downloaded.** The BIOS catalog, router audit, Wi-Fi report, and Kenwood guide publish SHA-256 digests for their PDFs. Use the digest for the same edition. The post-boot report builder also documents the inputs, filenames, fonts, libraries, and zlib build required to reproduce its output.
- **Check the recovery path.** The Crostini bootstrap resumes from checkpoints. In the ISO kit, `setup.fish --force` permits replacing an existing build tree and bypasses the version and host-verification checks.

[Source for this index](https://github.com/ryanmusante/ryanmusante.github.io) · [MIT license for this index](LICENSE). Check each linked repository for its license and any third-party notices.

[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reconnect-soundbar]: https://github.com/ryanmusante/reconnect-soundbar
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[strix-halo-guide]: https://github.com/ryanmusante/strix-halo-guide
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
