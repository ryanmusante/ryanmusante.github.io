# Ryan Musante · Systems Engineering

**Version 1.9.0** <span>·</span> 2026-12-25 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>Browse 23 engineering and reference projects by task—accounting, alongside this index and the [profile overview][ryanmusante-profile], for all 25 public repositories on `ryanmusante`. Each title opens the live repository; each description links to the exact revision reviewed for this index. [Verify versions and file digests](#version-and-file-checks) before deploying.

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#network)
4. [Keyboards & input](#keyboards-and-input)
5. [Games & devices](#games-and-other-devices)
6. [Books & comics](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

The reference platform is a Beelink GTR9 Pro with an AMD Ryzen AI Max+ 395 and Radeon 8060S (`gfx1151`) graphics. Deploy **7.312.0** for both the standalone installer and verifier—the dashboard (`1.9.0`), ISO kit (`7.312.0`) and KVM companion (`7.3.0`) all align to this baseline. Run both scripts as your regular desktop user with fish 3.6 or later and fish’s default `regex-easyesc` feature enabled; never launch either script directly with `sudo`. Cache credentials with `sudo -v` before each full run or silent probe.

- **[ry-install]**

  Review the [boot and root filesystem requirements][install-requirements] and [installation and recovery guide][install-guide]. Unsupported root layouts (Btrfs subvolumes, ZFS, `dm-crypt`, LVM or `md` RAID) and low free space exit `3` before preflight. Before running the installer, upgrading a kernel or [regenerating boot entries][sdboot-regeneration], back up custom entries and those for other operating systems outside `/boot/loader/entries/`, where regeneration can remove them. The unattended run checks for a Ryzen AI Max CPU by default, upgrades packages, installs and removes profile packages, updates ext4 options in `fstab`, configures systemd units and rebuilds boot files.

  <strong class="stop">Do not reboot</strong> after exit `4`, a `FAIL-BOOT-CRITICAL` verdict, a `DO NOT REBOOT` warning, a failed boot-file write or an uncertain restore. A single-file write or readback failure can return `1` before entry regeneration. Resolve the fault, confirm every installed kernel’s entry exists under `/boot/loader/entries/` and verify that the CachyOS entry points to the active root UUID.

- **[ry-verify]**

  After rebooting, run [the full audit][verify-checks] with `--verify` (see the [verification and drift guide][verify-guide]). It regenerates all 18 managed files in memory for byte comparison and checks boot entries, kernel and initrd files, packages, units, `fstab` options and live runtime state. Review `WARN` lines even on exit `0`. The silent `--check` probes managed files, live kernel parameters, unit states and the firewall input policy. Read fish’s `$status` immediately: `0` means clean, `10` means confirmed drift and `3` means a prerequisite or uncached-sudo stop produced no verdict.

- **[Post-boot log analysis][gtr9-postboot-log-analysis]**

  Run `sudo cachyos-bugreport.sh` and decline its upload prompt. [Builder 7.42.0][report-usage] (documented in the [guide PDF][report-guide]) pairs the local bug report with a JSONL log from `ry-verify --verify` (tested through `7.312.0`; `--check` logs are rejected). Pass `--install PATH` to include an installer log, `--compare` to diff runs and `--json PATH` to export structured findings. Generated reports embed unmasked input logs by default; pass `--no-attach` and inspect visible text and any JSON before sharing.

- **[ry-dashboard]**

  Version **1.9.0** monitors six real-time panels in Bash 5 without `sudo`: CPU scaling, Radeon 8060S power plus Strix Halo UMA `GTT` and `VRAM`, Wi-Fi 7 Multi-Link Operation (MLO) channels and Ethernet, NVMe and ext4 storage, systemd units and thermals. It compares live settings against [profile 7.312.0][dashboard-baseline], supports keyboard scrolling in expanded panels, honors `--color` when `NO_COLOR` is set and records optional CSV or JSONL logs. Power readings depend on exposed sensors.

## Builds and reference guides

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]**

  [Reference 1.11.3][bios-guide] catalogs 918 settings from `GTRPRPI1001C` across 100 pages for the v2.2 board with dual RTL8127 10GbE NICs, including hidden and read-only controls. Compare saved values on your machine first. Pages 78 and 97 compare `GTRPR07` and `GTRPR09`; ask Beelink to confirm the upgrade path from `GTRPRPI1001C` before flashing either image.

- **[CachyOS tuning audit][cachyos-tuning-audit]**

  The [audit of the 7.311.0 scripts][tuning-audit] verifies all 18 managed configuration bodies, reviews boot entries and recovery copies, warns against the Linux `7.3.0`–`7.3.10` and `7.4-rc` GPU-hang window (use `7.4.0+` or LTS) and evaluates 33 gaming test candidates. Back up boot entries before kernel upgrades and measure frame times before and after each trial.

- **[CachyOS ISO kit][cachyos-gtr9-iso]**

  Prepare a custom live ISO build tree on a configured, verified GTR9 Pro from a path without spaces using the [pinned 7.312.0 scripts][iso-sources]. `fish setup.fish --dry-run` probes `/boot` non-interactively via `sudo -n` and skips full host verification. Use `--replace` for a checked rebuild; both replacement modes preserve `.previous` trees. `--force` skips the host verifier and permits unpinned scripts whose nine profile lists agree. Because the upstream [ISO builder][iso-build] can patch `/usr/bin/mkarchiso`, run builds on a dedicated host or VM. Calamares pulls live packages online and deploys both scripts onto plain `ext4` or top-level Btrfs targets.

- **[CachyOS KVM configuration][cachyos-kvm-configuration]**

  The [33-page 7.3.0 PDF/UA-1 guide][kvm-guide] and [fish companion][kvm-fish] cover 75 indexed listings—74 numbered operational steps plus `recovery-functions`—and include `--self-test` batch validation. Stage the companion and both pinned **7.312.0** checkouts inside the guest (`P0`–`P5`) before removing its temporary `passt` adapter (`P6`). Disable autostart, shut down the guest, capture the four-artifact SHA-256 cold baseline (`domain.xml`, `disk.qcow2`, `uefi-vars.fd` and `firmware.sha256`) and boot an independently named restore (`P7`–`P9`) before using the optional Squid and `nftables` proxy VM.

## Network

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]**

  The [15-page stock Asuswrt runbook][router-guide] (`v1.9.1`, revised December 23, 2026) covers 20 graded checks and four `INFO` observations on `3.0.0.6.102`. Begin with `C-01` in the local HTTPS web interface and stop on unexplained keys, logins or restart schedules. Optional hardened OpenSSH snapshots and the BusyBox `netstat -lntu` [listener check][router-listeners] apply only when `C-01` and `C-02` pass, client `Match` rules are trusted and LAN-only key access already works. Check documented USB SSD discard support; do not run TRIM or force UNMAP during the audit. Local checks cannot rule out compromise.

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]**

  [Report 1.12.1][wifi-guide] compares 22 designs across 20 pages. Page 5 covers Ethernet, MoCA over coax and wireless backhaul; page 7 compares candidate paths. Before changing hardware, follow page 9 to export and encrypt router settings and back up USB SSD data separately. Capture a baseline, repeat the applicable trials on pages 10–12 after adding the node and evaluate medians with page 20.

## <a id="input-and-audio"></a>Keyboards and input

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]**

  Compare 180 accessories, 32 assembled keyboards and three KBDfans builds for US buyers across 123 pages. The Dry Studio Mecha 65 owner’s field guide spans pages 99–111 of [Revision 57][keyboard-guide]: follow page 100 to activate the board over USB before wireless pairing on page 101, print the desk card from page 104 and run the key checks on pages 105–108.

- **[PBTfans Blush buying guide][pbtfans-blush-buying-guide]**

  [Revision 4][blush-guide] prices a single-store US order pairing an assembled Baby Pink Evoworks Evo75 with the genuine PBTfans Blush Base Kit across nine PDF/UA-1 pages. Page 1 breaks down the recommended MechMods cart, page 2 maps Base Kit caps to all 80 Evo75 keys, pages 3–4 compare other one-store pairs and post-de-minimis US import charges, page 5 covers pre-swap switch testing, page 6 details a two-order `$247.99` NUT65 route and pages 7–8 compare custom 65% parts and ten builders. Verify live stock, totals and [file checksums][blush-verify] before ordering.

- **[Keychron and Lemokey Launcher][keychron-udev]**

  [Version 1.7.4][launcher-requirements] installs `/etc/udev/rules.d/70-keychron.rules` outside chroots after checking PID 1’s root and `systemd-udevd` responsiveness (`jq` and `systemd-udev` 258 or later required). The rule grants the active local user read and write access on matching WebHID interfaces and three shared WebUSB DFU bootloader IDs; confirm the physical board before any firmware work. Compare the rule on disk with `--check` (unchanged across `1.7.0`–`1.7.4`) and run `--verify` as your desktop user to test sysfs-matched device nodes in the active normal or DFU mode (`5` indicates incomplete USB inventory). Open board settings in Launcher to test access without flashing firmware.

- **[Proton joystick check][joystick-ignore-check]**

  This read-only Python inspector (`1.11.1`) flags keyboard and mouse HID interfaces exposed among Linux joystick nodes. It checks Steam launch options and Steam Input for Deathtrap (`310510`) by default; pass `--appid ID` to both checks for another game. Record your launch options, [enable `PROTON_LOG=+hid`][joystick-setup], test input and quit the game, then add `--proton-log` to inspect the [runtime trace][joystick-trace] and distinguish creation attempts from controllers Wine actually created. Restore your launch options afterward.

## Games and other devices

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]**

  [Edition 6][retroarch-edition-6] covers RetroArch 1.22.2 on Apple TV 4K (3rd generation) with tvOS 27. The optional v5.8 `retroarch.cfg` replaces the global configuration, disables cloud sync, caps Favorites and History at ten entries each and retains ten numbered states per game. Back up settings, saves, states and both lists off the Apple TV first. Turn off **Save Configuration on Quit** before [replacing the file][retroarch-install] over WebDAV on a trusted LAN, re-download it to verify byte parity and force-quit and reopen RetroArch without saving once both copies match.

- **[RetroArch per-core profiles][retroarch-configs]**

  The [21-page v5.8 guide][core-guide] covers seven emulator cores. Back up existing files off the Apple TV first. If you keep [your own global configuration][core-settings], enable **Integer Scale** and set `run_ahead_secondary_instance = "false"` in a working copy of each 2D core’s `.cfg` except Beetle PCE Fast, which already sets it.

  With no game open, check the loading switches. Enable **Use Global Core Options File** to keep shared options, and choose **Save Current Configuration** before [testing Mesen][core-install]. Merge settings under `/config/<core>/`: copy only `.cfg` for shared options, or add the matching `.opt` for per-core options while skipping the comment-only `FinalBurn Neo.opt`.

  `Genesis Plus GX.opt` switches Sega CD memory to per-game files and `Mupen64Plus-Next.opt` selects Rumble Paks for Nintendo 64. If earlier saves disappear, [check the memory settings][core-saves] before saving or formatting.

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]**

  [Revision R22][stream-guide] starts with a `2560 × 1440` SDR stream request at 60 fps and a 40 Mbit/s cap from a CachyOS host through an RT-BE92U. Record received stream dimensions and client frame rate where available; “Capture” describes the host, while a `3840 × 2160` at 60 Hz banner on the Sony BRAVIA reflects the Apple TV’s separate HDMI output. Page 20 compares 40 and 35 Mbit/s trials.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]**

  Run [Vox Populi 5.5.1][vox-guide] with the Windows edition under Proton 11.0 and finish `5.4.x` campaigns on their original installation. Back up your profile, custom `Assets` files, installer or modpack and any Steam Cloud saves first (page 6), then verify all ten DLC folders. Pages 9–10 cover the official installer and Vox Populi Launcher `2.2.0`. Move any existing modpack out of the game folder before a regular install; load regular saves through **MODS** and **NEXT** (pages 11–12), or use the main menu with a modpack (page 17).

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]**

  [Revision 58][zero-guide] covers native x86-64 play on CachyOS with KDE Plasma and Vulkan across 25 pages. Back up your profile and supply licensed *Generals* and *Zero Hour* data (Steam’s *Zero Hour* normally includes base archives in `ZH_Generals`). Page 20 compares prebuilt Linux downloads with source builds, and pages 3–7 illustrate `v4.5.2`. Keep profiles and licensed data outside `build-linux/ZeroHourReforged`, which the build script replaces; for `v5.1.0`, follow page 3 and the page 16 section of the embedded `Commands.txt` PDF attachment.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]**

  Back up the Linux container outside Crostini before provisioning ARM64 Debian 12 or 13 on ChromeOS (`9.0.1`). The Bash installer validates the script version, Debian release and resource options on tagged checkpoints, whereas older numeric checkpoints can resume with a warning and skip setup steps. For an upgrade or migration, [review the existing installation][crostini-migration] and restart from step 1; after rebooting Linux, run [`--verify`][crostini-verify] to audit the session without installing packages.

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]**

  [Guide 1.2.2][kenwood-guide] applies strictly to **DDX5707S** and **DDX57S** receivers. After any update attempt, turn to page 8 first for verification and recovery. Before starting a new update, confirm the exact receiver model and market of sale, compare both full version strings on page 2 and verify APP eligibility plus an exact MCU match in row A before considering row B—stop if the pair is ambiguous. Pages 3–6 cover download verification and USB preparation; read all safety steps on page 7 before connecting the drive.

## Reading and collecting

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]**

  In [Reading & Collecting, Revision 18][reading-18], open page 5 for horror or page 79 for ancient Rome across 323 entries under 296 title headings. Locate titles on pages 116–118 and creators on pages 119–122. Page 112 compares two booksellers’ asking prices against a completed auction sale and shows how condition, signatures and buyer fees affect valuation.

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]**

  Compare single-copy US Letter hardcover and book-printing charges for a 120-page interior across the [40-page guide][print-guide]. Page 5 models three illustrative quotes to show how shipping tiers and delivery dates shift the decision, while pages 29–40 index 66 horror-comic crowdfunding and resale records by title and source.

## <a id="engineering-conventions"></a>Version and file checks

- **Match the pinned baseline.** `ry-install`, `ry-verify`, `cachyos-gtr9-iso`, `ry-dashboard` (`1.9.0`) and `cachyos-kvm-configuration` (`7.3.0`) all target profile **7.312.0**, while `cachyos-tuning-audit` evaluates **7.311.0**. Check each repository’s license and third-party notices (`MIT`, `CC BY 4.0` or project-specific terms).
- **Verify downloaded files.** Download PDFs locally to use internal bookmarks and links, then compare SHA-256 digests against the README at the same commit. Thirteen of the 14 standalone PDF guides publish SHA-256 checksums (`cachyos-kvm-configuration.pdf` is the lone exception, alongside the three workstation `README.pdf` companions). The ISO kit also pins raw script SHA-256 digests for `ry-install` and `ry-verify`, and the RetroArch repositories publish digests for `retroarch.cfg` and all 14 per-core `.cfg` and `.opt` files.
- **Reproduce generated reports.** `gtr9-postboot-log-analysis` specifies the Python `3.12`–`3.14`, ReportLab, matplotlib, svglib, Pillow, IBM Plex font and `zlib` build requirements needed to reproduce byte-identical PDFs.

[Back to top](#ryan-musante--systems-engineering) <span>·</span> [Website](https://ryanmusante.github.io/) · [GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/a5ca3248d90cd3f332f8d6f4646748b1559bb2de/GTR9Pro_BIOS_Settings.pdf
[blush-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/637cdd73012244166eae38aae731ea29cbd5b78f/PBTfans_Blush_Buying_Guide.pdf
[blush-verify]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/637cdd73012244166eae38aae731ea29cbd5b78f/README.md#verify-the-download
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[core-guide]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/retroarch-configs-v5.8.pdf
[core-install]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#install-one-profile
[core-saves]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#troubleshooting
[core-settings]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#settings-the-profiles-inherit
[crostini-migration]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#existing-installations
[crostini-verify]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#verification
[dashboard-baseline]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/README.md#profile-baseline
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[install-guide]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.pdf
[install-requirements]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#requirements
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#build-the-iso
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#source-revisions
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-setup]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#check-a-game
[joystick-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#runtime-trace
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kenwood-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/b0f0bc5056516842726184814d51bf7e1bedde8a/ddx57-firmware-update-guide.pdf
[keyboard-guide]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/Mechanical_Keyboards_and_Field_Guide.pdf
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-fish]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish
[kvm-guide]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.pdf
[launcher-requirements]: https://github.com/ryanmusante/keychron-udev/blob/7c8972d231e89935f706e61f60440d3a8a4605c4/README.md#commands-and-requirements
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/213652418179338263d59e1011435175ab6ab170/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[reading-18]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/7d8056d9122dfe992be681246ba950dd2b92b616/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[report-guide]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.pdf
[report-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#usage
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-edition-6]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[retroarch-install]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install
[router-guide]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/rt-be92u-ssh-audit.pdf
[router-listeners]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-listener-check
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[ryanmusante-profile]: https://github.com/ryanmusante/ryanmusante
[sdboot-regeneration]: https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/de9c1e4b59dd8671e1d61b5b9e1fd07aa684ed19/systemd-boot-manager/sdboot-manage#L382-L389
[stream-guide]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/e6e25c9b016a865c5ab9232d4a74d53a6c734c9f/Steam_Link_Apple_TV_1440p.pdf
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/46092d895650e488e1e8788167e5b05616d7fab7/cachyos-tuning-audit.md
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md#checks
[verify-guide]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.pdf
[vox-guide]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-guide]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/c49ace151f0900e226c4db7dbe1d8ad38812402c/wifi-expansion-report-v1.12.1.pdf
[zero-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/528b6e8968b9c3de03b8947a87eda4d9eb47fd5e/Zero_Hour_Reforged_Guide.pdf
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
