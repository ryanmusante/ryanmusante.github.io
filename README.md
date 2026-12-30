# Ryan Musante <span class="title-separator">·</span> <span class="discipline">Systems Engineering</span>

**Index 2.0.5** <span>·</span> 2026-12-29 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>Browse **23 projects** by task. Titles open live repositories. File links open reviewed revisions. [Verify a download](#version-and-file-checks).

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#networking)
4. [Keyboards & input](#keyboards-and-input)
5. [Games & devices](#games-and-other-devices)
6. [Reading & collecting](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

To check an existing profile, start with [ry-verify][verify-checks]. To deploy it, first [match your hardware][bios-machine] to the [reference workstation][tuning-platform] (Beelink GTR9 Pro v2.2, Ryzen AI Max+ 395, Radeon 8060S, 128 GB).

Keep the installer, verifier and ISO kit at **7.312.0**. [Check both SHA-256 hashes][iso-sources]. Use Fish 3.6 or later with `regex-easyesc` enabled. Run `sudo -v`, then launch each script as your regular user.

- **[ry-install]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">7.312.0</span></span>

  Use the [7.312.0 installer][install-script]. GitHub’s automatic source ZIP for the [release tag][install-release] contains 7.154.1. This unattended upgrade targets [nine packages for removal][install-packages], replaces firewall rules, masks sleep and hibernation, disables IPv6 at boot and sets the Wi-Fi country to `US`.

  [Check the requirements][install-requirements]. Use UTF-8 and systemd-boot. Mount the EFI system partition at `/boot` or link `/boot` to it. XBOOTLDR and roots on Btrfs subvolumes, ZFS, device mapper or md RAID are unsupported. Preflight needs 2 GiB free on `/` and 200 MiB on a separate `/boot`. On stock CachyOS KDE, budget about 2 GiB for downloads and 7.5 GiB for installed packages.

  **Test a full backup.** The installer backs up only four boot files and `/etc/fstab`. Close other package managers. Save `/boot/loader/entries/` separately. With `REMOVE_EXISTING=yes`, installation and kernel updates can [delete every `*.conf` entry][sdboot-regeneration]. Restore custom and dual-boot entries after regeneration.

  <strong class="stop">Do not reboot</strong> after a failed boot-file write or restore, `FAIL-BOOT-CRITICAL`, exit `4` or an [interrupted package or boot step][install-interrupted]. Follow the [recovery guide][install-guide], pages 5 and 17. Wait for package and image builds to finish. Repair interrupted hooks. After a boot-critical failure, rerun the same operation successfully. Verify the root UUID, kernel and initramfs in the new entries.

- **[ry-verify]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">7.312.0</span></span>

  After reboot, run the [verifier][verify-script] with `--verify` to [audit the 18 managed files and runtime state][verify-checks]. Review warnings and skipped checks even on success.

  The silent `--check` tests a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive. [Verifier guide][verify-guide].

- **[Post-boot log analysis][gtr9-postboot-log-analysis]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-postboot-log-analysis<span class="meta-sep"> · </span><span class="edition">7.42.0</span></span>

  Run `sudo cachyos-bugreport.sh` in a private folder and decline upload. As your regular user, [pair the report][report-usage] with the full verifier JSONL log from the same boot. The installer log is optional.

  Use new filenames for the PDF and [JSON summary][report-summary] to [compare runs][report-compare]. Pass `--no-attach` to omit raw logs. Review both files before sharing. [Report guide][report-guide].

- **[ry-dashboard]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">1.9.0</span></span>

  Monitor clocks, temperatures, storage, networking and services against the [7.312.0 baseline][dashboard-baseline]. Use Bash 5 or later and a terminal with an alternate screen of at least 60 × 20 characters. Make the reviewed [script][dashboard-script] executable and run it without `sudo`. Record CSV with `--log` or JSONL with `--log --json`. On Strix Halo, `gpu_power` measures package power and `therm_tdp` reports the limit when available.

## Builds and reference guides

Use the ISO kit to test installation online. Choose the KVM guide for offline script review.

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-pro-bios-reference<span class="meta-sep"> · </span><span class="edition">1.14.6</span></span>

  Disconnect update media before [identifying the board and BIOS][bios-machine]. Some USB updates start automatically. The [100-page guide][bios-guide] covers 918 settings in `GTRPRPI1001C`. Page 54 distinguishes Intel and Realtek boards. Use the [Linux checks][bios-checks] on pages 98–99 to compare saved settings with runtime values. Confirm firmware compatibility with [Beelink][beelink-support]. [Verify the PDF][bios-verify].

- **[CachyOS tuning audit][cachyos-tuning-audit]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-tuning-audit<span class="meta-sep"> · </span><span class="edition">7.312.0+rev.16</span></span>

  The [208-page audit][tuning-audit] explains why both boot images rebuilt when all 18 managed files were unchanged. Start with 14 cases on page 7 or [browse by topic][tuning-contents]. The [corrected edition][tuning-release] cites [UEFI guide 1.13.0][bios-book]. The [327 passes][tuning-evidence] came from one workstation. The original logs were unavailable for a new replay.

  **For boot problems**, start on page 189. Stop if the checks on page 181 find a package lock. Complete the checklist on page 208 before rebooting. For print, [verify both PDF/X-4 files][tuning-verify] (`GRACoL2006_Coated1v2`, 240% ink limit) and compare the [cover spread][tuning-hardcover] with your template and the [print specifications][tuning-print].

- **[CachyOS ISO kit][cachyos-gtr9-iso]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-gtr9-iso<span class="meta-sep"> · </span><span class="edition">7.312.0</span></span>

  Stage the [pinned scripts][iso-sources] as the desktop user on a configured, rebooted GTR9 Pro. Use a path without spaces. Setup fetches the [upstream builder][iso-upstream], also mirrored in the [fork][cachyos-live-iso-fork]. A `--dry-run` skips full host verification and produces no manifest.

  [Build in isolation][iso-build] because the builder can patch `/usr/bin/mkarchiso`. Check all 26 payload hashes and the ISO digest. [Test in a disposable networked UEFI VM][iso-test] with systemd-boot, a FAT32 EFI partition mounted directly at `/boot` and an ext4 root. Calamares applies the profile automatically.

- **[CachyOS KVM configuration][cachyos-kvm-configuration]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-kvm-configuration<span class="meta-sep"> · </span><span class="edition">7.3.0</span></span>

  Verify the signature and digest of standard CachyOS media. Use the [33-page guide][kvm-guide] to stage `ry-install` and `ry-verify`. Keep the [Fish companion][kvm-fish] outside both checkouts. [Run its self-test][kvm-companion]. Power off, remove the guest network adapter and confirm isolation before and after boot.

  With the guest off and autostart disabled, save the disk image, domain XML, UEFI variables, firmware checksum record and `SHA256SUMS`. Keep a separate manifest copy and matching signed `edk2-ovmf` package. Test an offline restore with the original guest off.

## <a id="network"></a>Networking

For the **ASUS RT-BE92U** on stock Asuswrt, record the firmware and WAN port assignment. Before maintenance on a trusted router, encrypt the settings backup and copy USB data separately.

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-ssh-audit<span class="meta-sep"> · </span><span class="edition">1.9.1</span></span>

  Start in the local web interface. The [15-page runbook][router-guide] covers Asuswrt 3.0.0.6.102. Preserve logs and stop on unexplained activity. Use the [SSH snapshot][router-snapshot] and [listener check][router-listeners] only if C-01 and C-02 pass and LAN-only key access already works. Use `UNKNOWN` for inconclusive results among the [20 graded checks][router-index]. Local checks cannot rule out compromise. [Verify the runbook][router-verify].

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-wifi-expansion-report<span class="meta-sep"> · </span><span class="edition">1.13.0</span></span>

  Try Ethernet first for one workstation. For wider coverage, compare wired AiMesh, coax and wireless backhaul in the [20-page report][wifi-guide]. Check whether WAN occupies the only 10 Gb/s port. Review the [18-router comparison][wifi-benchmark] and [US models][wifi-us-model]. [Measure a baseline][wifi-cachyos] and [test one change at a time][wifi-trial]. [Verify the report][wifi-verify].

## <a id="input-and-audio"></a>Keyboards and input

Match the layout and switch type before buying parts. For input problems, check the connection mode before changing permissions.

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]** <span class="card-meta"><span class="meta-sep">· </span>mechanical-keyboards-and-accessories<span class="meta-sep"> · </span><span class="edition">Rev 59</span></span>

  Compare 32 keyboards, 143 accessories and three builds in the [115-page field guide][keyboard-guide] (`PDF/X-4` and `PDF/UA-1`, `Coated FOGRA39`, 0.125 in bleed). Check fit and safety on pages 3–22. The Mecha 65 guide starts on page 90, with a desk card on page 95. Pages 103–104 illustrate strap options for the K2 HE, Mecha 65 and RK84 ahead of the glossary and indexes. No products or strap placements were tested on hardware. [Verify the keyboard guide][keyboard-verify].

- **[PBTfans Blush buying guide][pbtfans-blush-buying-guide]** <span class="card-meta"><span class="meta-sep">· </span>pbtfans-blush-buying-guide<span class="meta-sep"> · </span><span class="edition">Rev 5</span></span>

  The [nine-page guide][blush-guide] pairs an assembled ANSI Evo75 with a separate Blush Base Kit in one order. Follow the keycap map on page 2. Recheck stock, duties and shipping. The US estimate combines December 2026 prices with January 2027 DHL fees. [Verify the buying guide][blush-verify].

- **[Keychron and Lemokey Launcher][keychron-udev]** <span class="card-meta"><span class="meta-sep">· </span>keychron-udev<span class="meta-sep"> · </span><span class="edition">1.8.0</span></span>

  Connect a [supported keyboard][launcher-devices] by USB data cable. Select Cable mode if available. Run [`--self-test` and `--check`][launcher-requirements] before changing the rule. If it matches, run `--verify` as your desktop user. Confirm browser access by opening Launcher settings. Never flash firmware to test permissions.

- **[Proton joystick check][joystick-ignore-check]** <span class="card-meta"><span class="meta-sep">· </span>joystick-ignore-check<span class="meta-sep"> · </span><span class="edition">1.13.6</span></span>

  If typing triggers controller prompts, save the launch options, controller override, compatibility tool and logs. Exit Steam and [check stored settings][joystick-setup]. Use `--appid` for games other than Deathtrap. Match device IDs with the gamepad connected. Use the [Proton notes][joystick-proton] to [compare traces][joystick-trace] with `--proton-log`. Test in game and restore your settings.

## Games and other devices

Choose RetroArch for local emulation or Steam Link to stream from a PC. For strategy games, check save compatibility before upgrading.

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-appletv4k<span class="meta-sep"> · </span><span class="edition">Edition 6</span></span>

  The [23-page guide][retroarch-edition-6] covers the third-generation Apple TV 4K. Profile v5.8 replaces the global configuration and trims Favorites and History to ten entries each. Use a trusted LAN. WebDAV uses unencrypted HTTP without a password.

  **Back up first.** If a game is open, copy any needed `.state.auto` file, save in a spare slot and choose **Close Content**. Select **Save Current Configuration**. [Compare two off-device backups][retroarch-backup], including hidden files and saves.

  Disable **Save Configuration on Quit**. [Replace `/config/retroarch.cfg`][retroarch-install] and compare the downloaded copy with the supplied profile. If the installer reports **Upload not confirmed**, keep RetroArch open. Do not rerun it. Compare the active file with `profile.cfg` and [restore `original.cfg`][retroarch-restore] on a mismatch. After verification, force-quit without saving, reopen and check XMB, Metal and a spare save.

- **[RetroArch per-core profiles][retroarch-configs]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-configs<span class="meta-sep"> · </span><span class="edition">v5.8</span></span>

  [Back up your saves][core-backup] and review [inherited settings][core-settings]. The [21-page guide][core-guide] covers seven cores. [Test one profile][core-install] at a time. Merge changes into existing files. For shared options, copy only the `.cfg` file. Keep `FinalBurn Neo.opt` for reference only.

  [Sega CD per-game memory and Nintendo 64 Rumble Pak settings][core-saves] can hide saves. Stop before writing if a save disappears.

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]** <span class="card-meta"><span class="meta-sep">· </span>pc-to-tv-game-streaming-1440p<span class="meta-sep"> · </span><span class="edition">Rev 23</span></span>

  [Test 2560 × 1440 SDR at 60 fps][stream-guide] from CachyOS to Apple TV 4K. Run the [host checks][stream-checks]. The `ry-install` firewall can block discovery. Accept only pairing requests you initiated. Start at 40 Mbit/s. Repeat the same three-minute scene and check decoder resolution and frame rate. The TV’s 4K HDMI signal alone cannot confirm 1440p streaming. Page 20 uses hypothetical data.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>vox-populi-linux-guide<span class="meta-sep"> · </span><span class="edition">22 Dec 2026</span></span>

  For [Vox Populi 5.5.1][vox-guide], use the Windows build under Proton with both expansions and the DLC on page 8. Back up saves. Finish 5.4 campaigns before moving to 5.5. For a standard install, [check the files][vox-check] and load through **MODS → NEXT**. For modpacks, skip the check and use the main menu.

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>zero-hour-reforged-linux-guide<span class="meta-sep"> · </span><span class="edition">Rev 59</span></span>

  Use licensed *Generals* and *Zero Hour* data. Open the [25-page guide][zero-guide] at page 16 for v6.0.1 or pages 3–7 for v4.5.2. [Verify the Linux download][zero-verify]. Close the game and [back up the profile][zero-backup] outside the build tree. Keep `SHA256SUMS` and, on v6, `HotkeyProfiles/`. Multiplayer requires matching versions.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]** <span class="card-meta"><span class="meta-sep">· </span>ry-crostini<span class="meta-sep"> · </span><span class="edition">9.0.1</span></span>

  Back up Linux outside the ChromeOS container. The installer targets ARM64 Debian 12 or 13 on devices such as the IdeaPad Duet 5 (13Q7C6). Allow 5 GiB free on `/` for steps 1–2 or 2 GiB to [resume][crostini-migration] at steps 3–10. After setup, save your work, restart Linux and [run `--verify`][crostini-verify] as your regular user.

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]** <span class="card-meta"><span class="meta-sep">· </span>kenwood-ddx57-firmware-update-guide<span class="meta-sep"> · </span><span class="edition">1.3.0</span></span>

  **DDX5707S and DDX57S only.** After any update attempt, go to page 8 of the [10-page guide][kenwood-guide]. Otherwise, park safely outdoors, confirm the region and [match APP and MCU][kenwood-match] on page 2. Check the APP limit, then row A before row B. Read page 7. Use only [Kenwood’s instructions and files][kenwood-official]. Wait if the portal is offline or the match is uncertain.

## Reading and collecting

Open the PDFs in a local reader to use bookmarks and internal links.

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]** <span class="card-meta"><span class="meta-sep">· </span>reading-collecting-horror-rome-comics<span class="meta-sep"> · </span><span class="edition">Rev 18.1</span></span>

  The [135-page catalog][reading-18] covers 288 entries under 264 title headings. Start on page 5 for horror or 87 for Rome. Compare hardcover prices on pages 84 and 114, binding and trim schematics on pages 117–118 and nine completed sales on page 124. Evidence grades reflect edition identification rather than condition or market value. The title and creator indexes start on pages 128 and 132. [Verify the catalog][reading-verify].

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** <span class="card-meta"><span class="meta-sep">· </span>print-plan-and-collectors-guide<span class="meta-sep"> · </span><span class="edition">Rev 9</span></span>

  For one 120-page color book, compare [seven print charges][print-rates] and three hypothetical quotes on pages 4–5 of the [44-page guide][print-guide]. [Recalculate the Wire-O break-even price][print-breakeven] and [confirm bleed, grain and binding][print-prepress]. Look up 67 comics by ID on page 12 or by title on pages 30–44. [Verify the print guide][print-verify].

## <a id="engineering-conventions"></a>Version and file checks

The 23 projects, [ISO builder fork][cachyos-live-iso-fork], [profile][ryanmusante-profile] and index account for **26 public repositories**. The BIOS, comics, joystick, keyboards and tuning editions carry December 29 dates.

- **Confirm the revision.** Match `git rev-parse HEAD` to the commit in the file link. Check `git status --porcelain=v1` for changes. Download ZIPs from that commit. Check the license before redistribution.
- **Verify PDFs.** The 19 PDFs total **852 pages**. Keep each project in its own folder. Project READMEs list 15 checksums. See table 03 on page 12 of the [tuning book][tuning-audit] for the three `README.pdf` digests.
- **KVM checksum.** Running `sha256sum cachyos-kvm-configuration.pdf` on the [guide at `7ddbe833`][kvm-guide] returned `4d9cbc9a8fd03eabed4e17f9ad6501b174ea79463185b9e1e449c77bfa5f330f`.
- **Check the scope.** `fish --no-execute path/to/script.fish` checks syntax. On tagged guides, a PDF/UA-1 validator checks [machine-verifiable requirements][verapdf-validation]; review reading order, alternative text and links separately. On PDF/X-4 deliverables (`GRACoL2006_Coated1v2` on `cachyos-tuning-audit`; `Coated FOGRA39` with 0.125 in bleed on `mechanical-keyboards-and-accessories`), inspect CMYK output intents, separations and bleed in the printer proof.
- **Protect private data.** Check reports, logs and JSON exports for identifying details before sharing.

[Back to top](#ryan-musante--systems-engineering) <span>·</span> [Website](https://ryanmusante.github.io/) <span>·</span> [GitHub profile](https://github.com/ryanmusante) <span>·</span> [All repositories](https://github.com/ryanmusante?tab=repositories) <span>·</span> [Index source](https://github.com/ryanmusante/ryanmusante.github.io) <span>·</span> [ORCID](https://orcid.org/0009-0005-6764-258X) <span>·</span> [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[beelink-support]: https://www.bee-link.com/pages/contact-us
[bios-book]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/b371e772a89245dfcc54bef5e1958848ed281415/README.md
[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#interpret-the-linux-checks
[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/GTR9Pro_BIOS_Settings.pdf
[bios-machine]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#match-the-machine-first
[bios-verify]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#verify-the-pdf
[blush-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/PBTfans_Blush_Buying_Guide.pdf
[blush-verify]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/README.md#verify-the-download
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-live-iso-fork]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[core-backup]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#1-back-up
[core-guide]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/retroarch-configs-v5.8.pdf
[core-install]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#install-one-profile
[core-saves]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#troubleshooting
[core-settings]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#settings-the-profiles-inherit
[crostini-migration]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#existing-installations
[crostini-verify]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#verification
[dashboard-baseline]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/README.md#profile-baseline
[dashboard-script]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[install-guide]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.pdf
[install-interrupted]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#interrupted-runs
[install-packages]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#packages
[install-release]: https://github.com/ryanmusante/ry-install/releases/tag/ry-install
[install-requirements]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#requirements
[install-script]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#build-the-iso
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#source-revisions
[iso-test]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#test-in-a-vm
[iso-upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-proton]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#proton-and-cachyos
[joystick-setup]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#check-a-game
[joystick-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#runtime-trace
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kenwood-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/ddx57-firmware-update-guide.pdf
[kenwood-match]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair
[kenwood-official]: https://www.kenwood.com/cs/ce/mm/firmware/2020/2020e3/eng.html
[keyboard-guide]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/57f53738242d456a9b50aca621fbf7db4d071799/Mechanical_Keyboards_and_Field_Guide.pdf
[keyboard-verify]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/57f53738242d456a9b50aca621fbf7db4d071799/README.md#print-color-and-accessibility-specifications
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-companion]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/README.md#using-the-fish-companion
[kvm-fish]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish
[kvm-guide]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.pdf
[launcher-devices]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#devices-covered
[launcher-requirements]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#commands-and-requirements
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-breakeven]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-break-even-price
[print-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[print-prepress]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#prepress-guardrails-before-approving-a-proof
[print-rates]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges
[print-verify]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#verify-the-download
[reading-18]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/f4d50ed462262b8d84c07c172ea6f13a41301595/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reading-verify]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/f4d50ed462262b8d84c07c172ea6f13a41301595/README.md#verification
[report-compare]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#comparing-runs
[report-guide]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.pdf
[report-summary]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#json-summary
[report-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#usage
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-backup]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#back-up
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-edition-6]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[retroarch-install]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install
[retroarch-restore]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#restore-your-earlier-configuration
[router-guide]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/rt-be92u-ssh-audit.pdf
[router-index]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#check-index
[router-listeners]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-listener-check
[router-snapshot]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-ssh-snapshot
[router-verify]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#verify-the-pdf
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[ryanmusante-profile]: https://github.com/ryanmusante/ryanmusante
[sdboot-regeneration]: https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/de9c1e4b59dd8671e1d61b5b9e1fd07aa684ed19/systemd-boot-manager/sdboot-manage#L382-L389
[stream-checks]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks
[stream-guide]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/Steam_Link_Apple_TV_1440p.pdf
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/CachyOS-Tuning-Audit_Interior.pdf
[tuning-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#contents
[tuning-evidence]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#limits-of-the-evidence
[tuning-hardcover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/CachyOS-Tuning-Audit_Hardcover.pdf
[tuning-platform]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#reference-platform
[tuning-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#print-setup
[tuning-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/CHANGELOG.md#73120rev16---2026-12-29
[tuning-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#verify-the-pdfs
[verapdf-validation]: https://docs.verapdf.org/validation/
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md#checks
[verify-guide]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.pdf
[verify-script]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish
[vox-check]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/README.md#check-an-installation
[vox-guide]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-benchmark]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#curated-18-router-multi-brand-benchmark
[wifi-cachyos]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#field-notes-for-cachyos
[wifi-guide]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/wifi-expansion-report-v1.13.pdf
[wifi-trial]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#run-a-reversible-trial
[wifi-us-model]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#check-the-us-model-before-ordering
[wifi-verify]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#verify-the-document
[zero-backup]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/README.md#back-up-and-restore-a-profile
[zero-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/Zero_Hour_Reforged_Guide.pdf
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
[zero-verify]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/README.md#check-a-linux-download
