# Ryan Musante · Systems Engineering

<link rel="stylesheet" href="assets/css/just-the-docs-light.css" media="print">
<link rel="stylesheet" href="data:text/css;charset=utf-8,{{ site.project_css | url_encode | replace: '+', '%20' }}">

**Version 1.8.1** · [Changelog](CHANGELOG.md) · [Website](https://ryanmusante.github.io/)

<a id="systems-field-notes"></a><a id="start-here"></a>Twenty-four projects cover the Beelink GTR9 Pro workstation, home networking, peripherals, games, book printing, and comics.

<nav aria-label="Project index sections" markdown="1">

- [CachyOS workstation](#cachyos-on-the-gtr9-pro)
- [Builds and references](#builds-and-reference-guides)
- [Home networking](#network)
- [Input and audio](#input-and-audio)
- [Games and devices](#games-and-other-devices)
- [Reading and collecting](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

The reference workstation uses an AMD Ryzen AI Max+ 395 with Radeon 8060S graphics.

- **[ry-install]** applies the workstation profile. Review the [installer requirements](https://github.com/ryanmusante/ry-install#requirements) and run the fish script as a normal user with sudo access. It checks for a Ryzen AI Max CPU, upgrades the system, installs and removes packages, updates configuration files, `fstab`, and systemd units, and rebuilds boot files.
- **[ry-verify]** checks the installed files and runtime state after reboot. Use `--verify` for the full report. For a silent check of managed files, boot parameters, unit states, and firewall input policy, run `sudo -v` as your normal user, then run the verifier with `--check`. Read fish’s `$status` immediately. A result of `0` means the tested settings matched, `10` indicates drift, and `3` means the probe reached no verdict.
- **[ry-dashboard]** shows live CPU, GPU, network, storage, systemd, and thermal readings. Use it to watch socket power and temperature under load. The Bash monitor runs as a normal user, supports optional logging, and compares readings against the 7.302.0 profile.
- **[GTR9 post-boot log analysis][gtr9-postboot-log-analysis]** turns a CachyOS bug report and a verifier JSONL log from `--verify` into a PDF with findings and follow-up checks. It can also read an installer log and export findings with `--json PATH`. The PDF embeds the unmasked inputs by default. Use `--no-attach` and review the report before sharing.

## Builds and reference guides

- **[CachyOS ISO kit][cachyos-gtr9-iso]** builds installation media on a verified GTR9 Pro. The target needs internet access for the Calamares package download. Calamares applies the pinned profile and leaves the installer and verifier on the target. Preview the build-tree changes with `fish setup.fish --dry-run`. The `--force` option can delete an existing build tree, allow a version mismatch, and skip the host’s verifier run.
- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** maps the v2.2 board’s GTRPRPI1001C firmware by menu and compares it with GTRPR07. Match the board and firmware identifier before using a compiled default. The catalog identifies hidden and read-only controls and menus from shared drivers.
- **[CachyOS tuning audit][cachyos-tuning-audit]** orders proposed changes to profile 7.302.0 by implementation risk. It ranks 26 gaming candidates by their expected effect on frame times and gives a measurement procedure for testing them.
- **[CachyOS KVM configuration][cachyos-kvm-configuration]** pairs the [7.2.0 PDF][kvm-guide-720] with a [Fish companion][kvm-fish-720] containing 74 numbered steps and the recovery functions. Stage the companion and both pinned 7.309.0 source checkouts in the guest before removing its temporary network adapter. Boot once to verify isolation, then power off and back up the disk, domain XML, and writable UEFI variables. Test the backup by booting a separately named restore.
- **[Strix Halo local LLM guide][strix-halo-guide]** preserves the fork’s July 29, 2026 snapshot covering Ollama, llama.cpp, GPU backends, and benchmarks on Ubuntu 24.04 with Ryzen AI Max+ 395 and Radeon 8060S hardware. Later work appears in the [upstream guide](https://github.com/hogeheer499-commits/strix-halo-guide).

## Network

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** gives commands, pass criteria, and fixes for 20 checks on stock Asuswrt, plus four baseline observations. It covers WAN exposure, firmware, DNS over TLS, file-sharing permissions, and USB SSD TRIM.
- **[RT-BE92U Wi-Fi expansion report][rt-be92u-wifi-expansion-report]** compares 20 mesh, router, and access-point options. It shows how the available backhaul changes the choice for the reference network, whether the link uses Ethernet, coax, or Wi-Fi.

## Input and audio

- **[Mechanical keyboard buying guide][mechanical-keyboards-and-accessories]** compares assembled keyboards, KBDfans builds, and accessories for US buyers. Its illustrated Mecha 65 guide covers connection modes, lighting, key testing, and switch inspection.
- **[Keychron and Lemokey Launcher setup][keychron-udev]** installs a system-wide udev rule granting the active local seat user access to matching USB HID interfaces and DFU bootloaders. Use `--check` to inspect the installed rule and `--verify` from the active desktop session to test access to connected devices. Installation requires udev 258 or later. The guide covers desktop Chrome, Edge, and Opera.
- **[Proton joystick detection check][joystick-ignore-check]** identifies keyboards and mice exposed as joysticks. The read-only Python tool checks launch options and Steam Input settings. Use `--proton-log` with a Proton HID trace to see which devices Wine exposed to the game.
- **[Yamaha SR-C20A Bluetooth reconnection][reconnect-soundbar]** uses a fish script and a systemd user service. Pair and trust the soundbar. If its address differs from the supplied one, set `RECONNECT_SOUNDBAR_MAC` in the service drop-in. The service checks the connection and A2DP transport. With lingering enabled, it can run before desktop audio is ready. Find the Yamaha output with `wpctl status` and play a track to confirm routing.

## Games and other devices

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup guide][retroarch-appletv4k]** supplies the global v5.8 `retroarch.cfg` for the third-generation Apple TV 4K on tvOS 27. Documentation edition 4 covers BIOS files, controllers, shaders, and recovery. Use WebDAV to back up saves off-device because tvOS can reclaim local storage.
- **[RetroArch per-core profiles][retroarch-configs]** work with your existing global configuration or the setup guide’s v5.8 baseline. Package revision 6 contains seven pairs of frontend overrides (`.cfg`) and core options (`.opt`). Merge desired settings into existing files. The supplied FinalBurn Neo `.opt` contains only comments, so keep any populated copy on the Apple TV.
- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming guide][pc-to-tv-game-streaming-1440p]** walks through a trial requesting 2560 × 1440 SDR at 60 fps from a CachyOS PC through an RT-BE92U. Record the stream size and client frame rate when the overlay or session log reports them. “Capture” describes the host. Check the Apple TV’s 4K SDR, 60 Hz HDMI output separately on a compatible Sony BRAVIA. The guide includes codec comparisons and a session worksheet.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]** runs the Windows game under Proton. The guide identifies the ten required DLC folders, installer and profile paths, and a save-and-reload test. It also covers alternate Steam setups, add-ons, multiplayer packs, and campaign recovery.
- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** covers a native x86-64 build with KDE Plasma and Vulkan, game configuration, LAN and online play, and profile backups. It requires licensed data from both *Command & Conquer: Generals* and *Zero Hour*.

### Other devices

- **[Crostini setup for the Lenovo Duet 5][ry-crostini]** provisions a Debian container on the ARM64 Chromebook. The Bash script installs desktop and gaming tools and saves checkpoints so an interrupted run can resume.
- **[Kenwood DDX57 firmware guide][kenwood-ddx57-firmware-update-guide]** identifies eligible DDX5707S and DDX57S units by their installed APP and MCU versions. It covers USB preparation on Linux, macOS, and Windows, plus version checks after the update.

## Reading and collecting

- **[Reading & Collecting: Horror and Rome in Comics][reading-collecting-horror-rome-comics]** pairs illustrated reading paths with edition catalogs. Revision 14 has 119 pages and 323 entries across four parts. Use the title and creator indexes to find a work, then use the printable worksheet on page 119 to match a hardcover to a listing. Price records distinguish asking prices from completed sales.
- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** uses a 120-page US Letter interior to show how to order one full-color book. In the [32-page edition][print-guide-32], the fillable worksheet on page 5 compares delivered quotes from Lulu, Mixam, and Printivity. The catalog retains 66 horror-comic campaign and resale records, with dated evidence for asking prices and recorded sales.

## <a id="engineering-conventions"></a>Version and file checks

- **Match the installer and verifier to the task.** The KVM guide pins both scripts at 7.309.0. For the ISO kit, run `fish setup.fish --version` in its directory. The [setup script][iso-pin-script] requires 7.302.0 while the [kit README][iso-pin-readme] names 7.195.0 r1. The [7.302.0 installer][iso-installer-7302] and [matching verifier][iso-verifier-7302] satisfy the script’s version check.
- **Verify PDF downloads.** The BIOS reference, router audit, Wi-Fi report, and Kenwood guide publish SHA-256 digests for their PDFs. So do the mechanical keyboard, Steam Link, Vox Populi, Zero Hour Reforged, and Reading & Collecting guides. Compare the downloaded PDF with the digest for its edition. The post-boot report builder documents the inputs, filenames, fonts, libraries, and zlib build needed to reproduce a report.

Check each project for its license and third-party notices.

[GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [Index license (MIT)](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[iso-installer-7302]: https://github.com/ryanmusante/ry-install/tree/0f7218ab2189949f54ff254bf3e6399e49fdf086
[iso-pin-readme]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/d969c92ef26207e95721ce72c03443e73ecaca8f/README.md#L9
[iso-pin-script]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/d969c92ef26207e95721ce72c03443e73ecaca8f/setup.fish#L6
[iso-verifier-7302]: https://github.com/ryanmusante/ry-verify/tree/ef17ed7091ba57e3bbf43dca729912cd35d06be9
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kvm-fish-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.fish
[kvm-guide-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.pdf
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-guide-32]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/3ef8b00cefbd288d882850835fe74b6e1cd5ce97/Print_Plan_and_Collectors_Guide.pdf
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
