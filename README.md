# Ryan Musante · Systems Engineering

<link rel="stylesheet" href="assets/css/just-the-docs-light.css" media="print">
<link rel="stylesheet" href="data:text/css;charset=utf-8,{{ site.project_css | url_encode | replace: '+', '%20' }}">

**Version 1.7.2** · [Changelog](CHANGELOG.md) · [Website](https://ryanmusante.github.io/)

<a id="systems-field-notes"></a>These 24 projects cover CachyOS on the Beelink GTR9 Pro, home networking, peripherals, games, book printing, and comics. Use the task table to choose a tool or browse the catalog by subject.

<nav aria-label="Project index sections" markdown="1">

- [Start here](#start-here)
- [Workstation](#cachyos-on-the-gtr9-pro)
- [Builds and references](#builds-and-reference-guides)
- [Network](#network)
- [Input and audio](#input-and-audio)
- [Games and devices](#games-and-other-devices)
- [Reading and collecting](#reading-and-collecting)
- [Conventions](#engineering-conventions)

</nav>

## Start here

| Goal | Where to start |
| :--- | :--- |
| Apply the workstation profile | Review the [installer requirements](https://github.com/ryanmusante/ry-install#requirements) and apply the profile. After a successful run, reboot and run the [verifier][ry-verify]. |
| Install CachyOS with the profile | Build the [installation media][cachyos-gtr9-iso] on a verified GTR9 Pro. The target needs internet access. |
| Investigate a workstation problem | Use the [dashboard][ry-dashboard] for live readings or the [log report][gtr9-postboot-log-analysis] to diagnose a boot. |
| Identify a firmware setting | Match the board revision and BIOS identifier to the [UEFI reference][gtr9-pro-bios-reference]. |
| Manage an RT-BE92U network | Run the [router audit][rt-be92u-ssh-audit] or compare [Wi-Fi expansion options][rt-be92u-wifi-expansion-report]. |
| Choose or troubleshoot a keyboard | Compare [hardware][mechanical-keyboards-and-accessories], check [Launcher permissions][keychron-udev], or [diagnose unwanted controllers][joystick-ignore-check]. |
| Play on an Apple TV 4K | Stream from a PC with [Steam Link][pc-to-tv-game-streaming-1440p]. For emulation, use the [RetroArch setup guide][retroarch-appletv4k] and [per-core settings][retroarch-configs]. |
| Play a strategy game on CachyOS | Install [Civilization V with Vox Populi][vox-populi-linux-guide] under Proton or build [Zero Hour Reforged][zero-hour-reforged-linux-guide] natively. |
| Identify a comic or hardcover | Check reading paths, editions, and dated prices in the [horror and Rome catalog][reading-collecting-horror-rome-comics]. |
| Print one book or research a campaign edition | Use the [Print Plan & Collector’s Guide][print-plan-and-collectors-guide] for quotes, file preparation, and horror-comic campaign records. |

## CachyOS on the GTR9 Pro

The reference workstation runs CachyOS on an AMD Ryzen AI Max+ 395 with Radeon 8060S graphics. The four tools below cover installation, post-reboot verification, live monitoring, and boot diagnostics.

- **[ry-install]** deploys the workstation profile. Run the fish installer as a normal user with sudo access. It checks for a Ryzen AI Max CPU, upgrades the system, installs and removes packages, writes managed configuration files, updates `fstab` and systemd units, and rebuilds boot files.
- **[ry-verify]** checks the profile after reboot. It regenerates the managed files in memory and compares them with the installed copies. Use `--verify` for the full configuration and runtime report. For the silent probe, run `sudo -v` as your normal user, run the verifier with `--check`, then read `$status` immediately in fish. The probe checks managed files, boot parameters, unit states, and the live firewall input policy. For this probe, `0` means the checked settings matched, `10` means drift, and `3` means no verdict.
- **[ry-dashboard]** displays six terminal panels for CPU, GPU, network, storage, systemd, and thermals. Compare the governor and service state with the profile, or watch temperature and socket power under load. The Bash monitor runs as a normal user and supports optional logging.
- **[GTR9 post-boot log analysis][gtr9-postboot-log-analysis]** builds a PDF from a CachyOS bug report and a `ry-verify.fish --verify` JSONL log. An installer JSONL log is optional. The PDF links findings to log evidence and gives follow-up checks for issues that need action. Use `--json PATH` for a machine-readable summary. The PDF embeds the original, unmasked inputs by default. Use `--no-attach` to omit them and review the report before sharing.

## Builds and reference guides

- The **[CachyOS ISO kit][cachyos-gtr9-iso]** prepares installation media from a verified build host. Run `fish setup.fish --version` in the kit directory to identify the installer and verifier version that checkout expects. Calamares downloads packages for the target, applies the pinned profile, and leaves the installer and verifier on the installed system for maintenance.
- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** catalogs the v2.2 board’s GTRPRPI1001C firmware by menu. Entries identify controls defined in the firmware, including hidden and read-only controls, and give compiled defaults where available. The guide also compares the GTRPR07 firmware image and identifies menus supplied by shared drivers.
- **[CachyOS tuning audit][cachyos-tuning-audit]** orders proposed changes by implementation risk, starting with observation. The brief ranks gaming candidates by their expected effect on frame times and identifies the installer and verifier release it evaluated.
- **[CachyOS KVM configuration][cachyos-kvm-configuration]** includes a [version 7.1.0 guide][kvm-guide-710] for building a guest to review `ry-install` and `ry-verify`. Install the guest and fetch both pinned source revisions while the temporary network adapter is attached. Shut down the guest to remove the adapter, then boot once to verify it is offline. With the guest powered off again, back up its disk, domain XML, and UEFI variables. The recovery drill boots a separately named copy of the guest.
- **[Strix Halo local LLM guide][strix-halo-guide]** preserves the fork’s July 29, 2026 snapshot. It covers Ubuntu 24.04, Ollama, llama.cpp, GPU backends, and published benchmarks on Ryzen AI Max+ 395 systems with Radeon 8060S graphics. Follow the [upstream guide](https://github.com/hogeheer499-commits/strix-halo-guide) for subsequent development.

## Network

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** covers stock Asuswrt. Its 20 graded checks pair commands with pass criteria and fixes. Four additional items record a baseline. Topics include WAN exposure, firmware, DNS over TLS, file-sharing permissions, and USB SSD TRIM.
- **[RT-BE92U Wi-Fi expansion report][rt-be92u-wifi-expansion-report]** compares 20 mesh, router, and access-point options for one network. It explains how Ethernet, coax, or wireless backhaul affects the choice.

## Input and audio

- **[Mechanical keyboard buying guide][mechanical-keyboards-and-accessories]** compares accessories, assembled keyboards, and KBDfans builds for US buyers. The illustrated Mecha 65 field guide covers connection modes, lighting, key testing, and switch inspection.
- **[Keychron and Lemokey Launcher setup script][keychron-udev]** installs a system-wide udev rule that grants the active local seat user access to matching USB HID interfaces and DFU bootloaders. The fish script checks the permissions from that user’s desktop session. Installation requires udev 258 or later. The project documents desktop Chrome, Edge, and Opera.
- **[Proton joystick detection check][joystick-ignore-check]** finds keyboards and mice that Linux exposes as joysticks. The read-only Python tool checks the game’s launch options and Steam Input setting. Use its `--proton-log` mode with a Proton HID trace to see which devices Wine exposed to the game.
- **[Yamaha SR-C20A Bluetooth reconnection][reconnect-soundbar]** uses a fish script and a systemd user service. Pair and trust your soundbar, then set `RECONNECT_SOUNDBAR_MAC` in the service drop-in if its address differs from the supplied one. The service checks for a connection and a configured A2DP playback transport. Use `wpctl status` to locate the Yamaha output, then play a short track to confirm routing. The enabled service runs when the user manager starts. With lingering enabled, this can happen before desktop audio is ready.

## Games and other devices

### RetroArch on Apple TV 4K

The two projects target the third-generation Apple TV 4K on tvOS 27. Both use configuration version 5.8. The setup guide and per-core package have separate edition numbers.

- **[RetroArch setup guide][retroarch-appletv4k]** covers file transfer, systems and BIOS files, controllers, shaders, and recovery. It includes a baseline `retroarch.cfg`. The WebDAV backup procedure copies saves off the Apple TV because tvOS can reclaim local storage.
- **[RetroArch per-core profiles][retroarch-configs]** supply 14 configuration files in seven pairs. Each combines a frontend override (`.cfg`) with a core-options file (`.opt`). Merge desired settings into existing files. The supplied FinalBurn Neo `.opt` contains only comments, so keep any populated copy on the Apple TV. The guide explains how game-specific settings take precedence.

### Steam Link on Apple TV 4K

- **[PC-to-TV game streaming][pc-to-tv-game-streaming-1440p]** walks through a Steam Link trial from a CachyOS PC through an ASUS RT-BE92U to an Apple TV 4K. The trial requests 2560 × 1440 SDR at 60 fps. Record the stream dimensions and client frame rate when the overlay or session log reports them. A field labeled “Capture” describes the host. For a compatible Sony BRAVIA, check the Apple TV’s 4K SDR, 60 Hz HDMI output separately. The guide includes codec comparisons, host diagnostics, and a session worksheet.

### <a id="platform-guides"></a>Civilization V on CachyOS

- **[Vox Populi on CachyOS][vox-populi-linux-guide]** covers Civilization V’s Windows build under Proton, the ten required DLC folders, installer and profile paths, and a save-and-reload test. It also covers add-ons, multiplayer packs, and campaign recovery. The README gives commands for alternate Steam setups and links to the edition comparison.

### Zero Hour Reforged on CachyOS

- **[Native build and play guide][zero-hour-reforged-linux-guide]** covers compiling the engine on x86-64 CachyOS with KDE Plasma and Vulkan, plus game settings, LAN and online play, and profile backups. The game requires licensed data from both *Command & Conquer: Generals* and *Zero Hour*.

### Other devices

- **[Crostini setup for the Lenovo Duet 5][ry-crostini]** provisions a Debian container on the ARM64 Chromebook. The Bash script installs desktop and gaming tools and records checkpoints so an interrupted run can resume.
- **[Kenwood DDX57 firmware guide][kenwood-ddx57-firmware-update-guide]** identifies eligible DDX5707S and DDX57S units by their installed APP and MCU versions. It covers USB preparation on Linux, macOS, and Windows, the update sequence, and the version checks afterward.

## Reading and collecting

- **[Reading & Collecting: Horror and Rome in Comics][reading-collecting-horror-rome-comics]** pairs illustrated reading paths with collector catalogs. Title and creator indexes help locate a work. Edition records distinguish asking prices from completed sales. A printable worksheet helps match a hardcover in hand to a listing.
- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** compares printing services for a single full-color US Letter book. It shows how to request comparable quotes and prepare the interior and cover files. The December 7 edition catalogs 66 horror-comic records, including Kickstarter campaigns and resale listings. It dates the observations and distinguishes asking prices from recorded sales.

## Engineering conventions

- **Match the release to the task.** The installer and verifier release as a pair. At the audited revision, the [ISO setup script][iso-pin-script] required 7.302.0 while the [kit README][iso-pin-readme] named 7.195.0 r1. Match both scripts to the version reported by your checkout. The tuning brief identifies the release it evaluated.
- **Check the effect of a run.** The installer changes system state. The verifier checks it independently and writes a JSONL log. The dashboard observes the running system and offers optional logging. Their READMEs describe privileges, output, and exit behavior.
- **Verify a downloaded PDF.** Guides including the BIOS reference, router audit, Wi-Fi report, and Kenwood guide publish SHA-256 digests. Compare against the digest for the same edition. The post-boot report builder also documents the inputs, filenames, fonts, libraries, and zlib build required to reproduce a report.
- **Check the recovery path.** The Crostini bootstrap resumes from checkpoints. The ISO kit’s `setup.fish --dry-run` previews its build steps. Its `--force` option can delete an existing build tree and bypass the version and host-verification checks.

On December 7, 2026, the account held this index and 24 public projects, including one fork. Check each project for its license and any third-party notices.

[GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [Index license (MIT)](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[iso-pin-readme]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/d969c92ef26207e95721ce72c03443e73ecaca8f/README.md#L9
[iso-pin-script]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/d969c92ef26207e95721ce72c03443e73ecaca8f/setup.fish#L6
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kvm-guide-710]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/eaf53cc92ede39438f04ea939a358f8b7d230842/cachyos-kvm-configuration.md
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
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
