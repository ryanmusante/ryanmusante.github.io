# Ryan Musante · Systems Engineering

**Version 1.9.8** <span>·</span> 2026-12-27 <span>·</span> [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a><a id="start-here"></a>Browse 23 engineering and reference projects by task—accounting, alongside this index, the [profile overview][ryanmusante-profile] and the [`CachyOS-Live-ISO`][cachyos-live-iso-fork] upstream builder fork, for all 26 public repositories on `ryanmusante`. Each title opens the live repository; each description links to the exact revision reviewed for this index. [Verify versions and file digests](#version-and-file-checks) before deploying.

<nav aria-label="Project index sections" markdown="1">

1. [Workstation](#cachyos-on-the-gtr9-pro)
2. [Builds & guides](#builds-and-reference-guides)
3. [Networking](#networking)
4. [Keyboards & input](#keyboards-and-input)
5. [Games & devices](#games-and-other-devices)
6. [Reading & collecting](#reading-and-collecting)

</nav>

## CachyOS on the GTR9 Pro

The reference platform is a Beelink GTR9 Pro with an AMD Ryzen AI Max+ 395 and Radeon 8060S (`gfx1151`) graphics. Deploy **7.312.0** for both the standalone installer and verifier—the dashboard (`1.9.0`), tuning audit (`7.312.0+rev.12`), ISO kit (`7.312.0`) and KVM companion (`7.3.0`) all align to this baseline alongside UEFI reference `1.12.0`. Run both scripts as your regular desktop user with fish 3.6 or later (including Fish 4.x through `4.10.1`) and fish’s default `regex-easyesc` feature enabled; never launch either script directly with `sudo`. Cache credentials with `sudo -v` before each full run or silent probe.

- **[ry-install]** <span class="card-meta"><span class="meta-sep">· </span>7.312.0</span>

  Review the [boot and root filesystem requirements][install-requirements] and [installation and recovery guide][install-guide]. Unsupported layouts (Btrfs subvolumes, ZFS, `dm-crypt`, LVM, `md` RAID or `XBOOTLDR`) and low free space (`< 2 GiB` on `/` or `< 200 MiB` on `/boot`) exit `3` before preflight, while an active per-`HOME` lock in `~/ry-install/.lock/pid` exits `5` (and does not serialize runs under another user). Before running the installer, upgrading a kernel or [regenerating boot entries][sdboot-regeneration] (keep a UTF-8 locale such as `C.UTF-8` active; backups in `~/ry-install/backups/` cover only the four boot files and `/etc/fstab`), back up custom entries and those for other operating systems outside `/boot/loader/entries/`, where regeneration removes all existing `*.conf` files first. The unattended run checks for a Ryzen AI Max CPU by default, upgrades packages, installs and removes profile packages, updates ext4 options in `fstab`, configures systemd units and rebuilds boot files.

  <strong class="stop">Do not reboot</strong> after exit `4`, a `FAIL-BOOT-CRITICAL` verdict, a `DO NOT REBOOT` warning, a failed boot-file write or an uncertain restore. A single-file `--install-file` write or readback failure can return `1` before entry regeneration (and exits `4` if a concurrent package manager interferes). Resolve the fault, confirm every installed kernel’s entry exists under `/boot/loader/entries/` and verify that the CachyOS entry points to the active root UUID.

- **[ry-verify]** <span class="card-meta"><span class="meta-sep">· </span>7.312.0</span>

  After rebooting, run [the full audit][verify-checks] with `--verify` (see the [verification and drift guide][verify-guide]). Read-only outside `~/ry-install/logs/` (`0700`; a group- or world-writable `~/ry-install` exits `3`), it regenerates all 18 managed files in memory for byte comparison and checks boot entries, kernel and initrd files, packages, units, `fstab` options, file modes and live runtime state. Review `WARN` lines even on exit `0`. The silent `--check` probes managed files, live kernel parameters, unit states and the firewall input policy without prompting for `sudo` or non-matching CPUs (`RY_INSTALL_SKIP_HARDWARE_CHECK=1` overrides the CPU gate, and running `--check` as root exits `3` silently rather than `2`). Read fish’s `$status` immediately: `0` means clean, `10` means confirmed drift and `3` means a prerequisite or uncached-sudo stop produced no verdict.

- **[Post-boot log analysis][gtr9-postboot-log-analysis]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-postboot-log-analysis · 7.42.0</span>

  Run `sudo cachyos-bugreport.sh` and decline its upload prompt. [Builder 7.42.0][report-usage] (documented in the [guide PDF][report-guide]) pairs `cachyos-bugreport.log` with a JSONL log from `ry-verify --verify` (tested through `7.312.0`; `--check` logs are rejected). Pass `--install PATH` to include an installer log, `--compare PATH` (required `PATH`) to diff runs, `--brief` for a condensed six-page summary, `--out PATH` to avoid same-day overwrites and `--json PATH` to export structured findings. Generated reports embed unmasked input logs by default; pass `--no-attach` and inspect visible text and any JSON before sharing.

- **[ry-dashboard]** <span class="card-meta"><span class="meta-sep">· </span>1.9.0</span>

  Version **1.9.0** monitors six real-time panels in Bash 5 without `sudo` on an interactive `60 × 20` or larger terminal (sourcing exits `2`; `TERM=dumb` without alternate-screen support exits `3`, and `LC_ALL=C` falls back cleanly to ASCII borders): CPU scaling, Radeon 8060S power plus Strix Halo UMA `GTT` and `VRAM`, Wi-Fi 7 Multi-Link Operation (MLO) channels and Ethernet, NVMe and ext4 storage, systemd units and thermals. It compares live settings against [profile 7.312.0][dashboard-baseline], supports keyboard scrolling in expanded panels, honors `--color` when `NO_COLOR` is set and records optional `0600` CSV or JSONL logs via `--log [PATH]`. Power readings depend on exposed sensors.

## Builds and reference guides

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-pro-bios-reference · 1.12.0</span>

  [Reference 1.12.0][bios-guide] (100 linearized PDF/UA-1 pages) catalogs 918 settings (`552` `● KEEP`, `361` `▲ TUNE` and `5` `◆ CHANGE`) from `GTRPRPI1001C` for the v2.2 board with dual RTL8127 (`[10ec:8127]`) 10GbE NICs—distinct from v1 Intel E610 (`[8086:57b0]`, `GTRP1XX` / `GTRP112` `RDSEED`) boards—including hidden and read-only controls. Compare saved values locally first, check `Ac Power Loss Options` on page 33, run the [read-only Fish board, VRAM/`ttm` and 10-second `cpuidle` checks][bios-checks] on pages 98–99, and review `systemd-pcrlock`, LUKS2, BitLocker and `SecureBootRecovery.efi` (`KB5085046`) recovery on page 100. Pages 78 and 97 compare `GTRPR07` and `GTRPR09` (**AGESA 1.0.0.2b**); ask Beelink to confirm the upgrade path from `GTRPRPI1001C` before flashing.

- **[CachyOS tuning audit][cachyos-tuning-audit]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-tuning-audit · 7.312.0 · Rev 12</span>

  The [208-page book interior][tuning-audit] (`7.312.0+rev.12`, 262 bookmarks, PDF/X-4 `GRACoL2006_Coated1v2`, paired with the [hardcover spread][tuning-hardcover] and [Mixam print guide][tuning-print]) verifies byte parity across all 18 generated files (`6,314 B`; `237` static and `90` runtime checks passing on the 23 December boot), cross-checks signed `linux-cachyos` `7.4.0-6` (`v3`, `v4`, `znver4`) versus `7.3.9-1` (`generic`) builds and the `gfx1151` second-pipe GPU-hang fix in `7.4.0+` and `7.3.11` (pages 16–17), and evaluates 40 gaming candidates (`G-1`–`G-40`) at `3440 × 1440` `60 Hz` plus a six-pair render-scale study (pages 39–81). Browse the [procedure index][tuning-procedures] for read-only host and version-locked verification (`§7a`–`§7h`, pages 105–122), post-boot log reconciliation (`TSA`, DCN display-off resets and user-unit timing on pages 153–162), source and table indexes (pages 175–204), [two-file SHA-256 verification][tuning-verify] and the five-step pre-reboot checklist on page 208.

- **[CachyOS ISO kit][cachyos-gtr9-iso]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-gtr9-iso · 7.312.0</span>

  Prepare a custom live ISO build tree on a configured, verified GTR9 Pro from a path without spaces using the [pinned 7.312.0 scripts][iso-sources] and companion [`CachyOS-Live-ISO`][cachyos-live-iso-fork] snapshot (`8881bd4b`, 17-file `STATIC_SHA`). `fish --no-config setup.fish --dry-run` probes `/boot` non-interactively via `sudo -n` and skips full host verification. Use `--replace` for a checked rebuild; `--force` implies `--replace`, skips the host verifier and permits unpinned scripts whose nine profile lists agree, while both modes preserve `.previous` trees. Because the upstream [ISO builder][iso-build] can patch `/usr/bin/mkarchiso`, build on a dedicated host or VM, check `$pipestatus` and `.iso.sha256` and boot-test the image before installing onto plain `ext4` or top-level Btrfs (`FSROOT = /`) targets.

- **[CachyOS KVM configuration][cachyos-kvm-configuration]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-kvm-configuration · 7.3.0</span>

  The [33-page 7.3.0 PDF guide][kvm-guide] and [fish companion][kvm-fish] cover 75 indexed listings—74 numbered operational steps plus `recovery-functions`—on hosts running a `CVE-2026-99312`-patched kernel (`6.12.118+`, `6.18.64+` or `7.3.5+`). [Validate first][kvm-companion] with `--self-test`, browse steps with `--list` or `--show`, and execute steps via `source` in a persistent Fish session (six bootstrap listings also run under POSIX or Bash). Stage the companion and both pinned **7.312.0** checkouts inside the guest (`P0`–`P5`) before removing its temporary `passt` adapter (`P6`). Disable autostart, shut down the guest, `source` `recovery-functions` on the host to capture the four-artifact SHA-256 cold baseline (`domain.xml`, `disk.qcow2`, `uefi-vars.fd` and `firmware.sha256`) and boot an independently named restore (`P7`–`P9`) before using the optional default-drop `nftables` and Squid TCP `443` allowlist proxy VM.

## <a id="network"></a>Networking

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-ssh-audit · 1.9.1</span>

  The [15-page stock Asuswrt runbook][router-guide] (`1.9.1`, revised December 23, 2026; unnumbered cover plus printed pages 1–14, PDF/UA-1) covers 20 graded checks and four `INFO` observations on `3.0.0.6.102`. Begin with `C-01` in the local HTTPS web interface and stop on unexplained keys, logins or restart schedules; do not factory-reset during the audit because resetting erases log evidence. Optional hardened OpenSSH snapshots and the BusyBox `netstat -lntu` [listener check][router-listeners] (confirm `Status 0 0 0 0` and zero warnings) apply only when `C-01` and `C-02` pass, client `Include` and `Match` rules are trusted (`Match exec` can run local commands even during `ssh -G`) and LAN-only key access already works. Check documented USB SSD discard support; do not run TRIM or force UNMAP during the audit. Local checks cannot rule out compromise.

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-wifi-expansion-report · 1.13.0</span>

  [US edition v1.13][wifi-guide] (`1.13.0`, 20 PDF/UA-1 pages) evaluates [18 recommended routers and mesh systems][wifi-benchmark] across seven brands (`$127.99`–`$624.99`); pull Ethernet first if only the GTR9 Pro needs a steadier link, noting that each RT-BE92U carries a single `10G` port and Wi-Fi 7 MLO wireless backhaul supports one direct same-model hop. Pages 5–6 cover `10G` or `2.5G` Ethernet, MoCA 2.5 over coax and 6 GHz wireless backhaul, while pages 8 and 18 cover US FCC Covered List rules, the 2029 firmware waiver (`DA 26-454`) and Conditional Approvals (`DA 26-957`). Follow page 9 to export and encrypt router settings and back up USB SSD data separately, capture a baseline, repeat the [CachyOS `mt7925` MLO and roaming trials][wifi-cachyos] on pages 10–12 (`WFDMA0` TX-stall fix in Linux `7.4+`) and evaluate medians with page 20.

## <a id="input-and-audio"></a>Keyboards and input

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]** <span class="card-meta"><span class="meta-sep">· </span>mechanical-keyboards-and-accessories · Rev 57</span>

  Compare 180 accessories, 32 assembled keyboards and three KBDfans builds for US buyers across 123 linearized PDF/UA-1 pages. The Dry Studio Mecha 65 owner’s field guide spans pages 99–111 of [Revision 57][keyboard-guide]: follow page 100 to activate the board over USB before wireless pairing on page 101, print the desk card from page 104 and run the key checks on pages 105–108.

- **[PBTfans Blush buying guide][pbtfans-blush-buying-guide]** <span class="card-meta"><span class="meta-sep">· </span>pbtfans-blush-buying-guide · Rev 5</span>

  [Revision 5][blush-guide] prices a single-store US order pairing an assembled Baby Pink Evoworks Evo75 with the genuine PBTfans Blush Base Kit (opaque `~1.6 mm` doubleshot ABS, Cherry profile) across nine linearized PDF/UA-1 pages: `$394.00` delivered from MechMods before US import charges, or `$434.88` estimated DDU landed total (`0%` keyboard duty under `HTS 8471.60.20.00` versus `25.00%` Section 301 keycap duty `$22.00` under `HTS 8473.30.51.00` plus `$18.88` DHL fees; confirm DDP versus DDU before checkout), compared with `$255.00` before cap duty for a Bridge75 Plus cart or `$247.99` (`$234.99` with `HOLIDAYSALE`) via the two-order LumeKeebs + MechMods NUT65 route. Page 2 maps all 80 Evo75 keys, pages 3–4 cover US tariff-free Divinikey deskmats, UK ex-VAT pricing and exclusions (`kbdfansstore.com`, insolvent **KEYGEM GmbH** `93 IN 189/26` and **Vala Supply**), page 5 covers CachyOS WebHID `udev` access and pre-swap switch testing, pages 7–8 compare custom 65% parts and ten builders, and page 9 covers split-spacebar exclusions and secondary-market safety. Verify live stock, totals and [file checksums][blush-verify] before ordering.

- **[Keychron and Lemokey Launcher][keychron-udev]** <span class="card-meta"><span class="meta-sep">· </span>keychron-udev · 1.8.0</span>

  [Version 1.8.0][launcher-requirements] installs `/etc/udev/rules.d/70-keychron.rules` outside chroots after checking PID 1’s root and `systemd-udevd` responsiveness (`jq`, `flock`, GNU `timeout` and `systemd-udev` 258+ required, tested through `263` and Fish `4.10.1`). Wrapped in an `ACTION=="remove"` fast-skip guard, the rule grants active local seat access (`TAG+="uaccess"`) on [matching Keychron (`3434`) and Lemokey (`362d`) USB HID interfaces and six USB DFU bootloaders][launcher-devices] (`0483:df11`, `342d:dfa0`, `2e3c:df11`, `314b:0106`, `28e9:0189` and `3434:d000` Link 2.4 GHz Telink receiver). Connect over a USB data cable in **Cable** mode (`--check` and `--verify` detect Bluetooth `0005` `uhid` boards and scan conflicting rules such as `92-viia.rules` or rules `>= 73`), validate offline with `--self-test`, run `--install` once when upgrading from `1.7.x` (`--check` exits `4` until updated; `--json`, `--print-rule` and `--backups` are supported), run `--verify` in each USB mode (`5` indicates incomplete matched USB inventory) and test access in Keychron or Lemokey Launcher without flashing firmware.

- **[Proton joystick check][joystick-ignore-check]** <span class="card-meta"><span class="meta-sep">· </span>joystick-ignore-check · 1.11.1</span>

  This read-only Python inspector (`1.11.1`) flags keyboard and mouse HID interfaces exposed among Linux joystick nodes (`FAIL` and `INCONCLUSIVE` both exit `1`). It checks Steam launch options and Steam Input for Deathtrap (`310510`) by default; pass `--appid ID` to both checks for another game, and note that [CachyOS `proton-cachyos` Wayland/SDL modes][joystick-proton] clear `SDL_GAMECONTROLLER_IGNORE_DEVICES` when `PROTON_NO_STEAMINPUT` is nonzero (`PROTON_NO_STEAMINPUT=0` preserves `IGNORE` on Wayland without canceling `sdlinput`, whereas `SDL_GAMECONTROLLER_IGNORE_DEVICES_EXCEPT` survives both). Record your launch options, [enable `PROTON_LOG=+hid`][joystick-setup], test input and quit the game, then add `--proton-log [PATH]` to inspect the [runtime trace][joystick-trace] and distinguish creation attempts from controllers Wine actually created. Restore your launch options afterward.

## Games and other devices

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-appletv4k · Edition 6</span>

  [Edition 6][retroarch-edition-6] (23 tagged PDF 1.7 pages) covers RetroArch 1.22.2 on Apple TV 4K 3rd generation (`A2737` and `A2843` only; `A3593` excluded) with tvOS 27. The optional v5.8 `retroarch.cfg` replaces the global configuration, opens the Quick Menu on `L3 + R3`, disables cloud sync, raises `autosave_interval` to 300 seconds (always close games via **Quick Menu → Close Content**), caps Favorites and History at ten entries each and retains ten numbered states per game. Back up settings, saves, states and both lists off the Apple TV first because tvOS can purge app storage without warning. Turn off **Save Configuration on Quit** before [replacing the file][retroarch-install] over WebDAV on a trusted LAN (HTTP port `80` and WebDAV port `8080` are unencrypted and unauthenticated), re-download it to verify byte parity with `cmp` and force-quit and reopen RetroArch without saving once both copies match.

- **[RetroArch per-core profiles][retroarch-configs]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-configs · v5.8</span>

  The [21-page v5.8 tagged PDF 1.7 guide][core-guide] covers seven emulator cores on Apple TV 4K 3rd generation. Back up existing files off the Apple TV first. If you keep [your own global configuration][core-settings], enable **Integer Scale** and set `run_ahead_secondary_instance = "false"` in a working copy of each 2D core’s `.cfg` except `Beetle PCE Fast.cfg`, which already sets it.

  With no game open, check the loading switches and enable **Don’t Overwrite SaveRAM on Loading Save State** before [testing Mesen][core-install]. Enable **Use Global Core Options File** to keep shared options, then choose **Save Current Configuration**. Merge settings under `/config/<core>/` over WebDAV (browser uploads rename duplicates such as `Mesen (1).cfg` and `Beetle PCE Fast` uses mixed case despite the `Beetle PCE FAST` menu label): copy only `.cfg` for shared options, or add the matching `.opt` for per-core options while skipping the comment-only `FinalBurn Neo.opt`.

  `Genesis Plus GX.opt` switches Sega CD memory to per-game files and `Mupen64Plus-Next.opt` selects Rumble Paks for Nintendo 64. If earlier saves disappear, do not save or format memory—[check the memory settings][core-saves] first.

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]** <span class="card-meta"><span class="meta-sep">· </span>pc-to-tv-game-streaming-1440p · Rev 23</span>

  [Revision R23][stream-guide] (`Rev 23`, 20 linearized PDF/UA-1 pages) starts with a `2560 × 1440` SDR stream request at 60 fps and a 40 Mbit/s HEVC cap from a wired CachyOS GTR9 Pro (`ry-install` `7.312.0` default-drop `nftables` hosts require LAN `UDP 27031–27036` and `TCP 27036–27037` allowances) through an RT-BE92U (`3.0.0.6.102_40497` with Traditional QoS off) to Steam Link `1.4.5` on Apple TV 4K (`tvOS 27.3.1`; 3rd-gen `A2843` adds Gigabit Ethernet whereas `A2737` is Wi-Fi 6 only, and 4th-gen `A3593` adds Wi-Fi 7 / `6 GHz`). Engage Sony BRAVIA HDMI **Enhanced format** and **Game** mode, run the [read-only Fish host and Wayland `dmabuf: 0` checks][stream-checks], record received stream dimensions and client fps (`3840 × 2160` at 60 Hz on the TV reflects only Apple TV HDMI output), apply the page 12 verdict rules and compare 40 and 35 Mbit/s A/B/A trials on page 20.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>vox-populi-linux-guide · 5.5.1</span>

  Run [Vox Populi 5.5.1][vox-guide] (25 PDF/UA-1 pages) with the Windows edition under Proton 11.0; because `5.5` changes the save format, finish `5.4.x` campaigns on their original setup. Back up your profile, custom `Assets` files, installer or modpack and any Steam Cloud saves first (page 6), then verify all ten DLC folders with the read-only [`vp-check` fish function][vox-check]. Pages 9–10 cover the official installer (with Protontricks `1.15.2+`) and Vox Populi Launcher `2.2.0+` (archive filenames omit the version; builds up to `2.1.7` enabled mods in the wrong order). Move any existing modpack out of `Assets/DLC` before a regular install; load regular saves through **MODS** and **NEXT** (pages 11–12), or use the main menu with a modpack (page 17).

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>zero-hour-reforged-linux-guide · Rev 59</span>

  [Revision 59][zero-guide] (25 PDF/UA-1 pages) covers native x86-64 play on CachyOS with KDE Plasma 6 and Vulkan through upstream `v6.0.1` and launcher `2.1.0` (`v6.0.0` and `v6.0.1` do not cross-play, and Type-2 AppImages require `extra/fuse2` or `--appimage-extract`). Back up and verify profiles (including `v6.0.0+` `HotkeyProfiles/`) via `fish -N` with the bundled [`profile-backup.fish` helper][zero-backup] (`--self-test`) and supply licensed *Generals* and *Zero Hour* data (`ZH_Generals` on Steam). Pages 16 and 20 cover `v6.0.1` and `v5.1.0` alongside the illustrated `v4.5.2` walkthrough on pages 3–7; keep personal files outside `build-linux/ZeroHourReforged`, which source builds replace, and extract `Commands.txt` and `Sources.txt` via `pdfdetach`.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]** <span class="card-meta"><span class="meta-sep">· </span>ry-crostini · 9.0.1</span>

  Back up the Linux container outside Crostini and ensure a default `~/.config` path plus at least `5 GiB` free on `/` (`2 GiB` when resuming at steps 3–10) before provisioning ARM64 Debian 12 or 13 on the Lenovo IdeaPad Duet 5 (`13Q7C6`, `9.0.1`; `--upgrade-trixie` is retired and exits `2`). The Bash installer validates the script version, Debian release and resource options on tagged checkpoints, whereas older numeric checkpoints can resume with a warning and skip setup steps. For an upgrade or migration, [review the existing installation][crostini-migration] and restart with `--from-step=1`; shut down and reopen Linux from the Terminal shelf menu afterward, then run [`--verify`][crostini-verify] to audit the session without `sudo` or package changes.

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]** <span class="card-meta"><span class="meta-sep">· </span>kenwood-ddx57-firmware-update-guide · 1.3.0</span>

  [Guide 1.3.0][kenwood-guide] (10 linearized PDF/UA-1 pages) applies strictly to **DDX5707S** and **DDX57S** receivers (`DDX5707S_10.zip`; excludes `DDX5706S`, `DDX575BT`, `DDX574BH`, `DDX573BH` and mislisted `DDX5705S`). After any update attempt, turn to page 8 first for verification and recovery, and always disconnect the USB drive before pressing `<Reset>`. Before starting a new update, confirm the exact receiver model and market of sale, [match both full version strings][kenwood-match] on page 2 (`APP` `220124-V1.6.*` or earlier; check Row A exact `MCU` before Row B and stop if ambiguous), prepare and byte-verify a single-partition **MBR (`dos`) FAT32** `8–32 GB` USB 2.0 drive without hubs or AppleDouble sidecars (pages 3–6), and park outdoors in open air with Auto Start-Stop off and the engine running to complete **ARM Update first, MCU Update second** on page 7.

## Reading and collecting

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]** <span class="card-meta"><span class="meta-sep">· </span>reading-collecting-horror-rome-comics · Rev 18</span>

  In [Reading & Collecting, Revision 18][reading-18] (122 tagged PDF 1.7 pages), open page 5 for horror or page 79 for ancient Rome across 323 entries under 296 title headings (95 horror hardcovers on pages 43–77 and Roman editions on pages 106–111). Locate titles on pages 116–118 and creators on pages 119–122. Page 112 compares two booksellers’ asking prices against a completed auction sale and shows how condition, signatures and buyer fees affect valuation.

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** <span class="card-meta"><span class="meta-sep">· </span>print-plan-and-collectors-guide · Rev 9</span>

  Compare single-copy US Letter full-color print charges for a 120-page interior (119 manuscript pages plus one intentional final blank) across [Revision 9][print-guide] (44 linearized PDF/UA-1 pages). Page 4 breaks down [seven US single-copy print rates][print-rates] (`$10.60`–`$99.00`), page 5 models three delivered quotes against budget and arrival deadline, pages 6–8 cover bleed boxes, spine-parallel grain, `240%`/`300%` TAC, `PDF/X-1a` versus `PDF/UA-1` export and December 25 printer ratings, page 12 maps all 67 permanent record IDs (`C17` adds *Space Hell*), and pages 30–44 index all 67 horror-comic crowdfunding and secondary-market records by title and primary URL.

## <a id="engineering-conventions"></a>Version and file checks

- **Match the pinned baseline, checkout target and license terms.** All six GTR9 Pro profile repositories—`ry-install`, `ry-verify`, `cachyos-gtr9-iso`, `cachyos-tuning-audit` (`7.312.0+rev.12`), `ry-dashboard` (`1.9.0`) and `cachyos-kvm-configuration` (`7.3.0`)—align to profile **7.312.0** alongside `gtr9-postboot-log-analysis` (`7.42.0`) and `gtr9-pro-bios-reference` (`1.12.0`). Clone `main` (`master` on `CachyOS-Live-ISO`) or check out the pinned commit SHA directly (older repository tags can point to superseded releases), invoke `fish`, `bash` or `python3` explicitly because GitHub web uploads can strip executable bits to `0644`, and review each repository’s `LICENSE` and third-party notices—all 26 public repositories publish a root `LICENSE` file (`16` `MIT`, `6` `CC BY 4.0`, `1` combined `CC BY 4.0` + `SIL OFL 1.1`, `2` custom personal-use and third-party notice licenses in `cachyos-tuning-audit` and `reading-collecting-horror-rome-comics`, and `1` `GPL-3.0` on the `CachyOS-Live-ISO` fork).
- **Verify downloaded files and PDF standards.** Guides marked **PDF/UA-1** conform to ISO 14289-1:2014 universal accessibility tagging on top of ISO 32000-1 (`PDF 1.7`), specifications marked **tagged PDF 1.7** provide structured ISO 32000-1 document trees and bookmarks, and the two `cachyos-tuning-audit` print-production volumes use **PDF/X-4** (`GRACoL2006_Coated1v2`). Download PDFs locally to use internal bookmarks, links and attachments, then compare SHA-256 digests against the README at the same commit. Fourteen of the 15 standalone PDF guide repositories (`15` of `16` standalone PDFs across `847` total portfolio PDF pages) publish SHA-256 checksums (`cachyos-kvm-configuration.pdf` is the lone standalone exception, alongside the three workstation `README.pdf` companions). Repositories also publish SHA-256 digests for `ry-install.fish`, `ry-verify.fish` and `STATIC_SHA` in `cachyos-gtr9-iso` (plus Table 03 source, signed kernel package and 18-file digests in `cachyos-tuning-audit`), Beelink ROM and PE32 driver bodies in `gtr9-pro-bios-reference`, the October Asuswrt firmware archive in `rt-be92u-ssh-audit` and `rt-be92u-wifi-expansion-report`, `profile-backup.fish` and `v6.0.1` / `2.1.0` downloads in `zero-hour-reforged-linux-guide`, installer downloads in `vox-populi-linux-guide`, companion `CHANGELOG.md` and `LICENSE` manifests, `retroarch.cfg` and all 14 per-core `.cfg` and `.opt` files.
- **Reproduce generated reports.** `gtr9-postboot-log-analysis` honors `SOURCE_DATE_EPOCH` and specifies the Python `3.12`–`3.14`, ReportLab `5.0+`, matplotlib `3.11+`, svglib `2.2+`, Pillow `12+`, nine IBM Plex TTF files and matching `zlib` build requirements needed to reproduce byte-identical PDFs.

[Back to top](#ryan-musante--systems-engineering) <span>·</span> [Website](https://ryanmusante.github.io/) · [GitHub profile](https://github.com/ryanmusante) · [All repositories](https://github.com/ryanmusante?tab=repositories) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [ORCID](https://orcid.org/0009-0005-6764-258X) · [MIT license](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)

[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/12fa94192a91631a5bc7a86ef6da972d89278749/README.md#interpret-the-linux-checks
[bios-guide]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/12fa94192a91631a5bc7a86ef6da972d89278749/GTR9Pro_BIOS_Settings.pdf
[blush-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/PBTfans_Blush_Buying_Guide.pdf
[blush-verify]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/README.md#verify-the-download
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[cachyos-live-iso-fork]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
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
[joystick-proton]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#proton-and-cachyos
[joystick-setup]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#check-a-game
[joystick-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/b8e2f7315bd465c522975e40b8a567e260a58523/README.md#runtime-trace
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[kenwood-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/ddx57-firmware-update-guide.pdf
[kenwood-match]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair
[keyboard-guide]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/Mechanical_Keyboards_and_Field_Guide.pdf
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[kvm-companion]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/README.md#using-the-fish-companion
[kvm-fish]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish
[kvm-guide]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.pdf
[launcher-devices]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#devices-covered
[launcher-requirements]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#commands-and-requirements
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[print-rates]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges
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
[stream-checks]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks
[stream-guide]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/Steam_Link_Apple_TV_1440p.pdf
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/8f9f1560bf843a7a969500c193696d009d0bebb2/CachyOS-Tuning-Audit_Interior.pdf
[tuning-hardcover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/8f9f1560bf843a7a969500c193696d009d0bebb2/CachyOS-Tuning-Audit_Hardcover.pdf
[tuning-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/8f9f1560bf843a7a969500c193696d009d0bebb2/README.md#print-setup
[tuning-procedures]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/8f9f1560bf843a7a969500c193696d009d0bebb2/README.md#find-a-procedure
[tuning-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/8f9f1560bf843a7a969500c193696d009d0bebb2/README.md#verify-the-pdfs
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md#checks
[verify-guide]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.pdf
[vox-check]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/README.md#check-an-installation
[vox-guide]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-benchmark]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#curated-18-router-multi-brand-benchmark
[wifi-cachyos]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#field-notes-for-cachyos
[wifi-guide]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/wifi-expansion-report-v1.13.pdf
[zero-backup]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/README.md#back-up-and-restore-a-profile
[zero-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/Zero_Hour_Reforged_Guide.pdf
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
