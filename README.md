# Ryan Musante · Systems Engineering

**Version 1.8.2** · December 12, 2026 · [Changelog](CHANGELOG.md) · [Website](https://ryanmusante.github.io/)

<a id="systems-field-notes"></a><a id="start-here"></a>These 24 projects cover the Beelink GTR9 Pro workstation, home networking, peripherals, games, book printing, and comics. [Check versions and downloads](#version-and-file-checks) before you install or update.

<nav aria-label="Project index sections" markdown="1">

- [CachyOS workstation](#cachyos-on-the-gtr9-pro)
- [Builds and references](#builds-and-reference-guides)
- [Home networking](#network)
- [Input and audio](#input-and-audio)
- [Games and devices](#games-and-other-devices)
- [Reading and collecting](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

The reference workstation uses an AMD Ryzen AI Max+ 395 with Radeon 8060S graphics. The standalone fish installer and verifier use profile **7.310.0**. Run both as your normal user with sudo access.

- **[ry-install]** checks for a Ryzen AI Max CPU by default. It upgrades the system, adds and removes packages, updates `fstab`, systemd units and other configuration files, and rebuilds boot files. Check the [boot and root filesystem requirements](https://github.com/ryanmusante/ry-install#requirements) first. **If it exits with code `4` or prints `DO NOT REBOOT`, resolve the failure before restarting.**
- **[ry-verify]** checks managed files and runtime settings after a successful install and reboot. Use `--verify` for the full report. The silent `--check` mode covers managed files, boot parameters, unit states and the firewall input policy. Run `sudo -v` first, then the verifier with `--check`. Read fish’s `$status` immediately. For this probe, `0` means no drift detected, `10` means drift and `3` means no verdict.
- **[ry-dashboard]** displays CPU, GPU, network, storage, systemd and thermal data. This Bash monitor supports optional logging and compares selected settings with [profile 7.309.0][dashboard-baseline]. Its power readings depend on the available sensors.
- **[GTR9 post-boot log analysis][gtr9-postboot-log-analysis]** builds a PDF from a CachyOS bug report and the JSONL log from `--verify`. It rejects logs from `ry-verify --check`. Optionally add the installer log with `--install PATH` or export findings with `--json PATH`. The default PDF embeds unmasked inputs. Use `--no-attach` and review the report before sharing.

## Builds and reference guides

- **[CachyOS ISO kit][cachyos-gtr9-iso]** prepares a build tree on a configured GTR9 Pro using the [pinned 7.309.0 scripts][iso-sources]. The `fish setup.fish --dry-run` preview skips full host verification. Use `--replace` for a checked rebuild. Both `--replace` and `--force` retain the old tree. `--force` skips the host verifier and accepts unpinned sources, but script versions and declarations must still agree. Calamares needs internet access to download packages and installs both scripts on the target.
- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** maps the v2.2 board’s GTRPRPI1001C menus and compares them with GTRPR07. Match the board and firmware first. The catalog includes hidden controls, read-only fields and shared driver menus. Check the machine separately for saved settings.
- **[CachyOS tuning audit][cachyos-tuning-audit]** orders proposals for profile 7.302.0 by implementation risk. It ranks 26 gaming candidates by expected effect on frame times and explains how to measure the results.
- **[CachyOS KVM configuration][cachyos-kvm-configuration]** pairs the [7.2.0 PDF][kvm-guide-720] with a [fish companion][kvm-fish-720] containing 74 numbered steps and recovery functions. Stage the companion and both pinned 7.309.0 checkouts in the guest before removing its temporary network adapter. Verify isolation, shut down and back up the disk, domain XML, writable UEFI variables and firmware digest record. Test a separately named restore.
- **[Strix Halo local LLM guide][strix-halo-guide]** preserves the July 29, 2026 snapshot of a guide to Ollama, llama.cpp, GPU backends and benchmarks on Ubuntu 24.04 with the Ryzen AI Max+ 395 and Radeon 8060S. See the [upstream guide](https://github.com/hogeheer499-commits/strix-halo-guide) for later changes.

## Network

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** gives commands, pass criteria and fixes for 20 checks on stock Asuswrt, plus four baseline observations. It covers WAN exposure, firmware, DNS over TLS and file sharing. Back up the USB SSD before testing TRIM.
- **[RT-BE92U Wi-Fi expansion report][rt-be92u-wifi-expansion-report]** compares 20 mesh, router and access point options. Figure 1 helps you choose between Ethernet, MoCA over coax and wireless backhaul.

## Input and audio

- **[Mechanical keyboard buying guide][mechanical-keyboards-and-accessories]** compares 180 accessories, 32 assembled keyboards and three KBDfans builds for US buyers. Pages 89–95 of [revision 55][keyboard-55] cover Mecha 65 connection modes, lighting, key testing and switch inspection.
- **[Keychron and Lemokey Launcher setup][keychron-udev]** requires systemd-udev 258 or later for installation. The system-wide rule grants the active user on the local seat read and write access to matching USB HID interfaces and DFU bootloaders. Use `--check` to inspect the rule and `--verify` in the active desktop session to test each device mode separately. The guide covers Chrome, Edge and Opera.
- **[Proton joystick detection check][joystick-ignore-check]** identifies keyboards and mice that Linux lists as joysticks. The read-only Python tool checks Steam launch options and Steam Input settings. Use `--proton-log` with a Proton HID trace to see which devices Wine exposed to the game.
- **[Yamaha SR-C20A Bluetooth reconnection][reconnect-soundbar]** uses a fish script and a systemd user service. Pair and trust the soundbar, then set `RECONNECT_SOUNDBAR_MAC` in a service drop-in if its address differs. The service can start before desktop audio when lingering is enabled. The service checks the Bluetooth connection and a configured A2DP transport, which can be idle. Check the output with `wpctl status` and play a track.

## Games and other devices

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup guide][retroarch-appletv4k]** supplies the global v5.8 `retroarch.cfg` for third-generation Apple TV 4K on tvOS 27. [Edition 5][retroarch-edition-5] covers BIOS files, controllers, shaders and recovery. Back up saves and states off-device over WebDAV because tvOS can reclaim cached files.
- **[RetroArch per-core profiles][retroarch-configs]** work with your own global configuration or the guide’s v5.8 baseline. Package revision 6 contains seven pairs of frontend overrides (`.cfg`) and core options (`.opt`). Merge changes into existing files. Keep any populated FinalBurn Neo `.opt` because the supplied file contains only comments.
- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming guide][pc-to-tv-game-streaming-1440p]** requests 2560 × 1440 SDR at 60 fps with a 40 Mbit/s cap from a CachyOS PC through an RT-BE92U. Record stream dimensions and client frame rate when reported. “Capture” describes the host. Check the Apple TV’s 4K SDR, 60 Hz HDMI output separately on a compatible Sony BRAVIA. The guide includes codec comparisons and a session worksheet.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]** covers Vox Populi 5.5.1 with the Windows game under Proton. Check the ten required DLC folders, installer and profile paths, then save and reload a game. The guide also covers alternate Steam setups, add-ons, multiplayer packs and campaign recovery.
- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** covers a native x86-64 build with KDE Plasma and Vulkan, configuration, LAN and online play, and profile backups. It requires licensed *Generals* and *Zero Hour* data. Steam’s *Zero Hour* normally includes the base archives in `ZH_Generals`.

### Other devices

- **[Crostini setup for the Lenovo Duet 5][ry-crostini]** configures an existing Debian ARM64 container on the Chromebook. The Bash script saves checkpoints for interrupted runs. Check its package results for desktop or gaming tools that need follow-up.
- **[Kenwood DDX57 firmware guide][kenwood-ddx57-firmware-update-guide]** covers DDX5707S and DDX57S units. Match the installed APP and MCU versions to the eligibility table before preparing a USB drive on Linux, macOS or Windows. The expected MCU result depends on the variant.

## Reading and collecting

- **[Reading & Collecting: Horror and Rome in Comics][reading-collecting-horror-rome-comics]** pairs reading paths with edition catalogs. In the [115-page revision 17][reading-17], start on page 5 for horror or page 77 for Rome. Find titles and creators on pages 108–113, then print page 115 to compare a hardcover with a seller’s listing. The guide distinguishes asking prices from completed sales.
- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** uses a 120-page US Letter interior to show how to order one full-color book. Page 5 of the [32-page guide][print-guide-32] has a fillable worksheet for delivered quotes from Lulu, Mixam and Printivity. The catalog includes 66 horror-comic campaign and resale records.

## <a id="engineering-conventions"></a>Version and file checks

- **Match the release.** The project names link to repositories that can change after the date above. Use the exact script revisions specified by the ISO kit or KVM guide. Check each project’s license and third-party notices.
- **Verify the file.** Compare the file’s SHA-256 digest with the value published for that filename and edition. The BIOS, router audit, Wi-Fi, keyboard, Steam Link, Vox Populi, Zero Hour, Kenwood and Reading & Collecting projects publish PDF digests. The RetroArch setup guide gives a digest for `retroarch.cfg`.
- **Reproduce a report.** The post-boot project lists the input files, filenames, fonts, library versions and zlib build needed to reproduce its PDF.

[GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [Index license (MIT)](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[dashboard-baseline]: https://github.com/ryanmusante/ry-dashboard/blob/44ae2877a47c566f6bd6ad6475624c4653a8a857/README.md#profile-baseline
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eccccd3431fbf21c6215a27e6871047388908af8/README.md#source-revisions
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[keyboard-55]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/abb9b2fcb97b493437fe148efb9bcc1c2bf03751/Mechanical_Keyboards_and_Field_Guide.pdf
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-fish-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.fish
[kvm-guide-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.pdf
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-guide-32]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/3ef8b00cefbd288d882850835fe74b6e1cd5ce97/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[reading-17]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/ea29d89ad99ec11995ab02f3e05091e758d6fcc4/Reading_and_Collecting_Horror_and_Rome_Rev17.pdf
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reconnect-soundbar]: https://github.com/ryanmusante/reconnect-soundbar
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-edition-5]: https://github.com/ryanmusante/retroarch-appletv4k/blob/73b0b231ef6ec2d3ee5059d01d77e2ccd9c7beb2/RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[strix-halo-guide]: https://github.com/ryanmusante/strix-halo-guide
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
