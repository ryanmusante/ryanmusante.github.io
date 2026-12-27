# Ryan Musante · Systems Engineering

**Version 1.9.9** <span>·</span> 2026-12-27 <span>·</span> [Changelog](CHANGELOG.md)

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

The reference workstation is a Beelink GTR9 Pro v2.2 (`AMD Ryzen AI Max+ 395`, `Radeon 8060S` `gfx1151`, `128 GB` LPDDR5X-8000) running profile **7.312.0** across the installer, verifier, `1.9.0` dashboard, `7.312.0+rev.12` tuning book, ISO kit, `7.3.0` KVM companion and `1.12.0` UEFI guide. Run user-scoped scripts under Fish `3.6+` or `4.10.1` after caching `sudo -v`.

- **[ry-install]** <span class="card-meta"><span class="meta-sep">· </span>7.312.0</span>

  Review the [filesystem requirements][install-requirements] and [19-page guide][install-guide] first: Btrfs subvolumes, ZFS, `dm-crypt`, LVM, `md` RAID, `XBOOTLDR` and low free space (`< 2 GiB` on `/` or `< 200 MiB` on `/boot`) exit `3`, while an active `~/ry-install/.lock/pid` lock exits `5`. Under a UTF-8 locale (`C.UTF-8`), back up custom entries outside `/boot/loader/entries/` before [regenerating boot entries][sdboot-regeneration] (`~/ry-install/backups/` saves four boot files plus `/etc/fstab`), syncing packages, updating ext4 mounts and configuring units.

  <strong class="stop">Do not reboot</strong> after exit `4`, `FAIL-BOOT-CRITICAL`, `DO NOT REBOOT` or a failed restore (`--install-file` write faults exit `1`, or `4` under package-manager contention); verify every `/boot/loader/entries/*.conf` matches the active root UUID.

- **[ry-verify]** <span class="card-meta"><span class="meta-sep">· </span>7.312.0</span>

  After rebooting, run [the full audit][verify-checks] with `--verify` ([10-page guide][verify-guide]). Read-only outside `~/ry-install/logs/` (`0700`; group- or world-writable `~/ry-install` exits `3`), it regenerates all 18 managed files in memory for byte comparison and audits boot entries, kernel/initrd images, packages, units, `fstab` options, file modes and runtime state (`WARN` lines still merit review on exit `0`). The silent `--check` probes files, kernel cmdline, units and `nftables` policy without `sudo` prompts (`RY_INSTALL_SKIP_HARDWARE_CHECK=1` overrides CPU matching; root exits `3` silently): `$status` `0` is clean, `10` is drift and `3` is inconclusive.

- **[Post-boot log analysis][gtr9-postboot-log-analysis]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-postboot-log-analysis · 7.42.0</span>

  Capture `sudo cachyos-bugreport.sh` locally and decline its upload prompt. [Builder 7.42.0][report-usage] ([19-page guide PDF][report-guide]) pairs `cachyos-bugreport.log` with a `--verify` JSONL log (`7.312.0`; `--check` logs exit `1`) across rule checks for `drive-health`, `machine-check`, `kernel-trace` and unlogged drift. Pass `--install PATH` to correlate installer events, `--compare PATH` to diff two runs across 4,096-character cmdlines, `--brief` for a condensed six-page digest, `--out PATH` to avoid same-day overwrites and `--json PATH` for structured telemetry. Because reports attach raw logs by default, add `--no-attach` and review visible text before sharing.

- **[ry-dashboard]** <span class="card-meta"><span class="meta-sep">· </span>1.9.0</span>

  Version **1.9.0** monitors six live panels in Bash 5 without `sudo` on an interactive `60 × 20` or larger terminal (sourcing exits `2`, `TERM=dumb` without alternate-screen capability exits `3`, and `LC_ALL=C` renders ASCII borders): CPU scaling, Radeon 8060S power plus Strix Halo (`1002:1586`) UMA `GTT` and BIOS `VRAM`, active Wi-Fi 7 MLO bands and Ethernet counters, NVMe/ext4 mounts, systemd unit health and thermals. It compares live state against [profile 7.312.0][dashboard-baseline], supports `=`-separated options (`--interval=SEC`, `--panel=NUM`, `--log=PATH`), keyboard scrolling, `--color` over `NO_COLOR` and `0600` 15-field CSV or JSONL logs.

## Builds and reference guides

Companion hardware catalogs, print-production manuals and isolated build environments extend the **7.312.0** workstation baseline across UEFI firmware verification, kernel and frame-time analysis, reproducible live-ISO assembly and air-gapped KVM testing. Stage firmware dumps, ISO build trees and cold guest baselines on verified local storage before applying bare-metal changes.

- **[GTR9 Pro UEFI reference][gtr9-pro-bios-reference]** <span class="card-meta"><span class="meta-sep">· </span>gtr9-pro-bios-reference · 1.12.0</span>

  [Reference 1.12.0][bios-guide] (100 linearized PDF/UA-1 pages) catalogs 918 `GTRPRPI1001C` settings (`552` `● KEEP`, `361` `▲ TUNE` and `5` `◆ CHANGE`) for the v2.2 dual-RTL8127 (`[10ec:8127]`) 10GbE board—distinct from v1 Intel E610 (`[8086:57b0]`, `GTRP1XX` / `GTRP112` `RDSEED`) hardware. Compare saved values locally first, check `Ac Power Loss Options` on page 33, run the [read-only Fish board, VRAM/`ttm` and 10-second `cpuidle` checks][bios-checks] on pages 98–99, and review `systemd-pcrlock`, LUKS2, BitLocker and `SecureBootRecovery.efi` (`KB5085046`) recovery on page 100. Pages 78 and 97 compare `GTRPR07` and `GTRPR09` (**AGESA 1.0.0.2b**); confirm flash paths with Beelink first.

- **[CachyOS tuning audit][cachyos-tuning-audit]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-tuning-audit · 7.312.0 · Rev 12</span>

  The [208-page PDF/X-4 interior][tuning-audit] (`7.312.0+rev.12`, 262 bookmarks, 872 index references across 211 entries, `GRACoL2006_Coated1v2`, paired with the [Cover 3 spread][tuning-hardcover] and [Mixam `19.62 × 12.60 in` case guide][tuning-print]) verifies all 18 generated files (`6,314 B`; `237` static and `90` runtime checks), reconciles the 27 December `znver4` `7.4.0-6` EAC mirror update with the 26 December `7.4.0-3` snapshot and `7.4.0+` / `7.3.11` `gfx1151` second-pipe fixes (pages 16–17, 175), and tests 40 gaming levers (`G-1`–`G-40`) plus 14 cases. See the [contents][tuning-contents], [platform specs][tuning-platform], [two-file SHA-256 checks][tuning-verify] and page 208 reboot checklist.

- **[CachyOS ISO kit][cachyos-gtr9-iso]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-gtr9-iso · 7.312.0</span>

  Prepare a custom live ISO build tree on a configured, verified GTR9 Pro from a space-free path using the [pinned 7.312.0 scripts][iso-sources] and [`CachyOS-Live-ISO`][cachyos-live-iso-fork] snapshot (`8881bd4b`, verifying declaration parity across nine profile lists and the 17-file `STATIC_SHA`). `fish --no-config setup.fish --dry-run` probes `/boot` non-interactively via `sudo -n`, `--replace` runs a checked rebuild and `--force` permits unpinned scripts whose nine lists match while keeping `.previous` trees. Build the [ISO image][iso-build] on a dedicated host or VM (upstream patches `/usr/bin/mkarchiso`), check `$pipestatus` and `.iso.sha256`, and boot-test before installing onto `ext4` or top-level Btrfs (`FSROOT = /`).

- **[CachyOS KVM configuration][cachyos-kvm-configuration]** <span class="card-meta"><span class="meta-sep">· </span>cachyos-kvm-configuration · 7.3.0</span>

  The [33-page 7.3.0 PDF guide][kvm-guide] and [Fish companion][kvm-fish] cover 75 indexed listings—74 numbered operational steps plus `recovery-functions`—on `CVE-2026-99312`-patched kernels (`6.12.118+`, `6.18.64+` or `7.3.5+`). [Validate offline][kvm-companion] with `--self-test`, inspect steps via `--list` or `--show` in a persistent Fish session, stage both pinned **7.312.0** checkouts inside the guest (`P0`–`P5`), remove its temporary `passt` NIC (`P6`), capture the four-artifact SHA-256 cold baseline (`domain.xml`, `disk.qcow2`, `uefi-vars.fd`, `firmware.sha256`) and boot an isolated `P7`–`P9` restore before attaching the loopback `nftables` and Squid TCP `443` allowlist proxy VM.

## <a id="network"></a>Networking

Both networking volumes target an **ASUS RT-BE92U** gateway running stock Asuswrt `3.0.0.6.102_40497` across `10G` / `2.5G` Ethernet and 6 GHz Wi-Fi 7 Multi-Link Operation (MLO). Complete the read-only security baseline before changing topology, export an encrypted router `.cfg` backup alongside a separate USB SSD data copy, and verify firmware and PDF digests offline.

- **[RT-BE92U SSH audit][rt-be92u-ssh-audit]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-ssh-audit · 1.9.1</span>

  The [15-page stock Asuswrt runbook][router-guide] (`1.9.1`, revised December 23, 2026; cover plus printed pages 1–14, PDF/UA-1) grades 20 local controls across four severity tiers (`C-01`–`C-04` `CRIT`, `H-01`–`H-03` `HIGH`, `M-01`–`M-06` `MED`, `L-01`–`L-07` `LOW`) alongside four `INFO` rows (`I-01`–`I-04`, marked `RECORDED`; unconfirmed settings grade `UNKNOWN`, never `PASS`; see the [check index][router-index]). Start in the local HTTPS web interface from a wired management workstation, compare the router clock against a trusted reference (`C-01` timeline drift across reboots) and stop immediately on unexplained authorized keys, login activity or scheduled restarts without factory-resetting volatile log evidence.

  Review IPv4 and IPv6 WAN exposure separately across SSH, HTTPS administration, FTP, Telnet, WPS, UPnP, Strict DNS-over-TLS, DNS rebind protection and Samba guest shares. Collect the read-only `nvram get` [SSH snapshot][router-snapshot] (checking Fish `$pipestatus`) and BusyBox `netstat -lntu` [listener check][router-listeners] (`Status 0 0 0 0`, zero warnings) only when `C-01` and `C-02` pass, client `~/.ssh/config` `Include`/`Match` stanzas are trusted and LAN key login works; record USB SSD TRIM support (`L-07`) without running `fstrim`, and verify the `FW_RT-BE92U_300610240497.zip` and `148,279`-byte [PDF digests][router-verify].

- **[RT-BE92U Wi-Fi expansion][rt-be92u-wifi-expansion-report]** <span class="card-meta"><span class="meta-sep">· </span>rt-be92u-wifi-expansion-report · 1.13.0</span>

  [US edition v1.13][wifi-guide] (`1.13.0`, revised December 25, 2026; 20 PDF/UA-1 pages with 11 plots and vector schematics across 106 sources) narrows 22 designs down to [18 recommended routers and mesh kits][wifi-benchmark] across seven brands (`ASUS`, `TP-Link`, `MSI`, `GL.iNet`, `Netgear`, `Amazon eero`, `Ubiquiti UniFi`; `$127.99`–`$624.99`). Pull Ethernet first whenever only the Beelink GTR9 Pro needs lower jitter or higher sustained throughput: each RT-BE92U provides a single `10G` copper port (`10G` WAN leaves `2.5G` LAN ports unless paired with a `10G` switch), and shared-channel Wi-Fi 7 MLO wireless backhaul supports one direct same-model hop.

  For room-wide 6 GHz coverage, pages 5–6 and 9 model a second RT-BE92U as a wired Layer-2 AiMesh node (`10G` Cat6A, `2.5G` Cat5e/Cat6 or `5–1,675 MHz` MoCA 2.5 over RG-6 coax) so routing, DHCP, Strict AdGuard DoT and Lexar ES3 USB Samba shares remain consolidated on the primary gateway. Pages 8 and 18 verify [US hardware revisions and FCC grants][wifi-us-model] (`DA 26-454` 2029 waiver and `DA 26-957` Conditional Approvals); execute the reversible [`P0`–`P8` node trial][wifi-trial], run [CachyOS `mt7925` MLO/`WFDMA0` probes][wifi-cachyos] (Linux `7.4+`) and check the `1,059,269`-byte [report digest][wifi-verify].

## <a id="input-and-audio"></a>Keyboards and input

Input hardware guides and Linux HID utilities cover US mechanical keyboard and switch compatibility, UK-to-US Harmonized Tariff Schedule customs calculations, least-privilege `systemd-udevd` seat ACLs for Chromium WebHID configurators and read-only Proton joystick node diagnostics on CachyOS. Verify retail stock, active USB modes and published SHA-256 digests locally before ordering hardware or updating rules.

- **[Mechanical keyboards][mechanical-keyboards-and-accessories]** <span class="card-meta"><span class="meta-sep">· </span>mechanical-keyboards-and-accessories · Rev 57</span>

  Compare 180 accessory profiles across 14 categories, 32 assembled keyboards in five layout groups and three priced KBDfans builds for US buyers across 123 linearized PDF/UA-1 pages in [Revision 57][keyboard-guide] (`16 MB`, `13/213` automated-blocked offers marked `†`; [verify checksums][keyboard-verify]). Pages 3–22 cover battery, cable, ESD and magnetic-switch safety, single-scale layout widths, keycap/switch and Keychron Hall-effect fit, QMK/VIA/Vial/ZMK remapping and split interconnects; the Dry Studio Mecha 65 field guide (pages 99–111) covers USB activation, wireless pairing, the page 104 desk card and cross-platform key tests.

- **[PBTfans Blush buying guide][pbtfans-blush-buying-guide]** <span class="card-meta"><span class="meta-sep">· </span>pbtfans-blush-buying-guide · Rev 5</span>

  [Revision 5][blush-guide] prices a single-cart US order pairing an assembled Baby Pink Evoworks Evo75 with the genuine PBTfans Blush Base Kit (`~1.6 mm` doubleshot ABS, Cherry profile) across nine linearized PDF/UA-1 pages: `$394.00` delivered from MechMods before import charges, or `$434.88` estimated DDU landed total (`0%` keyboard duty under `HTS 8471.60.20.00`, `25.00%` cap duty `$22.00` under `HTS 8473.30.51.00` plus `$18.88` DHL fees; confirm DDP vs. DDU first), versus `$255.00` pre-duty for Bridge75 Plus or `$234.99` (`HOLIDAYSALE`) via LumeKeebs + MechMods NUT65, with **KEYGEM** (`93 IN 189/26`) warnings and [SHA-256 checks][blush-verify].

- **[Keychron and Lemokey Launcher][keychron-udev]** <span class="card-meta"><span class="meta-sep">· </span>keychron-udev · 1.8.0</span>

  [Version 1.8.0][launcher-requirements] installs `/etc/udev/rules.d/70-keychron.rules` outside chroots after verifying PID 1’s root and `systemd-udevd` (`jq`, `flock`, GNU `timeout`, `systemd-udev 258+` through `263`, Fish `4.10.1`). An `ACTION=="remove"` guard scopes `TAG+="uaccess"` seat ACLs to [Keychron (`3434`) and Lemokey (`362d`) USB HID interfaces plus six DFU bootloaders][launcher-devices] (`0483:df11`, `342d:dfa0`, `2e3c:df11`, `314b:0106`, `28e9:0189`, `3434:d000` Telink Link). Connect in **Cable** mode (`--check` and `--verify` flag Bluetooth `0005` `uhid` boards and rules `>= 73` or `92-viia.rules`), run `--self-test`, `--install` once from `1.7.x` (`exit 4` drift; `--json`, `--print-rule`, `--backups`) and `--verify` (`exit 5` on partial USB match).

- **[Proton joystick check][joystick-ignore-check]** <span class="card-meta"><span class="meta-sep">· </span>joystick-ignore-check · 1.11.1</span>

  This read-only Python `3.11+` inspector (`1.11.1`) flags keyboard and mouse HID interfaces exposed among Linux `/dev/input/js*` and `event*` joystick nodes (`FAIL` and `INCONCLUSIVE` both exit `1`, requiring no root privileges or third-party packages). It audits Steam launch options and Steam Input for Deathtrap (`310510`) by default—pass `--appid ID` for another game—and documents how [CachyOS `proton-cachyos` Wayland/SDL modes][joystick-proton] clear `SDL_GAMECONTROLLER_IGNORE_DEVICES` when `PROTON_NO_STEAMINPUT` is nonzero (`PROTON_NO_STEAMINPUT=0` or `SDL_GAMECONTROLLER_IGNORE_DEVICES_EXCEPT` preserves filtering). Record launch options, [enable `PROTON_LOG=+hid`][joystick-setup], inspect `--proton-log` (`header_complete` and `incomplete_events`) in the [winebus trace][joystick-trace] and restore settings afterward.

## Games and other devices

Platform setup manuals and container provisioners cover Apple TV 4K (`tvOS 27.3.1`) emulation and `1440p` low-latency game streaming, Proton `11.0` and native Vulkan strategy titles on CachyOS, ARM64 Debian Crostini environments and automotive head-unit firmware recovery. Back up local saves, profiles and container images off-device before applying updates.

### <a id="retroarch-on-apple-tv-4k"></a>Apple TV 4K

- **[RetroArch setup][retroarch-appletv4k]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-appletv4k · Edition 6</span>

  [Edition 6][retroarch-edition-6] (23 tagged PDF 1.7 pages) sets up RetroArch `1.22.2` on 3rd-gen Apple TV 4K (`A2737`/`A2843`; `A3593` excluded, tvOS 27). Optional `v5.8` `retroarch.cfg` sets `L3 + R3` menu, cloud sync off, `300 s` autosave (**Close Content**) and 10-slot caps; turn off **Save Configuration on Quit** before [WebDAV upload][retroarch-install] (`80`/`8080`), run `cmp` and force-quit.

- **[RetroArch per-core profiles][retroarch-configs]** <span class="card-meta"><span class="meta-sep">· </span>retroarch-configs · v5.8</span>

  The [21-page v5.8 tagged PDF 1.7 guide][core-guide] tunes seven cores (14 `.cfg`/`.opt` files). With [custom globals][core-settings], set **Integer Scale**, `run_ahead_secondary_instance = "false"`, **Don’t Overwrite SaveRAM** and **Use Global Core Options File**, [upload to `/config/<core>/`][core-install] (skip `FinalBurn Neo.opt`, avoid `Mesen (1).cfg`) and [check saves][core-saves] (`Genesis Plus GX.opt`, `Mupen64Plus-Next.opt`).

- <a id="steam-link-on-apple-tv-4k"></a>**[Steam Link streaming][pc-to-tv-game-streaming-1440p]** <span class="card-meta"><span class="meta-sep">· </span>pc-to-tv-game-streaming-1440p · Rev 23</span>

  [Revision R23][stream-guide] (20 linearized PDF/UA-1 pages) streams `2560 × 1440` `60 fps` SDR (`40 Mbit/s` HEVC) from a wired GTR9 Pro (`nftables` LAN `UDP 27031–27036`, `TCP 27036–27037`) via RT-BE92U (`_40497`, QoS off) to Steam Link `1.4.5` (`tvOS 27.3.1`, `A2843`/`A2737`/`A3593`); set BRAVIA **Enhanced** / **Game** mode, run [`dmabuf: 0` checks][stream-checks] and score `40`/`35 Mbit/s` trials.

### <a id="platform-guides"></a><a id="civilization-v-on-cachyos"></a>Strategy games on CachyOS

- **[Civilization V with Vox Populi][vox-populi-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>vox-populi-linux-guide · 5.5.1</span>

  Run [Vox Populi 5.5.1][vox-guide] (25 PDF/UA-1 pages) under Proton `11.0` (finish `5.4.x` saves on `5.4.8`). Back up saves and `Assets`, verify ten DLC folders with [`vp-check`][vox-check], install via Protontricks `1.15.2+` or Launcher `2.2.0+` (`<= 2.1.7` misordered mods), clear `Assets/DLC` modpacks and load saves via **MODS → NEXT**.

- <a id="zero-hour-reforged-on-cachyos"></a>**[Zero Hour Reforged][zero-hour-reforged-linux-guide]** <span class="card-meta"><span class="meta-sep">· </span>zero-hour-reforged-linux-guide · Rev 59</span>

  [Revision 59][zero-guide] (25 PDF/UA-1 pages) covers native CachyOS Vulkan play on `v6.0.1` and launcher `2.1.0` (`v6.0.0`/`v6.0.1` incompatible; AppImages need `extra/fuse2` or `--appimage-extract`) with `ZH_Generals` data. Back up `HotkeyProfiles/` via `fish -N` [`profile-backup.fish`][zero-backup] (`--self-test`), avoid storing files in `build-linux/ZeroHourReforged` and extract `Commands.txt`/`Sources.txt` with `pdfdetach`.

### Other devices

- **[Crostini on the Lenovo Duet 5][ry-crostini]** <span class="card-meta"><span class="meta-sep">· </span>ry-crostini · 9.0.1</span>

  Back up outside Crostini (`~/.config` default, `>= 5 GiB` free on `/` or `2 GiB` at steps 3–10) before provisioning ARM64 Debian 12/13 on the Lenovo Duet 5 (`13Q7C6`, `9.0.1`; `--upgrade-trixie` exits `2`). Tagged checkpoints validate suite and resource options; [migrate][crostini-migration] with `--from-step=1`, reopen Linux and run [`--verify`][crostini-verify].

- **[Kenwood DDX57 firmware][kenwood-ddx57-firmware-update-guide]** <span class="card-meta"><span class="meta-sep">· </span>kenwood-ddx57-firmware-update-guide · 1.3.0</span>

  [Guide 1.3.0][kenwood-guide] (10 linearized PDF/UA-1 pages) covers **DDX5707S** and **DDX57S** (`DDX5707S_10.zip`; excludes `DDX5706S`, `DDX575BT`, `DDX574BH`, `DDX573BH`, `DDX5705S`). Check page 8 after any attempt and pull USB before `<Reset>`; [match `APP`/`MCU` rows][kenwood-match] (`APP <= 220124-V1.6.*`), verify an `8–32 GB` **MBR (`dos`) FAT32** USB 2.0 drive and flash outdoors (**ARM first, MCU second**).

## Reading and collecting

Two companion US Letter reference volumes pair bibliographic edition identification and secondary-market valuation (`323` horror and ancient-Rome entries across `122` tagged `PDF 1.7` pages) with single-copy US prepress engineering and crowdfunded fulfillment tracking (`67` permanent record IDs across `44` linearized `PDF/UA-1` pages). Download both PDFs locally so internal bookmarks and cross-references work reliably.

- **[Horror and Rome in Comics][reading-collecting-horror-rome-comics]** <span class="card-meta"><span class="meta-sep">· </span>reading-collecting-horror-rome-comics · Rev 18</span>

  In [Reading & Collecting, Revision 18][reading-18] (`122` searchable tagged `PDF 1.7` pages, `24,808,798` bytes, US Letter `8.5 × 11 in` with `0.125 in` print bleed, `436` bookmarks, `2,791` internal links, `1,199` external links and `377` image placements at `>= 200 PPI`), open page 5 for horror or page 79 for ancient Rome across `323` entries under `296` titles: `Part I` (pages 4–42, `173` horror titles), `Part II` (pages 43–77, `95` priced horror hardcovers), `Part III` (pages 78–105, `46` Roman readings) and `Part IV` (pages 106–111, nine Roman hardcovers plus a `15`-edition checklist).

  Search `296` titles on pages 116–118 and `485` indexed contributors on pages 119–122. Page 45 defines `High` and `Medium` edition-identification evidence grades and separates completed auction `sale` records from `asking price`, `list price`, `preorder` and `pledge` quotes, while page 112 models dealer asks against realized auction hammer prices, buyer fees, condition and signatures; prices surveyed December 12 and re-read December 22 carry individual dates when changed, and local `sha256sum --check`, `pdfinfo` (`24,808,798` bytes, `122` pages) and `verapdf --flavour ua1` [verification checks][reading-verify] confirm archive integrity.

- **[Print Plan & Collector’s Guide][print-plan-and-collectors-guide]** <span class="card-meta"><span class="meta-sep">· </span>print-plan-and-collectors-guide · Rev 9</span>

  [Revision 9][print-guide] (`44` linearized `PDF/UA-1` pages, `439,978` bytes, `121` bookmarks and `766` internal links across `26` print vendor sources) prices a single full-color US Letter book (`119` manuscript pages plus blank page 120 = `120` interior pages on `60` leaves; enter `120` interior pages at Lulu, KDP, Smartpress and Mixam versus `124` total sides at Printivity). Page 4 details [seven verified US single-copy print rates][print-rates] (`$10.60` KDP proof, `$27.00` Blurb Magazine, `$30.99`–`$64.99` PrestoPhoto Wire-O/softcover/hardcover and `$99.00` BookBaby proof), and page 5 models the [`$3.99` Wire-O shipping break-even][print-breakeven].

  Pages 6–8 specify [prepress proof guardrails][print-prepress]: `8.75 × 11.25 in` full-bleed trim (`8.625 × 11.25 in` on KDP), spine-parallel long grain, `<= 240%` TAC `PDF/X-1a:2001` for IngramSpark/uncoated stocks versus `<= 300%` TAC `GRACoL2006_Coated1v2` for coated presses, barcode/hinge clearances, December 25 ratings and Lulu’s 30-day defect window. Pages 11–44 catalog `67` permanent crowdfunded and secondary-market horror records (`B01`–`B15`, `C01`–`C17` adding *Space Hell*, `E01`–`E22`, `F01`–`F07`, `L01`–`L04`, `P01`–`P02` with `[high]`/`[medium]`/`[low]` and `†` markers), pairing the page 12 ID lookup with the pages 30–44 index and three-file [SHA-256 checks][print-verify].

## <a id="engineering-conventions"></a>Version and file checks

Apply these portfolio-wide verification standards before running host scripts, citing printed specifications or archiving local checkouts across all 26 public repositories on `ryanmusante`. Every linked manual and configuration artifact is pinned to its audited commit SHA so offline checksums, document trees and shell preflights remain deterministic across updates.

- **Match the pinned baseline, checkout target and license terms.** All six GTR9 Pro profile repositories (`ry-install`, `ry-verify`, `cachyos-gtr9-iso`, `cachyos-tuning-audit` `7.312.0+rev.12`, `ry-dashboard` `1.9.0` and `cachyos-kvm-configuration` `7.3.0`) align to **7.312.0** alongside `gtr9-postboot-log-analysis` (`7.42.0`) and `gtr9-pro-bios-reference` (`1.12.0`). Clone `main` (`master` on `CachyOS-Live-ISO`) or check out the pinned 40-character SHA directly because older tags can target superseded releases, invoke `fish`, `bash` or `python3` explicitly since web uploads strip executable modes (`100755` → `100644`), and inspect each root `LICENSE` (`26/26` repositories: `16` `MIT`, `6` `CC BY 4.0`, `1` `CC BY 4.0` + `SIL OFL 1.1`, `2` custom notice licenses and `1` `GPL-3.0`).
- **Verify downloaded files, cryptographic digests and PDF standards.** Guides marked **PDF/UA-1** conform to ISO 14289-1:2014 accessibility tagging (`verapdf --flavour ua1`, `<Figure>` `/Alt` and `/Tabs /S`), **tagged PDF 1.7** editions ship structured document trees and bookmarks, and both `cachyos-tuning-audit` volumes use **PDF/X-4** (`GRACoL2006_Coated1v2`). Download PDFs locally for bookmarks and `pdfdetach` attachments, check `pdfinfo`/`pdffonts`, and run `sha256sum --check --strict`: 14 of 15 standalone PDF repositories (`15/16` standalone PDFs across `847` total PDF pages; `cachyos-kvm-configuration.pdf` and three `README.pdf` companions excluded) publish SHA-256 digests in `README.md`, alongside `ry-install.fish`, `ry-verify.fish`, `STATIC_SHA`, UEFI ROM and PE32 driver bodies, Asuswrt firmware archives, game installers and all 15 RetroArch `.cfg`/`.opt` manifests.
- **Run offline preflights and protect host state.** Validate companion scripts and profile syntax before touching live configuration using `fish --no-execute`, `--self-test` (`cachyos-kvm-configuration.fish`, `keychron-udev.fish` and `profile-backup.fish`), `--dry-run` (`setup.fish`) and read-only `--check` or `--verify` modes under an active UTF-8 locale (`C.UTF-8`) across Fish `3.6+` and `4.10.0`–`4.10.1`. Keep `NO_COLOR` or `--color` settings explicit when piping batch diagnostics or GNU `parallel` checks, cache privilege elevation via `sudo -v` from your regular desktop user, verify `$status` and `$pipestatus` immediately after pipelines, and never invoke user-scoped Fish, Bash or Python verifiers directly as `root`.
- **Reproduce and sanitize generated reports.** `gtr9-postboot-log-analysis` honors `SOURCE_DATE_EPOCH` across Python `3.12`–`3.14`, ReportLab `5.0+`, matplotlib `3.11+`, svglib `2.2+`, Pillow `12+`, nine static subsetted IBM Plex TrueType font files and matching `zlib` builds so identical `cachyos-bugreport.log` and `ry-verify` JSONL inputs compile byte-identical PDFs (`--brief` six-page or full analytical editions). Because generated reports embed unmasked input logs by default and JSON exports retain host metadata, pass `--no-attach`, store `0600` logs inside `0700` directories such as `~/ry-install/logs/`, and audit visible report pages plus `--json` summaries for serials, MACs or local paths before external sharing.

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
[report-guide]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.pdf
[report-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#usage
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[retroarch-edition-6]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[retroarch-install]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install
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
[tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/770c70b485e6006b0c08a827d33f7adf0eb480c2/CachyOS-Tuning-Audit_Interior.pdf
[tuning-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/770c70b485e6006b0c08a827d33f7adf0eb480c2/README.md#contents
[tuning-hardcover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/770c70b485e6006b0c08a827d33f7adf0eb480c2/CachyOS-Tuning-Audit_Hardcover.pdf
[tuning-platform]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/770c70b485e6006b0c08a827d33f7adf0eb480c2/README.md#reference-platform
[tuning-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/770c70b485e6006b0c08a827d33f7adf0eb480c2/README.md#print-setup
[tuning-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/770c70b485e6006b0c08a827d33f7adf0eb480c2/README.md#verify-the-pdfs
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
