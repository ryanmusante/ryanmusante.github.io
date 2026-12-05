# Ryan Musante · Systems Engineering

**Version 1.4.0**&nbsp;· [Changelog](CHANGELOG.md)

<a id="systems-field-notes"></a>**Reproducible Linux workstation engineering:** one CachyOS host deployed by script, audited by an independent verifier, observed live, and diagnosed from its own logs, plus the guides, references, and tools around it and for other devices.

[GitHub profile](https://github.com/ryanmusante)&nbsp;· [Website](https://ryanmusante.github.io/)&nbsp;· [All repositories](https://github.com/ryanmusante?tab=repositories)

The reference host is a Beelink GTR9 Pro (AMD Ryzen AI Max+ 395, Radeon 8060S graphics) running CachyOS. Four repositories manage it; the others cover installation media, BIOS settings, CachyOS tuning, an isolated KVM guest, local LLM inference, the home router, keyboards and Bluetooth audio, RetroArch on Apple TV 4K, Civilization V on CachyOS, Linux on a Chromebook, and car head-unit firmware updates.

**On this page:** [Start here](#start-here)&nbsp;· [CachyOS on the GTR9 Pro](#cachyos-on-the-gtr9-pro)&nbsp;· [Builds and reference guides](#builds-and-reference-guides)&nbsp;· [Network](#network)&nbsp;· [Input and audio](#input-and-audio)&nbsp;· [Games and other devices](#games-and-other-devices)&nbsp;· [Engineering conventions](#engineering-conventions)

---

## Start here

| Goal | Start with |
| :--- | :--- |
| Reproduce the GTR9 Pro workstation profile | [ry-install], then [ry-verify] after a reboot |
| Install CachyOS on a GTR9 Pro with the profile applied during setup | [cachyos-gtr9-iso], built on a configured GTR9 Pro that verifies clean with [ry-verify] at the kit's pinned release |
| Look up a firmware setting on a GTR9 Pro v2.2 board | [gtr9pro-bios-reference] |
| Turn post-boot logs into a diagnosis | [gtr9-postboot-log-analysis] |
| Audit an RT-BE92U router on stock firmware over SSH | [rt-be92u-ssh-audit] |
| Plan whole-home Wi-Fi for an RT-BE92U network | [router-WiFi-expansion] |
| Use Keychron Launcher on Linux | [keychron-udev] |
| Keep a keyboard from acting as a controller in a Proton game | [joystick-ignore-check] |
| Reconnect a Yamaha SR-C20A soundbar over Bluetooth | [reconnect-soundbar] |
| Set up RetroArch on Apple TV 4K | [retroarch-appletv4k], then [retroarch-configs] |
| Play Civilization V with Vox Populi on Linux | [vox-populi-cachyos] |
| Set up Linux on a Lenovo IdeaPad Duet 5 Chromebook | [ry-crostini] |
| Update a Kenwood DDX57 head unit | [kenwood-ddx57-firmware-update-guide] |

## CachyOS on the GTR9 Pro

Four repositories manage one CachyOS workstation as a closed loop: deploy a profile, verify it after a reboot, observe it live, and diagnose problems from the logs. The installer and the verifier release as a pair under one version number. The scripts are written for this machine, and each README lists its own requirements; ry-install exits on any CPU other than a Ryzen AI Max unless overridden.

- [ry-install] — **Deploy.** A fish script that applies the profile in one unattended, idempotent run: it upgrades the system with `pacman -Syu` and installs packages, renders the managed configuration files, rewrites the fstab, removes packages, masks and enables systemd units, and rebuilds the initramfs and boot entries.
- [ry-verify] — **Verify.** A separate, read-only fish script that regenerates every managed file in memory and compares it with the installed bytes, then checks the live kernel command line, hardware, modules, sysctls, units, logind, resolved, Wi-Fi, fstab, swap, and session state; `--verify` reports every check, and `--check` probes silently for drift.
- [ry-dashboard] — **Observe.** A read-only bash terminal monitor whose six panels (CPU, GPU, network, storage, systemd, and thermal) color profile readouts, such as the governor, EPP, and unit tallies, against the values the installer pair expects, and other readings, such as load, temperatures, and PPT draw, against fixed thresholds. It needs no sudo; ry-verify remains the audit.
- [gtr9-postboot-log-analysis] — **Diagnose.** A Python report builder that turns a `cachyos-bugreport.sh` log and a ry-verify `--verify` log, plus an optional ry-install log, into a PDF that leads with the findings, their evidence, and the fish commands they call for; `--json` adds a JSON summary. The PDF attaches the input logs, identifiers unmasked, unless built with `--no-attach`.

## Builds and reference guides

- [cachyos-gtr9-iso] — **Provision a GTR9 Pro.** A CachyOS ISO build kit, pinned to a named release of the installer pair and run on a GTR9 Pro that already verifies clean; the ISO's Calamares setup applies the profile and leaves ry-install and ry-verify on the target for maintenance.
- [gtr9pro-bios-reference] — **Find a firmware setting.** A PDF catalog of the settings in the GTR9 Pro v2.2 board's own Setup modules, decoded from the firmware image and listed menu by menu with each setting's type, values, and compiled default where one exists; menus that shared drivers supply are named but not decoded.
- [cachyos-tuning-audit] — **Weigh a tuning change.** A research brief, pinned to a named release of the installer pair, that orders proposed changes by implementation safety, from observation-only checks to decisions it treats as closed, and ranks gaming-performance candidates by expected frametime effect.
- [cachyos-kvm-configuration] — **Isolate a KVM guest.** A dependency-ordered procedure, each phase rated for risk, for building, containing, and recovering a CachyOS guest on the GTR9 Pro; the guest keeps NAT internet access but loses GitHub, blocked by DNS once its workspace is cloned, and every mutating phase states its rollback before it runs.
- [strix-halo-guide] — **Run models locally.** A fork of [hogeheer499-commits/strix-halo-guide](https://github.com/hogeheer499-commits/strix-halo-guide) on local LLM inference with Radeon 8060S graphics under Ubuntu 24.04: setup, inference backends, and benchmarks. The fork is an unmodified snapshot of 2026-07-29; the upstream repository is the maintained source.

## Network

Both projects are written for an ASUS RT-BE92U on stock Asuswrt.

- [rt-be92u-ssh-audit] — **Audit the router.** A printable PDF runbook of twenty graded SSH checks, from backdoor indicators and WAN exposure to firmware currency, DNS-over-TLS, Samba and FTP guest access, and USB SSD TRIM, each paired with a pass rule and a fix, plus four ungraded baseline items.
- [router-WiFi-expansion] — **Extend Wi-Fi coverage.** A printable PDF decision report that scores twenty mesh, router, and access-point options against one network's stated requirements, works out the backhaul, and recommends one deployment.

## Input and audio

- [keychron-udev] — **Use Keychron Launcher on Linux.** A fish script that installs a udev rule tagging Keychron and Lemokey USB devices and their DFU bootloaders `uaccess`, so the user of the active local session can configure and flash them from native Chrome, Chromium, or Edge without group membership or `MODE=` changes; its `--install` mode needs udev 258 or later.
- [joystick-ignore-check] — **Hide a keyboard from games.** A read-only Python check that finds keyboards and mice Linux reports as joysticks, checks the two Steam settings that hide them from a Proton game, prints the launch option, and proves the result from Proton's own log.
- [reconnect-soundbar] — **Reconnect a soundbar.** A fish script, run by a systemd user unit, that reconnects one trusted Yamaha SR-C20A, whose Bluetooth address is set in the script, over A2DP once at login, when the systemd user manager starts; with lingering on, it runs at boot instead, which can be too early for A2DP.

## Games and other devices

### RetroArch on Apple TV 4K

Both companion repositories target the Apple TV 4K (3rd generation) and release in lockstep under one version number.

- [retroarch-appletv4k] — **Set up RetroArch.** The setup guide and a baseline `retroarch.cfg`: installation, file transfers, systems and BIOS, controllers, configuration, shaders, troubleshooting, and WebDAV backups of the storage tvOS can purge.
- [retroarch-configs] — **Tune each core.** Overrides (`.cfg`) and core options (`.opt`) for individual libretro cores, from NES and Genesis to arcade and Nintendo 64, with per-game override and overclocking notes.

### Civilization V on CachyOS

- <a id="platform-guides"></a>[vox-populi-cachyos] — **Play Civilization V with Vox Populi.** A guide to running the mod, which needs every expansion and DLC, through Steam and Proton on CachyOS without a terminal: installation, first launch, settings, other mods, multiplayer, updates, removal, and troubleshooting, with notes for other distributions; a PDF copy carries the same text.

### Other devices

- [ry-crostini] — **Set up a Chromebook.** A bash bootstrap for the Lenovo IdeaPad Duet 5 (ARM64 only) that turns a fresh Crostini Debian container into a configured desktop, gaming tools included, in one unattended run; every step is checkpointed, so a re-run resumes where it stopped.
- [kenwood-ddx57-firmware-update-guide] — **Update a car head unit.** A PDF guide to checking and updating the APP and MCU firmware of a Kenwood DDX57 (DDX5707S and DDX57S) from a USB drive, with drive preparation on Linux, macOS, or Windows.

## Engineering conventions

- **Independent verification.** For the workstation profile, deployment and audit are separate programs: the verifier carries its own copy of the installer's file generators, regenerates the expected files, and compares bytes instead of trusting the installer's report.
- **Least privilege.** User-run scripts start as the normal user and call sudo only for system changes and privileged reads; the dashboard, the report builder, the joystick check, and the soundbar script never need it.
- **Documented behavior.** Every README explains what the project covers and how to use it, and every command-line tool documents its requirements and options.
- **Versioned releases.** Every original project carries a version number and a changelog; the installer pair and the RetroArch pair release in lockstep, and derived kits and briefs pin the installer-pair release they target, which can trail the current pair.
- **Verifiable documents.** The BIOS catalog, router runbook, Wi-Fi report, and Kenwood guide publish SHA-256 checksums for their PDFs, and the post-boot report's PDF and JSON summary are byte-identical when rebuilt from the same inputs under the same file names, with the same fonts, library versions, and zlib build.
- **Safe re-runs.** ry-install, keychron-udev, and ry-crostini are idempotent, and ry-crostini also resumes where it stopped; the ISO kit's `setup.fish` refuses to replace an existing build tree unless given `--force`, which also skips its version-lockstep check and ry-verify gate.

---

[All repositories](https://github.com/ryanmusante?tab=repositories)&nbsp;· [Source for this index](https://github.com/ryanmusante/ryanmusante.github.io)

This index is MIT-licensed ([LICENSE](https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE)); each linked repository states its own license, if any.

[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[gtr9pro-bios-reference]: https://github.com/ryanmusante/gtr9pro-bios-reference
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[strix-halo-guide]: https://github.com/ryanmusante/strix-halo-guide
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[router-WiFi-expansion]: https://github.com/ryanmusante/router-WiFi-expansion
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[reconnect-soundbar]: https://github.com/ryanmusante/reconnect-soundbar
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[vox-populi-cachyos]: https://github.com/ryanmusante/vox-populi-cachyos
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
