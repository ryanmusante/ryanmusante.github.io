# Ryan Musante · Systems Engineering

**Version 1.8.10** <span>·</span> 2026-12-23 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>Browse 24 projects by task. Each title opens the current repository. Each description links to the revision reviewed for this index. [Check versions and downloads](#version-and-file-checks) before installing.

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#network)
4. [Input & audio](#input-and-audio)
5. [Games & devices](#games-and-other-devices)
6. [Books & comics](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

The reference system is a Beelink GTR9 Pro with an AMD Ryzen AI Max+ 395 and Radeon 8060S graphics. Use **7.312.0** for both the standalone installer and verifier. Run both scripts as your normal user with fish 3.6 or later. Keep fish’s default `regex-easyesc` feature enabled. Cache sudo credentials with `sudo -v` before each full run or silent check.

- **[ry-install]**

  Check the [boot and root filesystem requirements][install-requirements]. Before running the installer, upgrading a kernel or [regenerating boot entries][sdboot-regeneration], back up custom entries and those for other operating systems outside `/boot/loader/entries/`. Regeneration can delete them. The unattended installer checks for a Ryzen AI Max CPU by default, upgrades the system, adds and removes packages, edits ext4 options in `fstab`, changes systemd units and rebuilds boot files.

  **Do not reboot** after exit `4`, a `DO NOT REBOOT` warning, a failed boot-file write or an uncertain restore. A single-file write or readback failure can return `1` before the rebuild. Resolve the failure, confirm all expected entries exist and check that the CachyOS entry points to the correct root device.

- **[ry-verify]**

  After rebooting, run [the full audit][verify-checks] with `--verify`. It checks boot entries, kernel and initrd files, packages and `fstab` options. Review warnings even on exit `0`. The silent `--check` covers managed files, live kernel parameters, unit states and the firewall input policy. Read fish’s `$status` immediately. For this probe, `0` means no drift detected, `10` means confirmed drift and `3` means no verdict.

- **[Post-boot log analysis][gtr9-postboot-log-analysis]**

  Decline the CachyOS bug report tool’s upload prompt. [Builder 7.42.0][report-usage] needs the local report and a JSONL log from the verifier’s `--verify` mode. It rejects `--check` logs. Use `--install PATH` to add an installer log and `--json PATH` to export findings. The generated PDF embeds unmasked inputs by default. Use `--no-attach` and review the PDF and any JSON before sharing.

- **[ry-dashboard]**

  Monitor CPU, GPU, network, storage, systemd and thermal data. This Bash dashboard supports logging and compares selected settings with [profile 7.309.0][dashboard-baseline]. Power readings depend on the available sensors.

## Builds and reference guides

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]**

  [Reference 1.11.3][bios-guide] lists 918 settings from GTRPRPI1001C on the v2.2 board with RTL8127 Ethernet. It includes hidden and read-only fields. Check saved values on your machine. Pages 78 and 97 compare GTRPR07 and GTRPR09. Ask Beelink to confirm the upgrade path from GTRPRPI1001C before flashing either image.

- **[CachyOS tuning audit][cachyos-tuning-audit]**

  The [audit of the 7.311.0 scripts][tuning-audit] reviews boot entries, recovery copies and 33 candidates for gaming tests. Check boot entries before a kernel upgrade. Measure frame times before and after each change.

- **[CachyOS ISO kit][cachyos-gtr9-iso]**

  Prepare the tree on a configured GTR9 Pro with the [pinned 7.309.0 scripts][iso-sources]. The `fish setup.fish --dry-run` preview skips full host verification. Use `--replace` for a checked rebuild. Both replacement modes retain the old tree. The `--force` option skips the host verifier and allows unpinned scripts, but their versions and extracted declarations must agree. The [ISO builder][iso-build] can modify `/usr/bin/mkarchiso` on the build host. Use a dedicated build system or VM. Calamares downloads packages online and installs both scripts on the target.

- **[CachyOS KVM configuration][cachyos-kvm-configuration]**

  The [7.2.0 PDF][kvm-guide-720] and [fish companion][kvm-fish-720] cover 74 numbered steps. Stage the companion and both pinned 7.309.0 checkouts in the guest before removing its temporary network adapter. Verify isolation and shut down the guest. On the host, load the recovery helpers and back up the disk, domain XML, writable UEFI variables and firmware digest record. Test a separately named restore.

- **[Strix Halo local LLM guide][strix-halo-guide]**

  The [July 29, 2026 snapshot][strix-snapshot] covers Ollama, llama.cpp, GPU backends and benchmarks on Ubuntu 24.04 with the Ryzen AI Max+ 395 and Radeon 8060S. See the [upstream guide](https://github.com/hogeheer499-commits/strix-halo-guide) for later changes.

## Network

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]**

  The [stock Asuswrt runbook][router-guide] covers 20 graded checks and four baseline observations. Start with C-01 in the local web interface. Stop on unexplained changes. SSH is optional. Use it only if C-01 and C-02 pass and key access already works over the LAN alone. For a USB SSD, check documented discard support. **Do not run TRIM or force UNMAP during the audit.** Local checks cannot rule out compromise.

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]**

  [Report 1.12.1][wifi-guide] compares 22 designs. Page 5 covers Ethernet, MoCA over coax and wireless backhaul. Compare options on page 7. Before making changes, follow page 9 to export and encrypt the router settings and back up SSD data separately. Record a baseline, then repeat the applicable tests on pages 10–12 after adding the node. Page 20 shows how to interpret the results.

## Input and audio

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]**

  Compare 180 accessories, 32 assembled keyboards and three KBDfans builds for US buyers. The Dry Studio Mecha 65 guide spans pages 99–111 of [revision 57][keyboard-guide]. On first use, follow page 100 to activate the keyboard over USB before pairing on page 101. The printable desk card is on page 104 and the key tests are on pages 105–108.

- **[Keychron and Lemokey Launcher][keychron-udev]**

  [Installation][launcher-requirements] needs `jq` and systemd-udev 258 or later. The rule requests read and write access for the active local user on matching USB HID interfaces and three DFU bootloader IDs. Other manufacturers use some of these IDs. Confirm the physical board before flashing. Inspect the rule with `--check`. Run `--verify` as your desktop user. A pass covers only the current mode, normal or DFU. Open the board’s settings in Launcher to test browser access without flashing firmware.

- **[Proton joystick check][joystick-ignore-check]**

  This read-only Python tool flags possible keyboard and mouse interfaces among joystick devices. It checks Steam launch options and Steam Input for Deathtrap (`310510`) by default. For another game, pass `--appid ID` to both checks. Save your launch options, [enable `PROTON_LOG=+hid`][joystick-setup], test input and quit the game. Add `--proton-log` to read the [runtime trace][joystick-trace]. Distinguish creation attempts from controllers Wine actually created. Restore your launch options afterward.

- **[Yamaha SR-C20A reconnection][reconnect-soundbar]**

  Pair and trust the soundbar. Set `RECONNECT_SOUNDBAR_MAC` in a systemd user service drop-in if the address differs. The enabled service runs once and can start before desktop audio if lingering is enabled. To retry from the desktop, run `systemctl --user start reconnect-soundbar.service`. The fish script checks Bluetooth and a configured A2DP transport, which can be idle. [Check playback][soundbar-test] with `wpctl status` and a test track.

## Games and other devices

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]**

  [Edition 6][retroarch-edition-6] covers RetroArch 1.22.2 on Apple TV 4K (3rd generation) with tvOS 27. The optional v5.8 `retroarch.cfg` replaces the global configuration, disables cloud sync and limits Favorites and History to ten entries each. It keeps ten numbered states per game. Back up settings, saves, states and both lists off the TV first. Turn off **Save Configuration on Quit** before [replacing the file][retroarch-install] over WebDAV on a trusted LAN. Download it again and compare it with the supplied file. If they differ, keep RetroArch open and retry or restore your backup. If they match, force-quit and reopen RetroArch without saving first.

- **[RetroArch per-core profiles][retroarch-configs]**

  The [v5.8 guide][core-guide] covers seven cores. Back up existing files off the TV. If you keep [your own global configuration][core-settings], enable **Integer Scale** and set `run_ahead_secondary_instance = "false"` in a working copy of each 2D core’s `.cfg` except Beetle PCE Fast, which already sets it.

  With no game open, check the loading switches. To keep shared options, enable **Use Global Core Options File**. Choose **Save Current Configuration** before [testing Mesen][core-install]. Merge settings in `/config/<core>/`. Copy only the `.cfg` for shared options. For per-core options, also copy the matching `.opt`. Skip the comment-only `FinalBurn Neo.opt`.

  `Genesis Plus GX.opt` switches Sega CD memory to per-game files. `Mupen64Plus-Next.opt` selects Rumble Paks for Nintendo 64. If earlier saves disappear, [check the memory settings][core-saves] before saving or formatting.

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]**

  [Revision R22][stream-guide] starts with a 2560 × 1440 SDR request at 60 fps and a 40 Mbit/s cap from a CachyOS PC through an RT-BE92U. Record the received dimensions and client frame rate when available. “Capture” describes the host. Check the Apple TV’s 4K SDR, 60 Hz HDMI output separately on the Sony BRAVIA. Page 20 compares trials at 40 and 35 Mbit/s.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]**

  Run [Vox Populi 5.5.1][vox-guide] with the Windows edition under Proton. Finish 5.4.x campaigns on their original setup. Back up the profile, custom `Assets` files, installer or modpack and any Steam Cloud saves (page 6). Check the ten DLC folders. Pages 9–10 cover the official installer and the community Linux launcher. For a regular installation, move any existing modpack out of the game folder. Save, quit and reload through **MODS** and **NEXT** (pages 11–12). With a modpack, use the main menu (page 17).

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]**

  [Revision 58][zero-guide] covers native x86-64 play with KDE Plasma and Vulkan. Back up your profile and use licensed *Generals* and *Zero Hour* data. Steam’s *Zero Hour* normally includes the base archives in `ZH_Generals`. Page 20 compares Linux downloads with source builds. Pages 3–7 illustrate v4.5.2. Keep profiles and licensed data outside `build-linux/ZeroHourReforged`. The build script replaces that folder. For v5.1.0, follow page 3 and the page 16 section of the PDF attachment `Commands.txt`.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]**

  Back up Linux outside the container before configuring ARM64 Debian 12 or 13 on ChromeOS. The Bash installer checks the script version, Debian release and resource settings on tagged checkpoints. It can resume an older numeric checkpoint with only a warning, skipping setup steps. For a migration, [review the old installation][crostini-migration] and start at step 1. After setup, restart Linux and use [`--verify`][crostini-verify] to check the new session without installing packages.

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]**

  [Guide 1.2.2][kenwood-guide] covers only the DDX5707S and DDX57S. After any update attempt, go to page 8 first for results and recovery. Before a new update, confirm the exact model and market of sale, then compare both full version strings on page 2. Check APP eligibility, then look for an exact MCU match in row A before considering row B. Stop if the pair is unclear. Pages 3–6 cover the download and USB preparation. Read the safety and update steps on page 7 before connecting the drive.

## Reading and collecting

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]**

  In [Reading & Collecting, revision 18][reading-18], start on page 5 for horror or page 79 for Rome. Find titles on pages 116–118 and creators on pages 119–122. Page 112 compares two booksellers’ asking prices with a completed auction sale and explains how condition, signatures and fees affect the comparison.

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]**

  Compare printing costs for one US Letter book with 120 interior pages. Page 5 of the [40-page guide][print-guide] uses three hypothetical quotes to show how shipping and delivery dates affect the choice. Find the 66 horror-comic campaign and resale records through the title and source index on pages 29–40.

## <a id="engineering-conventions"></a>Version and file checks

- **Match the release.** Use the exact installer and verifier revisions specified by the ISO kit or KVM guide. Check each project’s license and third-party notices.
- **Verify the download.** Save the PDF locally to use its links. Compare its SHA-256 digest with the README at the same commit. Twelve of the 13 linked PDFs have published checksums. KVM is the exception. The RetroArch projects also list checksums for the global profile and all 14 per-core files.
- **Reproduce a report.** The post-boot project lists the inputs, filenames, fonts, library versions and zlib build needed to reproduce its PDF.

[Back to top](#ryan-musante--systems-engineering) · [Website](https://ryanmusante.github.io/) · [GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/a5ca3248d90cd3f332f8d6f4646748b1559bb2de/GTR9Pro_BIOS_Settings.pdf
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[core-guide]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/retroarch-configs-v5.8.pdf
[core-install]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#install-one-profile
[core-saves]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#troubleshooting
[core-settings]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#settings-the-profiles-inherit
[crostini-migration]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#existing-installations
[crostini-verify]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#verification
[dashboard-baseline]: https://github.com/ryanmusante/ry-dashboard/blob/44ae2877a47c566f6bd6ad6475624c4653a8a857/README.md#profile-baseline
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[install-requirements]: https://github.com/ryanmusante/ry-install/blob/28c497ca2fe68a0e51a6433b722f4d8aeaaa0669/README.md#requirements
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eccccd3431fbf21c6215a27e6871047388908af8/README.md#build-the-iso
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eccccd3431fbf21c6215a27e6871047388908af8/README.md#source-revisions
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-setup]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#check-a-game
[joystick-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#runtime-trace
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kenwood-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/b0f0bc5056516842726184814d51bf7e1bedde8a/ddx57-firmware-update-guide.pdf
[keyboard-guide]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/Mechanical_Keyboards_and_Field_Guide.pdf
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-fish-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.fish
[kvm-guide-720]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/cbcd483a17ded5c849421f17fb9e20748d7f4552/cachyos-kvm-configuration.pdf
[launcher-requirements]: https://github.com/ryanmusante/keychron-udev/blob/6267cb707ae28d9fe78ffc881c4d3b38ece0c22f/README.md#commands-and-requirements
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/213652418179338263d59e1011435175ab6ab170/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[reading-18]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/7d8056d9122dfe992be681246ba950dd2b92b616/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reconnect-soundbar]: https://github.com/ryanmusante/reconnect-soundbar
[report-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/f7616e798dd61896a7d404078b3054ab4884b42a/README.md#usage
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-edition-6]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[retroarch-install]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install
[router-guide]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/0bbf1b331cadb8621981dfd5f59161a729289eae/rt-be92u-ssh-audit.pdf
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[sdboot-regeneration]: https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/de9c1e4b59dd8671e1d61b5b9e1fd07aa684ed19/systemd-boot-manager/sdboot-manage#L382-L389
[soundbar-test]: https://github.com/ryanmusante/reconnect-soundbar/blob/736a791476f4a9d5d2d5a561cb47092057562c8c/README.md#verify-on-the-host
[stream-guide]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/e6e25c9b016a865c5ab9232d4a74d53a6c734c9f/Steam_Link_Apple_TV_1440p.pdf
[strix-halo-guide]: https://github.com/ryanmusante/strix-halo-guide
[strix-snapshot]: https://github.com/ryanmusante/strix-halo-guide/blob/f4eb9ee1729fb0b257e7b960b2a1a8a154fb9090/README.md
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/46092d895650e488e1e8788167e5b05616d7fab7/cachyos-tuning-audit.md
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/8b0ad00548ce6cef145672a4966032f6b6c3d2a1/README.md#checks
[vox-guide]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-guide]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/c49ace151f0900e226c4db7dbe1d8ad38812402c/wifi-expansion-report-v1.12.1.pdf
[zero-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/528b6e8968b9c3de03b8947a87eda4d9eb47fd5e/Zero_Hour_Reforged_Guide.pdf
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
