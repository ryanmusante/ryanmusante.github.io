# Ryan Musante · Systems Engineering

**Draft 2.0.4** <span>·</span> 2026-12-28 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>Browse **23 projects** by task. Titles open live repositories. Links in each description lead to the reviewed files and supporting sources. [Check versions and downloads](#version-and-file-checks) before you start.

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#networking)
4. [Keyboards & input](#keyboards-and-input)
5. [Games & devices](#games-and-other-devices)
6. [Reading & collecting](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

This CachyOS profile targets the Beelink GTR9 Pro v2.2. The [reference workstation][tuning-platform] has a Ryzen AI Max+ 395, Radeon 8060S graphics and 128 GB of memory. Keep the installer, verifier and ISO kit at **7.312.0**. Both scripts require Fish 3.6 or later with `regex-easyesc` enabled. Check [both script digests][iso-sources]. Run `sudo -v` first, then start each script as your regular user.

- **[ry-install]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">7.312.0</span></span>

  Use the [7.312.0 installer][install-script]. At review, the [release description][install-release] linked the correct `ry-install-main.zip`, but GitHub’s automatic **Source code** ZIP contained 7.154.1. Review the [requirements][install-requirements] and [package removals][install-packages]. This unattended upgrade changes firewall rules, disables IPv6 at boot and configures `US` as the Wi-Fi country. Confirm that these settings suit your location and network. Test a full backup first.

  Use a UTF-8 locale and systemd-boot with the EFI system partition at `/boot`. XBOOTLDR and roots on Btrfs subvolumes, ZFS, device mapper or md RAID are unsupported. Preflight requires 2 GiB free on `/` and 200 MiB on a separate `/boot`. On a default CachyOS KDE system, budget about 2 GiB for cached downloads and 7.5 GiB for installed packages.

  Close other package managers. Back up `/boot/loader/entries/` elsewhere. With the installer’s `REMOVE_EXISTING=yes` setting, entry regeneration during installation or a kernel update can [delete every `*.conf` entry][sdboot-regeneration]. Restore custom and dual-boot entries separately after regeneration.

  <strong class="stop">Do not reboot</strong> after a failed boot-file write or restore, `FAIL-BOOT-CRITICAL`, exit `4` or an [interrupted package or boot step][install-interrupted], even without a warning. Follow the [19-page installer and recovery guide][install-guide]. After a boot-critical failure, fix the cause and rerun the same operation successfully. Verify the root UUID, kernel and initramfs in the regenerated entries.

- **[ry-verify]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">7.312.0</span></span>

  After rebooting, run `sudo -v` as your regular user, then use `--verify` for [the full audit][verify-checks]. It checks the 18 managed files byte for byte where possible, then reviews boot settings, packages, services and runtime state. Review warnings and skipped checks even on success. The silent `--check` tests a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive, for example if sudo credentials expired. See the [10-page verifier guide][verify-guide].

- **[Post-boot log analysis][gtr9-postboot-log-analysis]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-postboot-log-analysis<span class="meta-sep"> · </span><span class="edition">7.42.0</span></span>

  Run `sudo cachyos-bugreport.sh` in a fresh private folder and decline the upload. As your regular user, give the [report builder][report-usage] a bug report (`--bugreport PATH`) and a full `ry-verify` JSONL log (`--verify PATH`) from the same boot. The installer log (`--install PATH`) is optional. Use new paths for the PDF (`--out PATH`) and [JSON summary][report-summary] (`--json PATH`) to keep the earlier summary for [comparison][report-compare] with `--compare PATH`. The PDF embeds raw logs by default. Use `--no-attach` and check both outputs for private data. See the [19-page report guide][report-guide].

- **[ry-dashboard]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">1.9.0</span></span>

  Monitor CPU scaling, GPU clocks, networking, NVMe storage, systemd units and temperatures against the [7.312.0 baseline][dashboard-baseline]. Use Bash 5 or later and a terminal with an alternate screen, at least 60 columns and 20 rows. The pinned script lacks execute permission. Make a reviewed copy executable and launch it directly without `sudo`. Record CSV with `--log` or add `--json` for JSONL. On Strix Halo, `gpu_power` records package power. When available, `therm_tdp` records the power limit.

## Builds and reference guides

Match the board and firmware before changing settings. For recovery work, keep a verified copy of the installation media and test a restore while the working system is still available.

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-pro-bios-reference<span class="meta-sep"> · </span><span class="edition">1.14.0</span></span>

  The [100-page reference][bios-guide] catalogs 918 settings from `GTRPRPI1001C`. Page 54 distinguishes the v2.2 Realtek board from the earlier Intel board. Compare saved settings with the [Linux checks][bios-checks] on pages 98–99. The Ethernet controller alone cannot confirm firmware compatibility. Confirm any update path with [Beelink support][beelink-support]. [Verify the reference PDF][bios-verify].

- **[CachyOS tuning audit][cachyos-tuning-audit]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-tuning-audit<span class="meta-sep"> · </span><span class="edition">7.312.0+rev.12.3</span></span>

  The [208-page book][tuning-audit] traces 18 managed files. Page 155 records 327 passes on one workstation. The logs predate the pinned commits and omit script hashes. The [contents][tuning-contents] cover frame pacing, recovery and isolated testing. [The platform update][tuning-release] cites [UEFI guide 1.13.0][bios-book]. Before printing, [verify both files][tuning-verify] and check the [hardcover spread][tuning-hardcover] against your order template and the [print specifications][tuning-print].

  For boot repair, follow pages 5 and 17 of the [installer guide][install-guide]. Avoid the example on page 181 of the book. It can remove an active package lock and skip a needed kernel reinstall. Leave the lock in place unless you have confirmed it is stale.

- **[CachyOS ISO kit][cachyos-gtr9-iso]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-gtr9-iso<span class="meta-sep"> · </span><span class="edition">7.312.0</span></span>

  Stage the [pinned scripts][iso-sources] on a configured GTR9 Pro in a path without spaces. Setup fetches the [upstream ISO builder][iso-upstream]. The [fork][cachyos-live-iso-fork] mirrors that revision. The `--dry-run` preview skips full host verification and cloning. It produces no payload manifest. Follow the [kit’s build instructions][iso-build] in isolation because the builder can patch `/usr/bin/mkarchiso`. Verify the image digest. Test in a disposable, networked UEFI virtual machine using systemd-boot, a FAT32 EFI system partition mounted directly at `/boot` and a plain ext4 root. Calamares downloads packages and applies the profile automatically.

- **[CachyOS KVM configuration][cachyos-kvm-configuration]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-kvm-configuration<span class="meta-sep"> · </span><span class="edition">7.3.0</span></span>

  For offline script review, use standard CachyOS media after checking its signature and digest. Follow the [33-page guide][kvm-guide] to stage both checkouts and the [Fish companion][kvm-fish] with its [self-test and step index][kvm-companion]. Shut down, remove the guest network adapter and verify isolation before and after boot. Shut down again and disable autostart. Save the cold backup with `SHA256SUMS`, the disk image, domain XML, UEFI variables and firmware checksum record. Keep a separate copy of the manifest and the matching signed `edk2-ovmf` package. Test an offline restore as a new guest with the original off. Hardware checks still need the workstation.

## <a id="network"></a>Networking

Both guides use the **ASUS RT-BE92U** with stock Asuswrt. Record the firmware and WAN port assignment. Before planned maintenance on a trusted router, keep an encrypted settings export and back up USB storage separately.

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-ssh-audit<span class="meta-sep"> · </span><span class="edition">1.9.1</span></span>

  Start in the local web interface. The [15-page runbook][router-guide] has [20 graded checks][router-index] and four informational items. Stop on unexplained sign-ins, keys or restarts and preserve the logs. Use the optional [SSH snapshot][router-snapshot] and [listener check][router-listeners] only if C-01 and C-02 pass and LAN-only SSH key access already works. Use `UNKNOWN` for unconfirmed grades. For informational items, record the observation or the collection limit. A local audit cannot rule out compromise. [Verify the runbook][router-verify].

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-wifi-expansion-report<span class="meta-sep"> · </span><span class="edition">1.13.0</span></span>

  For one workstation, test Ethernet first. For wider coverage, the [20-page report][wifi-guide] compares wired AiMesh, coax and wireless backhaul. The RT-BE92U has one 10 Gb/s WAN/LAN port. Check its assignment before planning a link. Review the [18-model comparison][wifi-benchmark], [US model notes][wifi-us-model] and [CachyOS checks][wifi-cachyos], then [run a reversible trial][wifi-trial]. [Verify the report][wifi-verify].

## <a id="input-and-audio"></a>Keyboards and input

Check the exact keyboard layout and switch type before ordering parts. For Linux access problems, identify the active cable, receiver or Bluetooth connection before changing permissions.

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]** <span class="card-meta"><span class="meta-sep">· </span>mechanical-keyboards-and-accessories<span class="meta-sep"> · </span><span class="edition">Rev 57</span></span>

  The [123-page guide][keyboard-guide] compares 32 assembled keyboards, 180 accessories and three KBDfans builds. Start with the fit and safety notes on pages 3–22. For the Dry Studio Mecha 65, use the field guide on pages 99–111 and the desk reference on page 104. [Check the download][keyboard-verify].

- **[PBTfans Blush buying guide][pbtfans-blush-buying-guide]** <span class="card-meta"><span class="meta-sep">· </span>pbtfans-blush-buying-guide<span class="meta-sep"> · </span><span class="edition">Rev 5</span></span>

  The [nine-page buying guide][blush-guide] pairs an assembled Evo75 with the Blush Base Kit and compares alternatives including the Bridge75 Plus. Its US example combines December 2026 prices with an estimate based on DHL’s January 2027 fee schedule. Recheck key sizes, stock, duties and delivery terms at checkout. [Verify the buying guide][blush-verify].

- **[Keychron and Lemokey Launcher][keychron-udev]** <span class="card-meta"><span class="meta-sep">· </span>keychron-udev<span class="meta-sep"> · </span><span class="edition">1.8.0</span></span>

  This utility installs a rule that asks systemd to grant the active local user access to [supported USB devices][launcher-devices]. Connect with a USB data cable. If the keyboard has a mode switch, select Cable. Follow the [command guide][launcher-requirements] to run `--self-test` and `--check` before changing the rule. If it matches, run `--verify` as your desktop user. Check browser access separately. Never flash firmware to test permissions.

- **[Proton joystick check][joystick-ignore-check]** <span class="card-meta"><span class="meta-sep">· </span>joystick-ignore-check<span class="meta-sep"> · </span><span class="edition">1.13.0</span></span>

  If a peripheral puts a game into controller mode, [check its Steam settings][joystick-setup] and compare Linux input nodes with SDL2. Use `--appid` for a game other than Deathtrap. Read the [Proton notes][joystick-proton] and save the launch options and controller override. [Capture a runtime trace][joystick-trace], inspect it with `--proton-log`, test in game and restore both settings. The inspector leaves Steam settings unchanged.

## Games and other devices

Use the Apple TV guides for emulation or streaming. The game guides cover Linux installation and save compatibility. For a Chromebook or Kenwood receiver, start with the device model and installed software.

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-appletv4k<span class="meta-sep"> · </span><span class="edition">Edition 6</span></span>

  The [23-page guide][retroarch-edition-6] covers third-generation Apple TV 4K. Profile v5.8 replaces the global configuration and trims Favorites and History to ten entries each. Use a trusted LAN. RetroArch’s tvOS WebDAV service uses unencrypted HTTP without a password. If a game is open, preserve any needed `.state.auto` file, save in a spare in-game slot and choose **Close Content**. Select **Save Current Configuration**. [Make and compare two private off-device backups][retroarch-backup], including hidden files and custom folders.

  Keep RetroArch open. Disable **Save Configuration on Quit** and [replace `/config/retroarch.cfg` over WebDAV][retroarch-install]. Download the file again and compare it with the supplied profile. If the installer reports **Upload not confirmed**, do not rerun it. Compare the active file with the saved `profile.cfg`. On a mismatch, keep the app open and [restore the backup][retroarch-restore]. After a verified installation, force-quit without saving, reopen and check XMB and Metal.

- **[RetroArch per-core profiles][retroarch-configs]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-configs<span class="meta-sep"> · </span><span class="edition">v5.8</span></span>

  The [21-page guide][core-guide] covers seven emulator cores. Follow the [per-core backup steps][core-backup]. Preserve automatic states before closing the game, then save the configuration and back up files off-device. Review [inherited settings][core-settings] and check [Sega CD and Nintendo 64 save risks][core-saves] before installing. [Test one profile][core-install] at a time. Merge changes into existing files. Keep filenames exact. For shared options, copy only the `.cfg` file. Use `.opt` files only for per-core options. `FinalBurn Neo.opt` is for reference only. If a save disappears, stop before writing anything.

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]** <span class="card-meta"><span class="meta-sep">· </span>pc-to-tv-game-streaming-1440p<span class="meta-sep"> · </span><span class="edition">Rev 23</span></span>

  The [20-page streaming guide][stream-guide] lays out a 2560 × 1440 SDR trial at 60 fps from CachyOS to Apple TV 4K. The `ry-install` firewall can block discovery. Confirm pairing only when you requested it. Start with a 40 Mbit/s cap. Run the [host input checks][stream-checks] and record decoder dimensions and frame delivery. The sample measurements on page 20 are hypothetical. A 4K HDMI signal on the Sony BRAVIA alone cannot confirm stream resolution.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>vox-populi-linux-guide<span class="meta-sep"> · </span><span class="edition">22 Dec 2026</span></span>

  The [25-page Linux guide][vox-guide] covers Vox Populi 5.5.1 under Proton. Back up profiles and saves. The 5.4 and 5.5 save formats differ. Finish an existing campaign on a compatible version. For a standard installation, [check the files][vox-check] and load saves through **MODS → NEXT**. For a modpack, skip that check and use the main menu (pages 17–18).

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>zero-hour-reforged-linux-guide<span class="meta-sep"> · </span><span class="edition">Rev 59</span></span>

  Use licensed *Generals* and *Zero Hour* game data. The [25-page guide][zero-guide] separates the illustrated v4.5.2 walkthrough from the v6.0.1 update. Close the game and [back up your profile][zero-backup], including `HotkeyProfiles/` on v6. Keep the whole backup with `SHA256SUMS` outside the build tree. Match versions for multiplayer. Clients on v6.0.0 and v6.0.1 cannot play together.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]** <span class="card-meta"><span class="meta-sep">· </span>ry-crostini<span class="meta-sep"> · </span><span class="edition">9.0.1</span></span>

  This installer targets ARM64 Debian 12 or 13 containers on ChromeOS. The reference device is the IdeaPad Duet 5 Chromebook 13Q7C6. Back up the container externally. A fresh start needs 5 GiB free on `/`, preferably 10 GiB. [Review existing installations][crostini-migration] before resuming. Save your work, shut down Linux and reopen Terminal. [Run `--verify`][crostini-verify] as your regular user and review warnings even on success.

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]** <span class="card-meta"><span class="meta-sep">· </span>kenwood-ddx57-firmware-update-guide<span class="meta-sep"> · </span><span class="edition">1.3.0</span></span>

  The [10-page firmware guide][kenwood-guide] covers **DDX5707S** and **DDX57S** only. If you have already attempted an update, go straight to page 8. Otherwise, park safely outdoors. Confirm the sales region and [match the installed pair][kenwood-match] on page 2. Check the APP limit first, then the exact MCU match in row A before considering row B. Read the precautions on page 7. Get files and instructions only from [Kenwood][kenwood-official]. Wait if the portal is offline or the match is uncertain.

## Reading and collecting

Identify the edition before comparing prices. The reading guide groups titles and contributors. The print guide compares production costs and tracks individual crowdfunding records. Open the PDFs locally for bookmarks and internal links.

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]** <span class="card-meta"><span class="meta-sep">· </span>reading-collecting-horror-rome-comics<span class="meta-sep"> · </span><span class="edition">Rev 18</span></span>

  The [122-page catalog][reading-18] groups 323 entries under 296 titles. Start at page 5 for horror or page 79 for ancient Rome. The title index begins on page 116 and the contributor index on page 119. Distinguish recorded sales from asking prices and preorders before valuing an edition. [Verify the catalog][reading-verify].

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** <span class="card-meta"><span class="meta-sep">· </span>print-plan-and-collectors-guide<span class="meta-sep"> · </span><span class="edition">Rev 9</span></span>

  The [44-page print guide][print-guide] lists [seven print charges][print-rates] on page 4 for a single copy with a 120-page color interior. Page 5 compares three hypothetical quotes including delivery. Recalculate the [Wire-O break-even price][print-breakeven] with current quotes. Confirm [bleed, grain direction and binding][print-prepress] with the printer. Page 12 lists 67 collector records by ID. [Verify the print guide][print-verify].

## <a id="engineering-conventions"></a>Version and file checks

This index, the [profile overview][ryanmusante-profile] and the [ISO builder fork][cachyos-live-iso-fork] complete the **26 public repositories** reviewed on December 28, 2026. A repository’s default branch can change after review.

- **Confirm the revision.** Before editing or changing permissions, match `git rev-parse HEAD` to the reviewed commit and check `git status --porcelain=v1` for local changes. For a ZIP, download from that commit and verify any published digests. Read the license before redistributing files.
- **Verify the file.** The 16 standalone PDFs span 799 pages. Three `README.pdf` guides add 48 pages, for 847 in total. Save each guide in its own project folder. Project READMEs give SHA-256 digests for 15 PDFs. Page 12 of the [tuning book][tuning-audit] gives the three `README.pdf` digests. The KVM README gives no PDF digest. If a preview is blank or slow, download the full file and open it locally.
- **Check the scope of each test.** `fish --no-execute path/to/script.fish` checks syntax. A self-test checks only the cases the tool implements. A PDF/UA validator checks [machine-verifiable requirements][verapdf-validation]. Review reading order, alternative text and links separately.
- **Protect private data.** Review report pages, attachments and JSON exports for serial numbers, network addresses and private paths before sharing.

[Back to top](#ryan-musante--systems-engineering) <span>·</span> [Website](https://ryanmusante.github.io/) <span>·</span> [GitHub profile](https://github.com/ryanmusante) <span>·</span> [All repositories](https://github.com/ryanmusante?tab=repositories) <span>·</span> [Index source](https://github.com/ryanmusante/ryanmusante.github.io) <span>·</span> [ORCID](https://orcid.org/0009-0005-6764-258X) <span>·</span> [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[beelink-support]: https://www.bee-link.com/pages/contact-us
[bios-book]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/b371e772a89245dfcc54bef5e1958848ed281415/README.md
[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d8aed5cf553e49c7b742979f107043b0f0a1e875/README.md#interpret-the-linux-checks
[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d8aed5cf553e49c7b742979f107043b0f0a1e875/GTR9Pro_BIOS_Settings.pdf
[bios-verify]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d8aed5cf553e49c7b742979f107043b0f0a1e875/README.md#verify-the-pdf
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
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[install-script]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish
[install-release]: https://github.com/ryanmusante/ry-install/releases/tag/ry-install
[install-guide]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.pdf
[install-requirements]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#requirements
[install-interrupted]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#interrupted-runs
[install-packages]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#packages
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#build-the-iso
[iso-upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#source-revisions
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-proton]: https://github.com/ryanmusante/joystick-ignore-check/blob/47702852b1bcd48c1777eabd65fd3338a0cd7ce0/README.md#proton-and-cachyos
[joystick-setup]: https://github.com/ryanmusante/joystick-ignore-check/blob/47702852b1bcd48c1777eabd65fd3338a0cd7ce0/README.md#check-a-game
[joystick-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/47702852b1bcd48c1777eabd65fd3338a0cd7ce0/README.md#runtime-trace
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kenwood-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/ddx57-firmware-update-guide.pdf
[kenwood-match]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair
[kenwood-official]: https://www.kenwood.com/cs/ce/mm/firmware/2020/2020e3/eng.html
[keyboard-guide]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/Mechanical_Keyboards_and_Field_Guide.pdf
[keyboard-verify]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/README.md#verify-the-download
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
[reading-18]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/7d8056d9122dfe992be681246ba950dd2b92b616/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reading-verify]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/7d8056d9122dfe992be681246ba950dd2b92b616/README.md#verification
[report-compare]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#comparing-runs
[report-summary]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#json-summary
[report-guide]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.pdf
[report-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#usage
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-backup]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#back-up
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
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/CachyOS-Tuning-Audit_Interior.pdf
[tuning-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#contents
[tuning-hardcover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/CachyOS-Tuning-Audit_Hardcover.pdf
[tuning-platform]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#reference-platform
[tuning-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#print-setup
[tuning-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/CHANGELOG.md#73120rev123---2026-12-27
[tuning-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#verify-the-pdfs
[verapdf-validation]: https://docs.verapdf.org/validation/
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md#checks
[verify-guide]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.pdf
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
