# Ryan Musante · Systems Engineering

**Version 1.8.5** <span>·</span> 2026-12-15 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>Browse 24 projects by task. Each project title opens its GitHub repository. [Check versions and downloads](#version-and-file-checks) before installing or updating software.

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#network)
4. [Input & audio](#input-and-audio)
5. [Games & devices](#games-and-other-devices)
6. [Books & comics](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

The reference system is a Beelink GTR9 Pro with an AMD Ryzen AI Max+ 395 and Radeon 8060S graphics. The standalone installer and verifier use profile **7.310.0**. Run both fish scripts as your normal user with sudo access.

- **[ry-install]**

  Check the [boot and root filesystem requirements](https://github.com/ryanmusante/ry-install#requirements). Before installation or a kernel upgrade, back up custom and other operating systems’ boot entries outside `/boot/loader/entries/`. With this profile, [boot entry regeneration][sdboot-regeneration] can remove those files. The installer checks for a Ryzen AI Max CPU by default, upgrades the system, changes packages, updates `fstab` and systemd units, and rebuilds boot files.

  **Stop before rebooting** on exit `4` or a `DO NOT REBOOT` warning. Also stop if a boot file failed to write, a restore is uncertain or an intended boot entry is missing. A failed boot-file readback in single-file mode can return `1`.

- **[ry-verify]**

  After a successful install and reboot, use `--verify` for the full report. Review warnings even on exit `0`. The silent `--check` probe covers managed files, the running kernel’s parameters, unit states and the firewall input policy. Check the boot entries on disk separately. Run `sudo -v` first. After the probe, read fish’s `$status` immediately. For this probe, `0` means no drift detected, `10` means drift and `3` means no verdict.

- **[Post-boot log analysis][gtr9-postboot-log-analysis]**

  Decline the bug report tool’s upload prompt. Build the PDF locally from the CachyOS report and the JSONL log from `--verify`. The builder rejects `--check` logs. Add an installer log with `--install PATH` or export findings with `--json PATH`. The PDF embeds unmasked inputs by default. Use `--no-attach` and review the report before sharing.

- **[ry-dashboard]**

  Monitor CPU, GPU, network, storage, systemd and thermal data. This Bash dashboard supports logging and compares selected settings with [profile 7.309.0][dashboard-baseline]. Power readings depend on the available sensors.

## Builds and reference guides

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]**

  Match your board, Ethernet controller and firmware first. [Version 1.11.1][bios-guide] covers GTRPRPI1001C on the v2.2 board with RTL8127 Ethernet and compares GTRPR07 and GTRPR09. The catalog includes hidden controls and read-only fields. Check the machine for saved values.

- **[CachyOS tuning audit][cachyos-tuning-audit]**

  [Profile 7.310.0, revision 2][tuning-r2] covers boot entry checks, recovery limits and 26 proposed changes for gaming workloads. Review your boot entries before the next kernel upgrade. Measure frame times on your system before and after each change.

- **[CachyOS ISO kit][cachyos-gtr9-iso]**

  Prepare a build tree on a configured GTR9 Pro using the [pinned 7.309.0 scripts][iso-sources]. The `fish setup.fish --dry-run` preview skips full host verification. Choose `--replace` for a checked rebuild. Both replacement modes retain the old tree. The `--force` option skips the host verifier and accepts unpinned sources, but the installer and verifier must still match in version and extracted declarations. Calamares needs internet access to download packages and installs both scripts on the target.

- **[CachyOS KVM configuration][cachyos-kvm-configuration]**

  The [7.2.0 PDF][kvm-guide-720] and [fish companion][kvm-fish-720] cover 74 numbered steps and separate recovery helpers. Stage the companion and both pinned 7.309.0 checkouts in the guest before removing its temporary network adapter. Verify isolation, shut down and back up the disk, domain XML, writable UEFI variables and firmware digest record. Test a separately named restore.

- **[Strix Halo local LLM guide][strix-halo-guide]**

  This July 29, 2026 snapshot covers Ollama, llama.cpp, GPU backends and benchmarks on Ubuntu 24.04 with the Ryzen AI Max+ 395 and Radeon 8060S. See the [upstream guide](https://github.com/hogeheer499-commits/strix-halo-guide) for later changes.

## Network

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]**

  Review WAN exposure, firmware, DNS over TLS and file sharing on stock Asuswrt. The guide gives commands, pass criteria and fixes for 20 checks, plus four baseline observations. Back up the USB SSD before testing TRIM.

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]**

  [Report 1.12.1][wifi-guide] compares 22 network designs. Start on page 5 for Ethernet, MoCA over coax and wireless backhaul. Compare options on page 7, then record field measurements on page 20.

## Input and audio

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]**

  Compare 180 accessories, 32 assembled keyboards and three KBDfans builds for US buyers. Pages 89–95 of [revision 55][keyboard-55] cover Mecha 65 connection modes, lighting, key testing and switch inspection.

- **[Keychron and Lemokey Launcher][keychron-udev]**

  Installation requires `jq` and systemd-udev 258 or later. The rule grants the active user on the local seat read and write access to matching USB HID interfaces and DFU bootloaders. Use `--check` to inspect the rule and `--verify` in the active desktop session to test each device mode separately. The guide covers Chrome, Edge and Opera.

- **[Proton joystick check][joystick-ignore-check]**

  This read-only Python tool flags possible keyboard and mouse interfaces among joystick devices. It checks Steam launch options and Steam Input settings. Use `--proton-log` to distinguish ignored devices, creation attempts and controllers created in Wine. Confirm actual input in the game.

- **[Yamaha SR-C20A reconnection][reconnect-soundbar]**

  Pair and trust the soundbar. If its address differs, set `RECONNECT_SOUNDBAR_MAC` in a systemd user service drop-in. The fish script checks Bluetooth and a configured A2DP transport, which can be idle. With lingering enabled the service can start before desktop audio. Check `wpctl status` and play a track.

## Games and other devices

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]**

  The global v5.8 `retroarch.cfg` targets a third-generation Apple TV 4K running tvOS 27. [Edition 5][retroarch-edition-5] covers BIOS files, controllers, shaders and recovery. Back up saves, states, Favorites and History off-device over WebDAV first. This profile disables cloud sync and limits each list to ten entries. tvOS can reclaim cached files.

- **[RetroArch per-core profiles][retroarch-configs]**

  Revision 6 supplies seven pairs of overrides (`.cfg`) and core options (`.opt`). Keep the global `retroarch.cfg` separate. Back up existing files, then [install each pair][core-install] in its matching `<Config>/<core>/` folder on the Apple TV. Merge only the settings you want. Keep any populated FinalBurn Neo `.opt` file because the supplied one contains only comments.

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]**

  Request 2560 × 1440 SDR at 60 fps with a 40 Mbit/s cap from a CachyOS PC through an RT-BE92U. Record the stream dimensions and client frame rate when reported. “Capture” describes the host. Check the Apple TV’s 4K SDR, 60 Hz HDMI output separately on a compatible Sony BRAVIA. The guide includes codec comparisons and a session worksheet.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]**

  Set up Vox Populi 5.5.1 with the Windows game under Proton. Check the ten required DLC folders, installer and profile paths, then save and reload a game. The guide covers alternate Steam setups, add-ons, multiplayer packs and campaign recovery.

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]**

  The native x86-64 guide covers KDE Plasma, Vulkan, configuration, LAN and online play, and profile backups. It requires licensed *Generals* and *Zero Hour* data. Steam’s *Zero Hour* normally includes the base archives in `ZH_Generals`.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]**

  Back up Linux before configuring an existing ARM64 Debian 12 or 13 container on ChromeOS. The Bash installer checks the script version, Debian release and resource settings before resuming a tagged checkpoint. Use `--verify` to check the setup without installing packages.

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]**

  [Guide 1.2.1][kenwood-guide] covers only the DDX5707S and DDX57S. Compare both full version strings, APP and MCU, with the table on page 2. Check for an exact MCU match in row A before considering row B. Pages 4–6 cover USB preparation on Linux, macOS and Windows. Verify both results on page 8.

## Reading and collecting

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]**

  In [Reading & Collecting, revision 17][reading-17], start on page 5 for horror or page 77 for Rome. Find titles and creators on pages 108–113. Print page 115 to compare a hardcover with a seller’s listing. The guide distinguishes asking prices from completed sales.

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]**

  Compare one-copy quotes for a 120-page US Letter interior. Page 5 of the [40-page guide][print-guide] has a 26-field worksheet for Lulu, Mixam and Printivity. The catalog covers 66 horror-comic campaign and resale records. Find titles and sources on pages 29–40.

## <a id="engineering-conventions"></a>Version and file checks

- **Match the release.** Repository contents can change after the date above. Use the exact script revisions specified by the ISO kit or KVM guide. Check each project’s license and third-party notices.
- **Verify the download.** Compare the SHA-256 digest with the published value for that filename and edition. The BIOS, router audit, Wi-Fi, keyboard, Steam Link, Vox Populi, Zero Hour, Kenwood and Reading & Collecting projects publish PDF digests. The RetroArch setup guide provides a digest for `retroarch.cfg`.
- **Reproduce a report.** The post-boot project lists the input files, filenames, fonts, library versions and zlib build needed to reproduce its PDF.

[Back to top](#ryan-musante--systems-engineering) · [Website](https://ryanmusante.github.io/) · [GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_BIOS_Settings.pdf
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[core-install]: https://github.com/ryanmusante/retroarch-configs/blob/fe7435986755a6187afca264f6d896368aa5f636/README.md#install-one-profile
[dashboard-baseline]: https://github.com/ryanmusante/ry-dashboard/blob/44ae2877a47c566f6bd6ad6475624c4653a8a857/README.md#profile-baseline
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eccccd3431fbf21c6215a27e6871047388908af8/README.md#source-revisions
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kenwood-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/66b6b20c37bce1fc7641991f76b362e8b16b2aa7/ddx57-firmware-update-guide.pdf
[keyboard-55]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/abb9b2fcb97b493437fe148efb9bcc1c2bf03751/Mechanical_Keyboards_and_Field_Guide.pdf
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-fish-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.fish
[kvm-guide-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.pdf
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/d5e54bcf730dc0a9531756d6439b82779c403979/Print_Plan_and_Collectors_Guide.pdf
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
[sdboot-regeneration]: https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/de9c1e4b59dd8671e1d61b5b9e1fd07aa684ed19/systemd-boot-manager/sdboot-manage#L382-L389
[strix-halo-guide]: https://github.com/ryanmusante/strix-halo-guide
[tuning-r2]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-guide]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/41d2b182edf8d5434393dfd60935c5f9af9bc53a/wifi-expansion-report-v1.12.1.pdf
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
