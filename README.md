# Ryan Musante <span class="title-separator">·</span> <span class="discipline">Systems Engineering</span>

**Index 2.4.1** <span>·</span> 2027-01-02 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>**25 projects** · Titles open repositories. Files link to reviewed commits. [Check versions](#version-and-file-checks).

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#networking)
4. [Keyboards & input](#keyboards-and-input)
5. [Games & devices](#games-and-other-devices)
6. [Reading & collecting](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

[Identify your board][bios-machine]. The [reference GTR9 Pro v2.2][tuning-platform] has an <span class="platform">AMD Ryzen AI Max+ 395, Radeon 8060S and 128 GB of memory</span>. Match the verifier to the installed profile.

**Standalone install** · Use [ry-install][install-script] and [ry-verify][verify-script] at **7.313.0**. The ISO kit and offline KVM review use the [7.312.0 pair][iso-sources].

- <a id="ry-install"></a>**[ry-install]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">7.313.0</span></span>

  The [unattended installer][install-script] upgrades CachyOS and manages 18 files. It targets [nine packages][install-packages] for removal but keeps any required by others. It can remove unused dependencies and configuration files. It disables IPv6, suspend and hibernation and requests the `US` Wi-Fi region.

  **Protect access.** Keep a local console ready. Save the live firewall rules and [plan remote access][install-ssh]. The firewall blocks new inbound SSH connections and can replace VPN and container rules.

  **Test a full backup.** The installer attempts to back up only four boot files and `/etc/fstab`. It can overwrite them even if copying fails. Save `/boot/loader/entries/` separately. With [`REMOVE_EXISTING=yes`][install-boot], installation and kernel upgrades can [delete every `*.conf` entry][sdboot-regeneration].

  [Check requirements][install-requirements]. Use `[multilib]`, systemd 250+, systemd-boot with BLS entries, UTF-8 and Fish 3.6+ with `regex-easyesc` enabled. Mount the EFI system partition at `/boot` or link `/boot` to it. Keep a separate image and entry for a kernel other than `linux-cachyos-eac`. UKI-only boot, XBOOTLDR and roots on Btrfs subvolumes, ZFS, device mapper or md RAID are unsupported.

  Preflight needs 2 GiB free on `/` and 200 MiB on a separate `/boot`. On stock CachyOS KDE, allow about 2 GiB for downloads and 7.5 GiB for packages, plus updates. Disable idle suspend and close other package managers. Run `sudo -v` before launching either script as your regular user.

  <strong class="stop">Do not reboot</strong> after exit `4`, `FAIL-BOOT-CRITICAL`, a failed boot-file write or restore, or an [interrupted package or boot step][install-interrupted]. Follow the [recovery guide][install-guide] on pages 5–6 and 17. Wait for builds to finish. Repair interrupted hooks and package scriptlets, retry the failed step and confirm success. Check the root UUID, kernel and initramfs. Restore custom and dual-boot entries and complete the checklist on page 20.

- <a id="ry-verify"></a>**[ry-verify]** <span class="card-meta"><span class="meta-sep">· </span><span class="edition">7.313.0</span></span>

  After a successful install and reboot, run `sudo -v`, then the [verifier][verify-script] with `--verify` as your regular user. It [checks all 18 files and runtime state][verify-checks]. Exit `0` can include warnings. Read startup messages and both phase summaries. Check for skipped tests. [Revised comments][verify-changes] can trigger a `MISMATCH` in `MangoHud.conf`. Compare the files first.

  The silent `--check` tests a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive. [Verification and drift guide][verify-guide].

- <a id="gtr9-postboot-log-analysis"></a>**[Post-boot log analysis][gtr9-postboot-log-analysis]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-postboot-log-analysis<span class="meta-sep"> · </span><span class="edition">7.43.0</span></span>

  Run `sudo cachyos-bugreport.sh` in a private folder and decline upload. Start `ry-verify.fish` with `--verify` within five minutes of capture on the [same boot][report-pairing]. As your regular user, give the [report builder][report-script] the [bug report and full JSONL log][report-usage]. The installer log is optional.

  **The PDF embeds unmasked logs by default.** Use `--no-attach` to omit them. Give `--out` and the [`--json` summary][report-summary] distinct, unused paths. [Compare runs][report-compare] with `--compare` and the earlier JSON. Inspect suggested commands before use and review all output before sharing. [Post-boot guide][report-guide].

- <a id="ry-dashboard"></a>**[System dashboard][ry-dashboard]** <span class="card-meta"><span class="meta-sep">· </span>ry-dashboard<span class="meta-sep"> · </span><span class="edition">1.9.0</span></span>

  Monitor clocks, temperatures and services. The [dashboard][dashboard-script] reports 1.9.0. Its [unreleased changes][dashboard-changes] track the [7.313.0 profile][dashboard-baseline]. Confirm with `--help`. Use Bash 5+ as a regular user in an alternate-screen terminal of at least 60 × 20 characters.

  Record CSV with `--log` or JSONL with `--log --json`. On Strix Halo, `gpu_power` measures the whole package. Without `power1_cap`, `therm_tdp` is blank in CSV and `null` in JSON. [Check a capture][dashboard-capture].

- <a id="ry-benchmark"></a>**[Linux benchmarks][ry-benchmark]** <span class="card-meta"><span class="meta-sep">· </span>ry-benchmark<span class="meta-sep"> · </span><span class="edition">2.0</span></span>

  Keep the [project files][benchmark-files] together. Use Python 3.12 or later. [Check your system][benchmark-start] as a regular user with `python3 -IB ry-benchmark.py doctor`.

  Run [local tests or installed Phoronix profiles][benchmark-workloads], or import `composite.xml`. The `quick` preset measures CPU throughput, memory bandwidth and timer latency. It requires a C11 compiler. Other options include fio, vkmark, cyclictest and perf.

  [Test one change][benchmark-pairs]. The default plan includes three A/B pairs, three B/A pairs and two A/A controls. Apply each setting yourself, then confirm it with `--as`. Export offline HTML, CSV or JSON.

  **Recorded CPU study.** Replay [24 runs][benchmark-data] with `compare --example`. In a Debian container on an Intel Xeon, giving two DEFLATE workers two logical CPUs instead of one increased throughput by a median [62.74 MiB/s][benchmark-chart]. The largest difference in six A/A controls was 2.59 MiB/s.

  **[GTR9 Pro monitoring][benchmark-gtr9].** Pair a completed verifier log from the same boot (`--verify`) with a live dashboard log (`--dashboard`). [Telemetry still needs hardware testing][benchmark-tests].

  **[MangoHud frame pacing][benchmark-frames].** Set `log_interval=0`. Pass raw CSVs to `frames` in capture order (`--ab` or `--ba`). In the synthetic demo, p99 frame time falls by a median 2.50 ms, yet every run has three 48 ms stalls. [Replay C07][tuning-frame].

## Builds and reference guides

Check the firmware first. Use the ISO kit for a networked test installation or the KVM guide for offline script review.

- <a id="gtr9-pro-bios-reference"></a>**[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-pro-bios-reference<span class="meta-sep"> · </span><span class="edition">1.14.6</span></span>

  Disconnect update media before [identifying the board and BIOS][bios-machine]. Some updates start automatically. The [100-page guide][bios-guide] lists 918 settings in `GTRPRPI1001C` and marks 900 standard defaults. Page 54 distinguishes Intel and Realtek boards. The 85 W limits apply to the tuning profile. Leave SPL and PPT on Auto unless [Beelink][beelink-support] validates an override. Confirm firmware compatibility. [Check Linux values][bios-checks] on pages 98–99.

- <a id="cachyos-tuning-audit"></a>**[CachyOS tuning audit][cachyos-tuning-audit]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-tuning-audit<span class="meta-sep"> · </span><span class="edition">7.313.0+rev.25</span></span>

  The [208-page book][tuning-audit] covers the 7.313.0 scripts, analyzer 7.43.0 and [UEFI guide 1.14.6][bios-book]. The [23 December results][tuning-evidence] predate these builds. Start with 14 cases on page 7, [browse by topic][tuning-contents] or review [52 proposed tests][tuning-field].

  **For boot problems**, start on page 189. During recovery, stop on duplicate UUIDs, read errors or a package lock (page 181). Complete the checklist on page 208 before rebooting. After login, save and [check a fresh verifier log][tuning-verifier].

  The corrected interior still carries [Revision 25][tuning-release]. Check [Cover 16][tuning-hardcover] against the [print specifications][tuning-print]. The digital proof reached 240% ink coverage with `GRACoL2006_Coated1v2`. Recheck after conversion.

- <a id="cachyos-gtr9-iso"></a>**[CachyOS ISO kit][cachyos-gtr9-iso]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-gtr9-iso<span class="meta-sep"> · </span><span class="edition">7.312.0</span></span>

  On a rebooted GTR9 Pro running 7.312.0, stage the [matching scripts][iso-sources] in separate checkouts with space-free paths. As the desktop user, run `sudo -v` before `setup.fish`. Setup stages [17 static files][iso-profile] and fetches the [upstream builder][iso-upstream], also in the [fork][cachyos-live-iso-fork]. Installation generates `/etc/kernel/cmdline` from the target root UUID. A dry run skips full verification.

  [Build in isolation][iso-build] because the builder can patch `/usr/bin/mkarchiso`. [Test in a disposable UEFI VM][iso-test] with QEMU user networking, systemd-boot, a FAT32 EFI partition mounted directly at `/boot` and an ext4 root. Calamares applies the profile automatically.

- <a id="cachyos-kvm-configuration"></a>**[CachyOS KVM configuration][cachyos-kvm-configuration]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-kvm-configuration<span class="meta-sep"> · </span><span class="edition">7.3.0</span></span>

  Verify the signature on the standard CachyOS installation image. Follow the [33-page guide][kvm-guide] to stage the [7.312.0 pair][iso-sources] for offline review. Keep the [Fish companion][kvm-fish] outside both checkouts. [Run its self-test][kvm-companion]. Power off, remove the guest network adapter and confirm isolation before and after boot.

  With the guest off and autostart disabled, back up the disk image, domain XML and UEFI variables. Retain the full backup set and the matching signed `edk2-ovmf` package. Test an offline restore with the original guest off.

## <a id="network"></a>Networking

On the <strong class="platform">ASUS RT-BE92U</strong> with stock Asuswrt, record the firmware and WAN port. Before maintenance on a trusted router, encrypt the settings backup and copy USB data separately.

- <a id="rt-be92u-ssh-audit"></a>**[RT-BE92U SSH audit][rt-be92u-ssh-audit]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-ssh-audit<span class="meta-sep"> · </span><span class="edition">1.10.0</span></span>

  Start in the router’s local web interface in Wireless Router mode. The [15-page runbook][router-guide] covers Asuswrt 3.0.0.6.102. Do not click **Apply** when inspecting hidden SSH fields. If you find unexplained activity, preserve logs and stop. Review IPv4 and IPv6 controls separately. Use the [SSH snapshot][router-snapshot] and [listener check][router-listeners] only if C-01 and C-02 pass and LAN-only key access already works. Use `UNKNOWN` for inconclusive results among the [20 graded checks][router-index]. Local checks cannot rule out compromise.

- <a id="rt-be92u-wifi-expansion-report"></a>**[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-wifi-expansion-report<span class="meta-sep"> · </span><span class="edition">1.13.1</span></span>

  For one workstation, test Ethernet first. To expand coverage, compare wired AiMesh, MoCA 2.5 coax (checking DOCSIS 3.1 passband overlap) and wireless backhaul in the [20-page report][wifi-guide]. Check whether WAN occupies the only 10 Gb/s port. Review the [18-router comparison][wifi-benchmark] and [US models][wifi-us-model]. [Measure a baseline][wifi-cachyos] and [test one change at a time][wifi-trial].

## <a id="input-and-audio"></a>Keyboards and input

Check layout and switch type before ordering parts. Confirm connection mode before changing permissions.

- <a id="mechanical-keyboards-and-accessories"></a>**[Mechanical keyboards][mechanical-keyboards-and-accessories]** <span class="card-meta"><span class="meta-sep">· </span>mechanical-keyboards-and-accessories<span class="meta-sep"> · </span><span class="edition">Rev 59</span></span>

  Compare 32 keyboards, 143 accessories and three builds in the [115-page field guide][keyboard-guide]. Check safety on page 4 and fit on pages 8–14. The Mecha 65 guide starts on page 90, with a desk card on page 95. Pages 103–104 show untested decorative straps for the K2 HE, Mecha 65 and RK84. Lift the keyboard by its case.

- <a id="pbtfans-blush-buying-guide"></a>**[PBTfans Blush buying guide][pbtfans-blush-buying-guide]** <span class="card-meta"><span class="meta-sep">· </span>pbtfans-blush-buying-guide<span class="meta-sep"> · </span><span class="edition">Rev 6</span></span>

  Use the keycap map on page 2 of the [nine-page guide][blush-guide] to fit a Blush Base Kit to an assembled ANSI Evo75. The US estimate rechecks stock, US tariffs and January 2027 DHL fees on 2 January 2027. Confirm DDP versus DDU terms, live stock and duties before paying, and see page 5 for the CachyOS WebHID `udev` rule and Evo75 VIA setup.

- <a id="keychron-udev"></a>**[Keychron and Lemokey Launcher][keychron-udev]** <span class="card-meta"><span class="meta-sep">· </span>keychron-udev<span class="meta-sep"> · </span><span class="edition">1.8.0</span></span>

  Connect a [supported keyboard][launcher-devices] by USB data cable. Select Cable mode if available. Run [`--self-test` and `--check`][launcher-requirements] separately before changing the rule. If the rule matches, run `--verify` as your desktop user. Open Launcher settings in a native Chromium-based browser to confirm access. Never flash firmware to test permissions.

- <a id="joystick-ignore-check"></a>**[Proton joystick check][joystick-ignore-check]** <span class="card-meta"><span class="meta-sep">· </span>joystick-ignore-check<span class="meta-sep"> · </span><span class="edition">1.13.6</span></span>

  If typing triggers controller prompts, save the launch options, controller override, compatibility tool and logs. Exit Steam and [check settings][joystick-setup]. Use `--appid` for games other than Deathtrap. Match IDs with the gamepad connected. Confirm the [Proton build][joystick-proton]. Save each [trace][joystick-trace] and check its timestamp and `SteamGameId`. Run `--proton-log` on each file. Compare the final sessions, test in game and restore your settings.

## Games and other devices

Play locally with RetroArch or stream from a PC with Steam Link. For Bluetooth audio, see [Marshall Middleton II](#marshall-middleton-ii).

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- <a id="retroarch-appletv4k"></a>**[RetroArch setup][retroarch-appletv4k]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-appletv4k<span class="meta-sep"> · </span><span class="edition">Edition 6</span></span>

  Both guides cover RetroArch 1.22.2 on Apple TV 4K (3rd generation). Neither was tested on a physical Apple TV. The [23-page setup guide][retroarch-edition-6] covers profile v5.8. It replaces the global configuration, disables Cloud Sync and limits Favorites, History and each game’s numbered states to ten.

  **Back up first.** Let Cloud Sync finish, then switch to manual sync. If a game is open, copy any needed `.state.auto` file, save in a spare slot and choose **Close Content**. Select **Save Current Configuration**. [Compare two private off-device backups][retroarch-backup], including hidden files and saves. Configurations may contain credentials.

  With no game open, disable **Save Configuration on Quit**. Keep RetroArch in the foreground. [Replace `/config/retroarch.cfg`][retroarch-install] via WebDAV on a trusted LAN. WebDAV lacks encryption and password protection. A browser upload creates an ignored duplicate.

  Compare the active file with the source. If the Fish installer reports **Upload not confirmed**, keep RetroArch open. Do not rerun the installer. Compare the active file with `profile.cfg` and [restore `original.cfg`][retroarch-restore] on a mismatch.

  After a match, force-quit without saving. Reopen RetroArch and wait for asset extraction. Check XMB, Metal, directories and save settings. Select **Save Current Configuration** before testing a spare save in a game with no progress to lose.

- <a id="retroarch-configs"></a>**[RetroArch per-core profiles][retroarch-configs]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-configs<span class="meta-sep"> · </span><span class="edition">v5.8</span></span>

  The [21-page guide][core-guide] covers seven cores. [Back up your saves][core-backup] and review [inherited settings][core-settings]. [Test one profile][core-install] at a time. Merge changes into existing files. For shared options, copy only the `.cfg` file. Keep `FinalBurn Neo.opt` for reference only.

  [Sega CD per-game memory and Nintendo 64 Rumble Pak settings][core-saves] can hide saves. Stop before writing if a save disappears.

- <a id="pc-to-tv-game-streaming-1440p"></a><a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]** <span class="card-meta"><span class="meta-sep">· </span>pc-to-tv-game-streaming-1440p<span class="meta-sep"> · </span><span class="edition">Rev 23</span></span>

  [Test 2560 × 1440 SDR at 60 fps][stream-guide] from CachyOS to Apple TV 4K. Run the [host checks][stream-checks]. The `ry-install` firewall can block discovery. Accept only pairing requests you initiated. Set a 40 Mbit/s cap. Run the same three-minute scene twice. Record the received resolution and client frame rate for each run. The TV’s 4K HDMI signal alone cannot confirm 1440p streaming. Page 20 uses hypothetical data.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- <a id="vox-populi-linux-guide"></a>**[Civilization V with Vox Populi][vox-populi-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>vox-populi-linux-guide<span class="meta-sep"> · </span><span class="edition">22 Dec 2026</span></span>

  For [Vox Populi 5.5.1][vox-guide], run the Windows build of Civilization V under Proton with both expansions and the DLC on page 8. Back up saves. Finish 5.4 campaigns before moving to 5.5. For a standard install, [check the files][vox-check] and load through **MODS → NEXT**. For modpacks, skip the check and use the main menu.

- <a id="zero-hour-reforged-linux-guide"></a><a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>zero-hour-reforged-linux-guide<span class="meta-sep"> · </span><span class="edition">Rev 59</span></span>

  Use licensed *Generals* and *Zero Hour* data. Before updating, close the game and [back up the profile][zero-backup], including `HotkeyProfiles/` on v6. Keep the complete backup outside the build tree. For the standalone v6.0.1 download, see page 20 of the [25-page guide][zero-guide]. For source builds, follow pages 3 and 16 for v6.0.1 or 3–7 for v4.5.2. Multiplayer requires matching versions.

### Other devices

- <a id="reconnect-middleton-ii"></a><a id="marshall-middleton-ii"></a>**[Marshall Middleton II][reconnect-middleton-ii]** <span class="card-meta"><span class="meta-sep">· </span>reconnect-middleton-ii<span class="meta-sep"> · </span><span class="edition">2.7.0</span></span>

  Run the [script][middleton-script] as your desktop user on CachyOS with Fish 3.6+. Use `--list` to [confirm the paired address][middleton-setup]. The script defaults to Bluetooth LE Audio with LC3. For Classic audio with the [stock ry-install profile][install-audio], set `MODE=a2dp` in the speaker configuration.

  To [switch to LC3][middleton-switch], see page 3 of the [11-page guide][middleton-guide]. An idle connection can pass the [`--status` check][middleton-commands]. Select the speaker and confirm playback at low volume (page 5). The [optional service][middleton-service] runs once when the user manager starts; repeat the install block to upgrade the hardened unit.

- <a id="ry-crostini"></a>**[ChromeOS Linux on the Duet 5][ry-crostini]** <span class="card-meta"><span class="meta-sep">· </span>ry-crostini<span class="meta-sep"> · </span><span class="edition">9.0.3</span></span>

  The [installer][crostini-script] supports ARM64 Debian 12 or 13 in Crostini or a Baguette VM (ChromeOS M147+). The reference device is a Lenovo IdeaPad Duet 5 (13Q7C6). Back up Linux outside the guest. Aim for 10 GiB free on `/`. Allow at least 5 GiB to start at step 1 or 2, or 2 GiB to resume at steps 3–10. [Checkpoints from 9.0.1–9.0.2][crostini-migration] block automatic resume. Review changes and start at step 1. Save your work, restart Linux and [run `--verify`][crostini-verify] as your regular user.

- <a id="kenwood-ddx57-firmware-update-guide"></a>**[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]** <span class="card-meta"><span class="meta-sep">· </span>kenwood-ddx57-firmware-update-guide<span class="meta-sep"> · </span><span class="edition">1.3.0</span></span>

  **DDX5707S and DDX57S only.** If you already attempted an update, go to page 8 of the [10-page guide][kenwood-guide]. Park safely outdoors, confirm the region and photograph the complete [APP and MCU strings][kenwood-match] (page 2). Skip the update if already current. Check the APP limit, then row A before row B. Read page 7. Use only [Kenwood’s instructions and files][kenwood-official]. Wait if the portal is offline. Ask Kenwood about uncertain matches.

## Reading and collecting

Download the PDFs to use bookmarks and internal links in a local reader.

- <a id="reading-collecting-horror-rome-comics"></a>**[Horror and Rome in Comics][reading-collecting-horror-rome-comics]** <span class="card-meta"><span class="meta-sep">· </span>reading-collecting-horror-rome-comics<span class="meta-sep"> · </span><span class="edition">Rev 18.2</span></span>

  The [135-page catalog][reading-18] covers 288 entries under 264 title headings. Start with horror on page 5 or ancient Rome on page 87. See six publisher covers on pages 81–83, prices on pages 84–85 and 114, binding and trim on page 117 and nine completed sales on page 124. Evidence grades describe the edition match. The title and creator indexes start on pages 128 and 132.

- <a id="print-plan-and-collectors-guide"></a>**[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** <span class="card-meta"><span class="meta-sep">· </span>print-plan-and-collectors-guide<span class="meta-sep"> · </span><span class="edition">Rev 9</span></span>

  For one 120-page color book, compare [seven print charges][print-rates] and three hypothetical quotes on pages 4–5 of the [44-page guide][print-guide]. [Recalculate the Wire-O break-even price][print-breakeven] and [confirm bleed, grain and binding][print-prepress]. Look up 67 comics by ID on page 12 or by title on pages 30–44.

## <a id="engineering-conventions"></a>Version and file checks

The **25 projects**, [ISO builder fork][cachyos-live-iso-fork], [profile repository][ryanmusante-profile] and index account for **28 public repositories**. The 20 PDFs total **865 pages**, including the cover spread.

- **Match the revision.** Extract ZIPs separately. In a clone, match `git rev-parse HEAD` to the linked commit. Check for local changes with `git status --porcelain=v1`. The [ISO kit][iso-sources] uses 7.312.0. The [tuning book][tuning-sources] covers 7.313.0.
- **Check script syntax.** Run `fish --no-execute ry-verify.fish` to check the verifier’s syntax without executing the script.
- **Check the proof.** Confirm GRACoL for the three workstation guides and tuning book. Check Coated FOGRA39 and 0.125 in bleed for the [keyboard field guide][keyboard-guide] and [comics catalog][reading-18]. Inspect trim and separations.
- **Before sharing**, [validate PDF/UA][verapdf-validation] on tagged guides. Check reading order, alternative text and links manually. Review logs and exports for private data. Check licenses before redistribution.

[Back to top](#ryan-musante--systems-engineering) <span>·</span> [Changelog](CHANGELOG.md) <span>·</span> [GitHub profile](https://github.com/ryanmusante) <span>·</span> [All repositories](https://github.com/ryanmusante?tab=repositories) <span>·</span> [Index source](https://github.com/ryanmusante/ryanmusante.github.io) <span>·</span> [ORCID](https://orcid.org/0009-0005-6764-258X) <span>·</span> [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[beelink-support]: https://www.bee-link.com/pages/contact-us
[benchmark-chart]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/paired-cpu.svg
[benchmark-data]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/example.json
[benchmark-files]: https://github.com/ryanmusante/ry-benchmark/tree/3fc1fca100d199cc5e66eb76e393c20169d1f0b4
[benchmark-frames]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#check-frame-times
[benchmark-gtr9]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#check-the-gtr9-pro
[benchmark-pairs]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#test-one-change
[benchmark-start]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#quick-start
[benchmark-tests]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#verify-the-application
[benchmark-workloads]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#choose-a-workload
[bios-book]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md
[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#interpret-the-linux-checks
[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/GTR9Pro_BIOS_Settings.pdf
[bios-machine]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#match-the-machine-first
[blush-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/d3999cf935249ceddef86231c6131f2a49748038/PBTfans_Blush_Buying_Guide.pdf
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-live-iso-fork]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[core-backup]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#1-back-up
[core-guide]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/retroarch-configs-v5.8.pdf
[core-install]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#install-one-profile
[core-saves]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#troubleshooting
[core-settings]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#settings-the-profiles-inherit
[crostini-migration]: https://github.com/ryanmusante/ry-crostini/blob/5f6c3e7121ccca55e1c747a25753f0c3c6444794/README.md#existing-installations
[crostini-script]: https://github.com/ryanmusante/ry-crostini/blob/5f6c3e7121ccca55e1c747a25753f0c3c6444794/ry-crostini.sh
[crostini-verify]: https://github.com/ryanmusante/ry-crostini/blob/5f6c3e7121ccca55e1c747a25753f0c3c6444794/README.md#verification
[dashboard-baseline]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/README.md#profile-baseline
[dashboard-capture]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#check-a-dashboard-capture
[dashboard-changes]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/CHANGELOG.md#unreleased
[dashboard-script]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[install-audio]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#bluetooth-audio
[install-boot]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#boot-loader-keys
[install-guide]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.pdf
[install-interrupted]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#interrupted-runs
[install-packages]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#packages
[install-requirements]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#requirements
[install-script]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish
[install-ssh]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#desktop-and-network-issues
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#build-the-iso
[iso-profile]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#profile-contents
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
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-companion]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/README.md#using-the-fish-companion
[kvm-fish]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish
[kvm-guide]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.pdf
[launcher-devices]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#devices-covered
[launcher-requirements]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#commands-and-requirements
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[middleton-commands]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#commands
[middleton-guide]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/Marshall-Middleton-II-Bluetooth-LE-Audio-LC3-on-CachyOS.pdf
[middleton-script]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/reconnect-middleton-ii.fish
[middleton-service]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#install-at-login
[middleton-setup]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#quick-start
[middleton-switch]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#switching-from-classic-a2dp-to-le-audio-lc3
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-breakeven]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-break-even-price
[print-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[print-prepress]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#prepress-guardrails-before-approving-a-proof
[print-rates]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges
[reading-18]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/9f9fd1483b9815048b7a1e53af1f4234be6ae267/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reconnect-middleton-ii]: https://github.com/ryanmusante/reconnect-middleton-ii
[report-compare]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md#comparing-runs
[report-guide]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.pdf
[report-pairing]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md#pairing
[report-script]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py
[report-summary]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md#json-summary
[report-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md#usage
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-backup]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#back-up
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-edition-6]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[retroarch-install]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install
[retroarch-restore]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#restore-your-earlier-configuration
[router-guide]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/rt-be92u-ssh-audit.pdf
[router-index]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/README.md#check-index
[router-listeners]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/README.md#optional-listener-check
[router-snapshot]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/README.md#optional-ssh-snapshot
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-benchmark]: https://github.com/ryanmusante/ry-benchmark
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[ryanmusante-profile]: https://github.com/ryanmusante/ryanmusante
[sdboot-regeneration]: https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/de9c1e4b59dd8671e1d61b5b9e1fd07aa684ed19/systemd-boot-manager/sdboot-manage#L382-L389
[stream-checks]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks
[stream-guide]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/Steam_Link_Apple_TV_1440p.pdf
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CachyOS-Tuning-Audit_Interior.pdf
[tuning-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#contents
[tuning-evidence]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#limits-of-the-evidence
[tuning-field]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#field-addendum
[tuning-frame]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#replay-the-frame-example
[tuning-hardcover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CachyOS-Tuning-Audit_Hardcover.pdf
[tuning-platform]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#reference-platform
[tuning-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#print-setup
[tuning-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CHANGELOG.md#73130rev25---2027-01-01
[tuning-sources]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#pinned-sources
[tuning-verifier]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#check-a-verifier-log
[verapdf-validation]: https://docs.verapdf.org/validation/
[verify-changes]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/CHANGELOG.md#73130---2026-12-30
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/README.md#checks
[verify-guide]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/README.pdf
[verify-script]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish
[vox-check]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/README.md#check-an-installation
[vox-guide]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-benchmark]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#curated-18-router-multi-brand-benchmark
[wifi-cachyos]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#field-notes-for-cachyos
[wifi-guide]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/wifi-expansion-report-v1.13.1.pdf
[wifi-trial]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#run-a-reversible-trial
[wifi-us-model]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#check-the-us-model-before-ordering
[zero-backup]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/README.md#back-up-and-restore-a-profile
[zero-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/Zero_Hour_Reforged_Guide.pdf
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
