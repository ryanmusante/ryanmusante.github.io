# Project changelog

<a id="changes-for-ryanmusantegithubio"></a>[Return to the project index](README.md)

This history of the project index follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and uses Pacific dates. Version 1.4.0 assigned release numbers to 1.0.0–1.3.0 using their original commit dates. Four groups of releases each share a commit—1.5.0–1.5.2, 1.7.1–1.7.2, 1.8.3–1.8.5 and 1.8.7–1.8.10.

**Earlier releases** [2.0.x](#200---2026-12-27) [1.9.x](#199---2026-12-27) [1.8.x](#1810---2026-12-23) [1.7.x](#172---2026-12-07) [1.6.x](#160---2026-12-06) [1.5.x](#152---2026-12-06) [1.4.x](#140---2026-12-05) [1.3.x](#130---2026-11-26) [1.2.x](#120---2026-11-25) [1.1.x](#110---2026-11-23) [1.0.x](#100---2026-11-21) [Before 1.0](#before-100)

## [Unreleased]

## [2.0.0] - 2026-12-27

### Added <a id="added-in-200"></a>

- Added structured `2400 × 1260` Open Graph image dimensions (`path`, `width` and `height`) in `_config.yml`, Schema.org `ImageObject` metadata (`version: "2.0.0"`) in `head_custom.html`, symmetric `MIT license` navigation on `404.md` and `#verify-the-pdf` verification links in [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/b371e772a89245dfcc54bef5e1958848ed281415/README.md#verify-the-pdf).

### Changed <a id="changed-in-200"></a>

- Re-pinned three updated `2026-12-27` repositories across this index and [`ryanmusante`](https://github.com/ryanmusante/ryanmusante) (`REV 2.0.0`, following `1.9.9` commits [`15da0fa`](https://github.com/ryanmusante/ryanmusante/commit/15da0fae9aacacc35dbba0531290fd97795d8e35) and [`833c356`](https://github.com/ryanmusante/ryanmusante/commit/833c356760bec3b6cd85fd20bba481e6955bd67d)): [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/b371e772a89245dfcc54bef5e1958848ed281415) (`1.13.0`, vector Strix Halo cover `<Figure>`, page 54 `GTRPR09` ID-shift and v2.2 CPM `$A26` `00:03.2` reset notes, `AMD-SB-7055` `RDSEED` and page 33 non-ErP/USB4 guidance), [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/b324e679a8967ad72dec257575be3e51ab9834a9) (`7.312.0+rev.12` platform integration edition, 271 bookmarks, `<= 240%` TAC, Chapter 12 `§12a.1`–`§12a.5` UEFI, live-ISO chroot, KVM enclave and 21-check log triage with four 306 ppi CMYK 3D CAD figures) and [`joystick-ignore-check`](https://github.com/ryanmusante/joystick-ignore-check/tree/780deb42842b57d641e251b992198122da903764) (`1.12.0`, eight-suite parallel `--self-test`, concurrent `sdl2-compat` probes, `--json=short` `--udev-db` imports, Snap Steam discovery and `GE-Proton`/`proton-cachyos-*` matching).
- Standardized uniform per-card prose density (`93–101` alphanumeric / `93–104` rendered words across all 23 project cards and four checklist items, plus `48–53` words across all seven domain callouts) and uniform per-row density (`31–35` alphanumeric / `32–37` rendered words across all 26 profile rows) without cutting operational safeguards, normalized single-token card release badges across all 23 projects (`7.312.0+rev.12` on `cachyos-tuning-audit`), clarified `ry-dashboard` space- and `=`-separated `--log` options and `LICENSE` notice classifications, upgraded `social-card.png` to 2× Retina `2400 × 1260` (`300 DPI`, 6× supersampled from `7200 × 3780` with Inter Display, Roboto Mono, nine-pin BGA bus alignment and unclipped solder vias), regenerated 16×-supersampled `apple-touch-icon.png` (`326 DPI` squircle-concentric reticle), aligned the inline SVG favicon’s Pin-1 fiducial and crosshair ticks, and bumped `head_custom.html` cache-busters to `?v=2.0.0`.

### Fixed <a id="fixed-in-200"></a>

- Eliminated two-card length inflation in **Networking** and **Reading and collecting**, separated the lower telemetry channel (`y=331`) from the `y=315` datum rail and balanced eyebrow/strip tolerances in `hero-blueprint.svg`, raised `--comment` (`#98c0d9`) above `7.0:1` WCAG AAA across hover surfaces, cleared remaining `linear-gradient` and `box-shadow` styles under `forced-colors: active` plus `< 20rem` `#page-not-found` indicator specificity in `project.css`, aligned `404.md` to `ISO 14289-1:2014`, and recorded commits [`8d10fa4`](https://github.com/ryanmusante/ryanmusante.github.io/commit/8d10fa4677cc9ec67d5c4c25f575e91fe48d4af9) and [`20d40ff`](https://github.com/ryanmusante/ryanmusante.github.io/commit/20d40ffa62a8e4993454172dd666f98015cee6ce) for version 1.9.9.

## [1.9.9] - 2026-12-27

### Added <a id="added-in-199"></a>

- Added framed domain scope callouts (`h2 + p`) across all seven index sections, deep links to `#contents` and `#reference-platform` in [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/770c70b485e6006b0c08a827d33f7adf0eb480c2), `#check-index`, `#optional-ssh-snapshot` and `#verify-the-pdf` in [`rt-be92u-ssh-audit`](https://github.com/ryanmusante/rt-be92u-ssh-audit/tree/ab20794662c1c7d3428ef79d959a4224afcaeb88), `#run-a-reversible-trial`, `#check-the-us-model-before-ordering` and `#verify-the-document` in [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09), `#verify-the-download` in [`mechanical-keyboards-and-accessories`](https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/3653dc8bbc02613216d372ddec97f44dbd7d5dd4), `#verification` in [`reading-collecting-horror-rome-comics`](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/7d8056d9122dfe992be681246ba950dd2b92b616) and `#check-the-break-even-price`, `#prepress-guardrails-before-approving-a-proof` and `#verify-the-download` in [`print-plan-and-collectors-guide`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/44745297dbb185f6bedc4222e86c47f544a0b2ec).
- Added offline shell preflight guidance (`fish --no-execute`, `--self-test` and `--dry-run`) in **Version and file checks**, `<link rel="me" href="https://www.linkedin.com/in/ryan-musante">` in `head_custom.html` and two bilateral middle telemetry modules (`TUNING BOOK · R12` and `INPUT & STREAMING`) across all 14 Strix Halo SoC pins in `hero-blueprint.svg`.

### Changed <a id="changed-in-199"></a>

- Re-pinned [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/770c70b485e6006b0c08a827d33f7adf0eb480c2) to its latest `2026-12-27` Cover 3 hardcover reissue (`770c70b485e6006b0c08a827d33f7adf0eb480c2`, `7.312.0+rev.12`, 208-page PDF/X-4 interior with 262 bookmarks and 872 index references across 211 entries, `19.62 × 12.60 in` `0.62 in`-spine hardcover spread and 27 December `znver4` `7.4.0-6` versus 26 December `7.4.0-3` EAC kernel checks).
- Balanced prose density across all seven index sections, lead callouts, cards and paragraphs (`~445–485` words per section) and all four tables (`8`, `6`, `7` and `5` rows) in [`ryanmusante`](https://github.com/ryanmusante/ryanmusante) (`REV 1.9.9`), regenerated supersampled `social-card.png` and `apple-touch-icon.png`, and bumped `head_custom.html` cache-busters to `?v=1.9.9`.

### Fixed <a id="fixed-in-199"></a>

- Replaced the removed `#find-a-procedure` anchor in `cachyos-tuning-audit` (`8f9f1560`) with live `#contents` and `#reference-platform` headings at `770c70b4`, and split multi-part **Networking** and **Reading and collecting** cards into balanced two-paragraph entries matching the workstation card cadence.
- Generalized `h2#version-and-file-checks` checklist selectors in `project.css` to support lead paragraphs (`h2 + p + ul`) across screen, `forced-colors: active` and `@media print`, added `CanvasText` borders to `h2 + p` callouts under `forced-colors: active`, resolved Kramdown shortcut-link parsing on nested bracket tokens in **Keyboards and input**, and recorded commit [`a9572df`](https://github.com/ryanmusante/ryanmusante.github.io/commit/a9572df70d64ec0dd8b9cd78721c1b9829be74bc) for version 1.9.8.

Source commits · [8d10fa4](https://github.com/ryanmusante/ryanmusante.github.io/commit/8d10fa4677cc9ec67d5c4c25f575e91fe48d4af9) · [20d40ff](https://github.com/ryanmusante/ryanmusante.github.io/commit/20d40ffa62a8e4993454172dd666f98015cee6ce)

## [1.9.8] - 2026-12-27

### Added <a id="added-in-198"></a>

- Linked the [`CachyOS-Live-ISO`](https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df) upstream builder fork (`8881bd4b`, pinned by `cachyos-gtr9-iso`’s 17-file `STATIC_SHA`) so the index accounts explicitly for all 26 public repositories on `ryanmusante` (`23` indexed first-party projects, this index, the [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) and the ISO builder fork).
- Linked the two-volume PDF/X-4 hardcover edition of [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/8f9f1560bf843a7a969500c193696d009d0bebb2) (`CachyOS-Tuning-Audit_Interior.pdf`, `CachyOS-Tuning-Audit_Hardcover.pdf`, `#find-a-procedure`, `#verify-the-pdfs` and `#print-setup`), Linux verification notes in [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/12fa94192a91631a5bc7a86ef6da972d89278749/README.md#interpret-the-linux-checks), read-only Fish host and Wayland `dmabuf: 0` checks in [`pc-to-tv-game-streaming-1440p`](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks), `APP`/`MCU` row matching in [`kenwood-ddx57-firmware-update-guide`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair) and the seven-rate single-copy table in [`print-plan-and-collectors-guide`](https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges).

### Changed <a id="changed-in-198"></a>

- Re-pinned seven updated first-party repositories to their latest `2026-12-26`–`2026-12-27` commits and synchronized all project metadata: [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/8f9f1560bf843a7a969500c193696d009d0bebb2) (`7.312.0` Book Revision 12 / `7.312.0+rev.12`, 208-page PDF/X-4 interior with 262 bookmarks, Cover 3 hardcover spread, `linux-cachyos` `7.4.0-6` package checks, `TSA` / DCN / user-unit post-boot log reconciliation, page 208 reboot checklist and root `LICENSE`), [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/12fa94192a91631a5bc7a86ef6da972d89278749) (`1.12.0`, linearized 100-page PDF/UA-1 catalog, `◆ CHANGE` / `▲ TUNE` / `● KEEP` markers, **AGESA 1.0.0.2b** attribution for `GTRPR09`, `GTRP112` `RDSEED` scope, page 33 `Ac Power Loss Options`, pages 98–100 Linux/`systemd-pcrlock`/`SecureBootRecovery.efi` guidance and SPDX `CC-BY-4.0` `LICENSE`), [`pbtfans-blush-buying-guide`](https://github.com/ryanmusante/pbtfans-blush-buying-guide/tree/0c01394882d274a4855b70fd2567f83b91b4b6af) (`Rev 5`, linearized nine-page PDF/UA-1 guide with `$434.88` estimated DDU landed total under `HTS 8473.30.51.00`, `$234.99` `HOLIDAYSALE` two-order route, US tariff-free Divinikey deskmats, **KEYGEM GmbH** `93 IN 189/26` insolvency and **Vala Supply** warnings and CachyOS WebHID `udev` notes), [`keychron-udev`](https://github.com/ryanmusante/keychron-udev/tree/914237086b28cd3379ac16b6f0fcfeec0bc304f9) (`1.8.0`, six USB DFU bootloader IDs including `314b:0106`, `28e9:0189` and `3434:d000`, `ACTION=="remove"` fast-skip guard, `--action=change`, conflict scanning, Bluetooth `0005` `uhid` detection, `--self-test`, `--print-rule`, `--backups` and `--json`, tested through Fish `4.10.1` and `systemd-udev 263`), [`pc-to-tv-game-streaming-1440p`](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/tree/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4) (`Rev 23` / `R23`, linearized 20-page PDF/UA-1 guide for `tvOS 27.3.1`, `ry-install` `7.312.0` `nftables` LAN discovery ports, RT-BE92U `_40497` Traditional QoS caveats, Sony HDMI **Enhanced format** and KDE Wayland PipeWire `dmabuf: 0` checks), [`kenwood-ddx57-firmware-update-guide`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/tree/0cdff5efbb00c073e7749535b32f7df7b11e2c1e) (`1.3.0`, linearized 10-page PDF/UA-1 guide adding `DDX57`-prefix sibling exclusions, single-partition MBR FAT32 checks across Linux/macOS/Windows and pre-`<Reset>` USB removal) and [`print-plan-and-collectors-guide`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/44745297dbb185f6bedc4222e86c47f544a0b2ec) (`Rev 9`, linearized 44-page PDF/UA-1 guide expanding to 67 records with `C17 · Space Hell`, page 12 record ID lookup, prepress grain/TAC/`PDF/X-1a` diagrams and pages 30–44 index).
- Reconciled and re-wired all ten root files retained on `main` across GitHub web uploads (`404.md`, `CHANGELOG.md`, `LICENSE`, `README.md`, `_config.yml`, `apple-touch-icon.png`, `head_custom.html`, `project.css`, `robots.txt` and `social-card.png`), regenerated `social-card.png` (`REV 1.9.8`, `26 PUBLIC REPOSITORIES`) and `apple-touch-icon.png` (`#537e9c` reticle frame clearing `4.30:1` WCAG 2.2 SC 1.4.11), restored `title` + `tagline` branding and `/404.html` blueprint header styling (`?v=1.9.8`), and updated **Version and file checks** (`26/26` repositories now publish a `LICENSE` file, and `14/15` standalone PDF guide repositories—`15/16` standalone PDFs across `847` total PDF pages—publish SHA-256 checksums).

### Fixed <a id="fixed-in-198"></a>

- Replaced the removed `cachyos-tuning-audit.md` anchors with live `7.312.0+rev.12` PDF and `README.md` targets, corrected `cachyos-kvm-configuration.pdf` from `PDF/UA-1` to `PDF` (matching its untagged `PDF 1.7` structure), updated `keychron-udev` upgrade guidance so `1.7.x` users run `--install` once to clear `1.8.0` rule drift (`exit 4`), isolated the `< 24rem` hero container query from expanding compact secondary headers on `CHANGELOG.md` and `404.md`, and recorded commit [`4e1b242`](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e1b242ab36d2b3ecd13643c585f825c082f4915) for version 1.9.7.

Source commit · [a9572df](https://github.com/ryanmusante/ryanmusante.github.io/commit/a9572df70d64ec0dd8b9cd78721c1b9829be74bc)

## [1.9.7] - 2026-12-25

### Added <a id="added-in-197"></a>

- Appended a release cache-buster (`?v=1.9.7`) to `project.css` in `head_custom.html`, added an inline fallback metadata separator (`span.meta-sep`) across all 23 project cards for GitHub’s class-stripping Markdown viewer and Reader Mode, and linked `https://ryanmusante.com` in Schema.org `sameAs` and `_config.yml` `social.links`.

### Changed <a id="changed-in-197"></a>

- Restored the strict six-file root layout in `ryanmusante.github.io` and two-file root layout in the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) (`REV 1.9.7`, following commit [`ddc0cd1`](https://github.com/ryanmusante/ryanmusante/commit/ddc0cd1f0ec992fd0012707269a4c617bff58fa6)), replaced asymmetric per-row `[notes]` links in `ryanmusante/README.md` with symmetric domain-heading deep links across all six numbered sections, and promoted `span.card-meta { display: block }` into the unscoped base stylesheet.

### Removed <a id="removed-in-197"></a>

- Removed the five extra files introduced in `1.9.6` (`404.md`, `apple-touch-icon.png`, `robots.txt` and `social-card.png` from `ryanmusante.github.io`, plus `LICENSE` from `ryanmusante`) along with their `_config.yml`, `head_custom.html` and `#page-not-found` stylesheet references, and removed redundant repository slugs from the `ry-install`, `ry-verify` and `ry-dashboard` card headers.

### Fixed <a id="fixed-in-197"></a>

- Eliminated inline title concatenation across all 23 project cards, scoped Schema.org `ProfilePage` JSON-LD strictly to `/` (`page.url == "/"`), raised `--rule` (`#537e9c`), card/table vertical dividers and all `@media print` structural borders above WCAG 2.2 SC 1.4.11 (`>= 3.0:1`), restored the `ryanmusante` no-`LICENSE` note in **Version and file checks**, corrected the version 1.9.5 commit URL to [`ec606c5`](https://github.com/ryanmusante/ryanmusante.github.io/commit/ec606c5a2bc13431652767336a4b350eb1d18fb8) and recorded commit [`e8c8760`](https://github.com/ryanmusante/ryanmusante.github.io/commit/e8c87604377811ec967be4907f4214f535428c96) for version 1.9.6.

Source commit · [4e1b242](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e1b242ab36d2b3ecd13643c585f825c082f4915) (uploaded via GitHub’s web UI, which retained `404.md`, `apple-touch-icon.png`, `robots.txt` and `social-card.png` on `main`; reconciled in `1.9.8`).

## [1.9.6] - 2026-12-25

### Added <a id="added-in-196"></a>

- Enabled `jekyll-sitemap` alongside `author` and `social` metadata in `_config.yml`, added `<meta name="color-scheme" content="dark">`, `<link rel="me">` identity verification tags (`github.com/ryanmusante` and ORCID `0009-0005-6764-258X`) and Schema.org `ProfilePage` / `Person` JSON-LD structured data to `head_custom.html`, and briefly introduced `404.md`, `robots.txt`, `apple-touch-icon.png`, `social-card.png` and a profile `LICENSE` file (removed in `1.9.7` to preserve the six-file and two-file root layouts).
- Added `@media screen and (prefers-contrast: more)` accessibility rules and defensive Markdown `<table>` styles to `project.css`, release metadata (`span.card-meta`) on every project card, Keep a Changelog `1.1.0` `/compare/` reference links across all tagged releases and ISO 14289-1:2014 (PDF/UA-1) versus ISO 32000-1 (PDF 1.7) guidance in **Version and file checks**.

### Changed <a id="changed-in-196"></a>

- Consolidated `:root` surface and border custom properties (`--paper-elev`, `--panel`, `--accent-soft`, `--rule` and `--border-strong`) across `project.css`, normalized intermediate font weights to standard OpenType `600` and `700` steps, harmonized the **Networking** heading (`#networking` while preserving `#network`) and noted Fish `4.x` (`4.10.0`) compatibility plus CachyOS `7.3.9`–`7.3.10` kernel mirror checks.
- Synchronized the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) (`REV 1.9.6`) with immutable reviewed commit SHAs, aligned `01–02` row ordering and a dedicated **Architecture Index & Profile Repositories** table accounting explicitly for all 25 public repositories.

### Removed <a id="removed-in-196"></a>

- Removed `CNAME` from `_config.yml` `exclude:`, stripped redundant `"Rev R22"` / `"Revision R22"` prefixing in favor of `Rev 22` / `Revision 22` (`R22`), removed collapsed multi-space ASCII padding and duplicate inline `font-family` strings from `hero-blueprint.svg` and replaced self-competing `!important` heading overrides with clean root-scoped specificity.

### Fixed <a id="fixed-in-196"></a>

- Raised seven translucent `rgba(...)` pill and safety-hazard borders in `project.css` (`.stop` reboot callout, navigation and section number badges and Keep a Changelog `+ Added`, `~ Changed`, `✓ Fixed` and `− Removed` category pills) above `3.20:1` to clear WCAG 2.2 SC 1.4.11 (`>= 3.0:1`), hardened `.skip-to-main` focus visibility (`z-index: 100`), declared `color-scheme: light` in `@media print`, unified `<tspan>` title coordinates and `140px = 140px` bilateral node symmetry in `hero-blueprint.svg` and recorded commit [`ec606c5`](https://github.com/ryanmusante/ryanmusante.github.io/commit/ec606c5a2bc13431652767336a4b350eb1d18fb8) for version 1.9.5.

Source commit · [e8c8760](https://github.com/ryanmusante/ryanmusante.github.io/commit/e8c87604377811ec967be4907f4214f535428c96)

## [1.9.5] - 2026-12-25

### Changed <a id="changed-in-195"></a>

- Raised structural card, banner, code, navigation and pill borders across `project.css`, `head_custom.html` and the companion `hero-blueprint.svg` to clear WCAG 2.2 non-text UI contrast (`>= 3.0:1` under 1.4.11 across both GitHub Dark `#0d1117` and Light `#ffffff` surfaces) while elevating subheading `//` markers (`#96bed7`) and SVG coordinate labels (`#95bad2` and `#b4cadb`) above `7.0:1` WCAG AAA.
- Aligned `reading-collecting-horror-rome-comics` format descriptions to its primary specification (`122 tagged PDF 1.7 pages`), refined `hero-blueprint.svg` node telemetry to `13/14 PDFs · SHA256` with exact `33px` bilateral PCB bus symmetry, clarified `0644` versus `0755` executable-bit guidance in **Version and file checks** and used `Mesen (1).cfg` for the WebDAV duplicate-upload example.

### Fixed <a id="fixed-in-195"></a>

- Raised the dual-cap hero deck container threshold from `46rem` to `50rem` so the index’s repeating `6rem` Vernier scale always renders at least one complete cycle (`>= 102px` `content-box`), vertically aligned `.anchor-heading` permalink icons with padded `<h2>` and `<h3>` text baselines, enforced a `24px` minimum target height on changelog range pills and added `CanvasText` borders to changelog and checklist containers under `forced-colors: active`.
- Pointed the `Earlier releases` `[1.9.x]` quick-jump pill to the top of the `1.9.x` series (`#195---2026-12-25`), removed spaces around the introductory em-dash and recorded commit [713b4e8](https://github.com/ryanmusante/ryanmusante.github.io/commit/713b4e89b036100a08356a3b0e382254b39a2665) for version 1.9.4.

Source commit · [ec606c5](https://github.com/ryanmusante/ryanmusante.github.io/commit/ec606c5a2bc13431652767336a4b350eb1d18fb8)

## [1.9.4] - 2026-12-25

### Added <a id="added-in-194"></a>

- Linked the hierarchical table of contents (`#toc`) and three-part reference index (`#index`) in `cachyos-tuning-audit` alongside the CachyOS `mt7925` MLO and `WFDMA0` fieldwork section (`#field-notes-for-cachyos`) in `rt-be92u-wifi-expansion-report`.

### Changed <a id="changed-in-194"></a>

- Re-pinned [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/384fc136c14e1f50ac8e9a5f383482d02ce39ba2) (`7.312.0`, native Markdown tables, uniform `0a`–`13c` section numbering, `#toc` and `#index`) and [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09) (`1.13.0` and US edition `v1.13`, native Markdown path thresholds and Linux `7.4+` `mt7925` `WFDMA0` TX-stall notes) to their latest `2026-12-25` commits, and synchronized the companion [`ryanmusante` profile repository](https://github.com/ryanmusante/ryanmusante) (`REV 1.9.4` blueprint header and deep links to `#toc`, `#index`, `#curated-18-router-multi-brand-benchmark` and `#field-notes-for-cachyos`).

### Fixed <a id="fixed-in-194"></a>

- Updated `wifi-expansion-report-v1.13.pdf` page references from `v1.12.1` pagination (`page 5` and `page 17`) to `v1.13` pagination (`pages 5–6` for Ethernet, MoCA 2.5 and 6 GHz backhaul; `pages 8 and 18` for US FCC Covered List rules, `DA 26-454` and `DA 26-957`).
- Recorded commit [cf9d422](https://github.com/ryanmusante/ryanmusante.github.io/commit/cf9d4221b00781d993fe28eec0eb5977980c38bc) for version 1.9.3.

Source commit · [713b4e8](https://github.com/ryanmusante/ryanmusante.github.io/commit/713b4e89b036100a08356a3b0e382254b39a2665)

## [1.9.3] - 2026-12-25

### Added <a id="added-in-193"></a>

- Added a sculpted `116px` (`7.25rem`) multi-die systems-architecture blueprint deck on the index and a `72px` (`4.5rem`) ledger header bar on the changelog (`--art-hero-left`, `--art-hero-rail` and `--art-hero-right` depicting the dual-CCD Ryzen AI Max+ 395 and 40-CU Radeon 8060S `gfx1151` package, four-lane 45-degree differential PCB traces, calibrated Vernier millimeter rail, 6 GHz and Wi-Fi 7 MLO RF phase arcs, logic-analyzer waveform, 10GbE transceiver and verification shield), six domain section vector icons (`--ico-cpu`, `--ico-iso`, `--ico-net`, `--ico-kbd`, `--ico-media` and `--ico-book`) and a standalone `1200 × 356` `hero-blueprint.svg` architectural schematic plus `7.312.0` lockstep callout in the companion [`ryanmusante` profile repository](https://github.com/ryanmusante/ryanmusante).
- Linked the 18-router multi-brand benchmark section (`#curated-18-router-multi-brand-benchmark`) in `rt-be92u-wifi-expansion-report`.

### Changed <a id="changed-in-193"></a>

- Re-styled the index and changelog surfaces onto a deeper `#0b131b` dark-blueprint palette (matching `head_custom.html` `theme-color` and favicon base), framed `<h2>` section banners, elevated individual project specification cards with vertical title-to-detail dividers and hover telemetry rails, framed section lead callouts and pill-badged Keep a Changelog category headers (`+ Added`, `~ Changed`, `✓ Fixed` and `− Removed`).
- Re-pinned three updated repositories to their latest `2026-12-25` commits and synchronized **Version and file checks**: [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/602ec1df258a755d00004e509a6458e5543ef89f) (`7.312.0`, byte parity across all 18 generated files totaling `6,314 B`, Linux `7.3.0`–`7.3.10` and `7.4-rc` `gfx1151` second-pipe GPU-hang resolution in `7.4.0+` and `7.3.11`, DCN `0x08000800` display-sleep resets and 40 source-rated gaming levers `G-1`–`G-40`, aligning all six GTR9 Pro profile repositories to `7.312.0`), [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/79d456626516354692399b592973fb352f128fd0) (`1.13.0` and US edition `v1.13`, `wifi-expansion-report-v1.13.pdf` benchmarking 18 recommended routers across seven brands from `$127.99` to `$624.99` with `DA 26-454` and `DA 26-957` US FCC compliance checks) and [`zero-hour-reforged-linux-guide`](https://github.com/ryanmusante/zero-hour-reforged-linux-guide/tree/53afa5c4caeb7242db51e67f773543f0a70e6a1e) (Revision 59, native CachyOS Vulkan guide through `v6.0.1` and launcher `2.1.0`, `extra/fuse2` or `--appimage-extract` Type-2 AppImage execution, `v6.0.0` versus `v6.0.1` multiplayer incompatibility and `HotkeyProfiles/` support plus 15-check `--self-test` in `profile-backup.fish`).

### Fixed <a id="fixed-in-193"></a>

- Cleared all six ID-scoped domain section vector backgrounds under `@media screen and (forced-colors: active)` and preserved domain icons across `375px` mobile viewports down to `19rem`.
- Recorded commit [afdc4eb](https://github.com/ryanmusante/ryanmusante.github.io/commit/afdc4eb49f3d3f09dec4f4862268a8127f77f6ac) for version 1.9.2.

Source commit · [cf9d422](https://github.com/ryanmusante/ryanmusante.github.io/commit/cf9d4221b00781d993fe28eec0eb5977980c38bc)

## [1.9.2] - 2026-12-25

### Added <a id="added-in-192"></a>

- Documented explicit `main` or pinned-commit checkouts (avoiding superseded repository tags) and explicit `fish`, `bash` or `python3` interpreter invocation for `0644` web-uploaded scripts in **Version and file checks**; per-`HOME` lock scope, `C.UTF-8` entry regeneration and four-boot-file plus `/etc/fstab` backup scope in `ry-install`; silent exit `3` when `--check` runs as root in `ry-verify`; required `--compare PATH` arity in `gtr9-postboot-log-analysis`; `LC_ALL=C` ASCII border fallback and `--log [PATH]` recording in `ry-dashboard`; separate normal and DFU USB enumeration in `keychron-udev`; and `PROTON_NO_STEAMINPUT=0` versus `sdlinput` plus optional `--proton-log [PATH]` behavior in `joystick-ignore-check`.
- Mirrored Keep a Changelog category prefixes (`+`, `~`, `✓` and `−`) and a monochrome `▲` safety-stop hazard marker into `@media print` so black-and-white laser printouts preserve visual differentiation across all 49 changelog subsections and the installer’s reboot warning.

### Changed <a id="changed-in-192"></a>

- Isolated the masthead’s repeating Vernier scale inside `content-box` (`padding-inline: 12.5rem`) while painting both `12.5rem` schematic end-caps in `border-box`, and raised the single-cap threshold from `28rem` to `32rem` so at least one full `64px` major-tick cycle appears whenever both caps render and zero Vernier ticks bleed behind the left IC die or PCB traces.
- Re-engineered the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) into two-column domain tables (`Repository & Release` and `Engineering Role & Primary Artifacts`) with direct links to primary scripts and PDFs, eliminating horizontal table overflow inside GitHub’s narrow profile column.

### Fixed <a id="fixed-in-192"></a>

- Removed opaque `#0d161e` background rectangles from the masthead and footer SVG schematics and split the footer datum line into two outer gradients (`calc(50% - 2.35rem)`), eliminating dark rectangular cutouts across the top radial glow and blueprint micro-grid.
- Restored link color inheritance and underline propagation on linked `<code>` tokens (`a[href] code`) across screen, print and `forced-colors` modes, aligned `.anchor-heading` permalink icons to the first line of wrapped headings (`height: 1.3em`), removed dead `< 16rem` anchor-width rules and neutralized Just the Docs’s `.main-content a` `overflow: hidden` clipping.
- Recorded commit [c86549c](https://github.com/ryanmusante/ryanmusante.github.io/commit/c86549c22c81f112812b3cf743a49c9fa612e6df) for version 1.9.1.

Source commit · [afdc4eb](https://github.com/ryanmusante/ryanmusante.github.io/commit/afdc4eb49f3d3f09dec4f4862268a8127f77f6ac)

## [1.9.1] - 2026-12-25

### Added <a id="added-in-191"></a>

- Linked the CachyOS Proton and Wayland joystick filter notes (`#proton-and-cachyos`), Keychron WebHID and DFU device IDs (`#devices-covered`), KVM Fish companion workflow (`#using-the-fish-companion`), Vox Populi `vp-check` verification (`#check-an-installation`), CachyOS tuning audit host and 33-candidate gaming sections (`#host` and `#gaming`) and Zero Hour `profile-backup.fish` (`#back-up-and-restore-a-profile`).
- Added aspect-ratio-locked multi-layer inline SVG schematics to `project.css` and refined the eight-pin silicon-die reticle favicon in `head_custom.html`: a three-layer masthead (left octagonal IC die and 45-degree differential PCB traces, repeating calibrated Vernier scale rail and right synchronous telemetry transceiver), circuit-node project markers, a centered diamond footer termination medallion and semantic Keep a Changelog category indicators (`+`, `~`, `−` and `✓`) plus a clean `[Unreleased]` status pill.

### Changed <a id="changed-in-191"></a>

- Expanded operational safeguards across the catalog: `XBOOTLDR` and lock exit `5` in `ry-install`; `~/ry-install` mode gates and `RY_INSTALL_SKIP_HARDWARE_CHECK=1` in `ry-verify`; `--brief` and `SOURCE_DATE_EPOCH` in `gtr9-postboot-log-analysis`; `60 × 20` TTY and `TERM=dumb` preflight behavior in `ry-dashboard`; v2.2 RTL8127 versus v1 E610 board scope in the BIOS reference; `7.176.0`–`7.308.x` recovery-copy warnings in the tuning audit; `CVE-2026-99312` host kernel floors and Squid TCP `443` allowlisting in KVM; forensic no-factory-reset and BusyBox `Status` checks in the router SSH audit; single `10G` port and single-hop MLO limits in the Wi-Fi report; `$394.00` versus `$255.00` single-store totals and split-spacebar exclusions in the Blush guide; USB data-cable mode in `keychron-udev`; `PROTON_NO_STEAMINPUT=1` behavior and `INCONCLUSIVE` exit `1` in `joystick-ignore-check`; Apple TV 4K 3rd-generation (`A2737` / `A2843`) eligibility, unauthenticated WebDAV warnings, `300 s` autosave interval and `Beetle PCE Fast` mixed-case naming in RetroArch; Launcher `2.2.0+` mod-order floors in Vox Populi; `fish -N` and `Sources.txt` extraction in Zero Hour; and `5 GiB` / `2 GiB` disk floors in `ry-crostini`.
- Expanded **Version and file checks** to document repository license variations (`MIT`, `CC BY 4.0`, combined `SIL OFL 1.1` font terms, third-party exclusions and unlicensed repositories) alongside the October Asuswrt firmware digest and `SOURCE_DATE_EPOCH` report reproduction.
- Upgraded the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) into three aligned `01`–`06` domain tables covering all 24 sibling repositories.

### Fixed <a id="fixed-in-191"></a>

- Eliminated horizontal aspect-ratio distortion (`preserveAspectRatio="none"`) across mobile and desktop viewports so circles, octagons, diamonds and 45-degree PCB traces remain geometrically `1:1` at every width, hiding the right masthead transceiver below `28rem` to prevent narrow-screen collisions.
- Removed empty legacy bookmark anchors from flex and grid flow while keeping every fragment addressable, raised subheading `//` markers to WCAG AAA contrast (`8.12:1`), reset reserved icon padding in `forced-colors` mode and allowed multi-item verification lists to paginate naturally in `@media print`.
- Recorded commit [a973c1e](https://github.com/ryanmusante/ryanmusante.github.io/commit/a973c1edac2faf81913f1ff5d274a6f15008208c) for version 1.9.0 and added explicit anchors to earlier `Removed` subsections.

Source commit · [c86549c](https://github.com/ryanmusante/ryanmusante.github.io/commit/c86549c22c81f112812b3cf743a49c9fa612e6df)

## [1.9.0] - 2026-12-25

### Added <a id="added-in-190"></a>

- Added the [PBTfans Blush buying guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide/tree/637cdd73012244166eae38aae731ea29cbd5b78f) (Revision 4, nine-page PDF/UA-1 US cart, row map, import fee and builder comparison) and linked the [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) so the index accounts for all 25 public repositories (`23` indexed projects, this index and the profile repository).
- Linked the companion documentation PDFs (`README.pdf`) added to `ry-install`, `ry-verify` and `gtr9-postboot-log-analysis`, plus the optional BusyBox `netstat -lntu` listener check in `rt-be92u-ssh-audit`.
- Added an inline SVG blueprint reticle favicon and dark `theme-color` metadata to `head_custom.html` without adding extra files to the six-file root tree.
- Added systems-engineering vector artwork to `project.css`: an orthographic blueprint micro-grid backdrop, a calibrated schematic masthead with Vernier scale ticks, section telemetry badges, directional card reticles, a verification shield emblem and changelog navigation pills.

### Changed <a id="changed-in-190"></a>

- Re-pinned eight project references to their current commits and synchronized companion baselines to **7.312.0**: `ry-install` ([82d7513](https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b)), `ry-verify` ([b179ac7](https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359)), `gtr9-postboot-log-analysis` `7.42.0` ([663a185](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde)), `ry-dashboard` `1.9.0` ([7a587f9](https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b)), `cachyos-gtr9-iso` `7.312.0` ([eec5804](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92)), `cachyos-kvm-configuration` `7.3.0` ([7ddbe83](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4)), `rt-be92u-ssh-audit` December 23 revision ([ab20794](https://github.com/ryanmusante/rt-be92u-ssh-audit/tree/ab20794662c1c7d3428ef79d959a4224afcaeb88)) and `keychron-udev` `1.7.4` ([7c8972d](https://github.com/ryanmusante/keychron-udev/tree/7c8972d231e89935f706e61f60440d3a8a4605c4)).
- Documented Strix Halo UMA `GTT` and Wi-Fi 7 MLO reporting in `ry-dashboard` `1.9.0`, non-interactive `sudo -n` `/boot` probing in `cachyos-gtr9-iso` `7.312.0`, 75 indexed listings and `--self-test` in `cachyos-kvm-configuration` `7.3.0`, and root/daemon preflight checks plus incomplete-inventory exit `5` in `keychron-udev` `1.7.4`.
- Renamed section `04` from “Input and audio” to “Keyboards and input” while preserving the `#input-and-audio` bookmark, and updated the standalone PDF checksum tally to 13 of 14 guides (plus raw script digests in `cachyos-gtr9-iso` and the three unhashed workstation `README.pdf` companions).
- Declared `jekyll-relative-links` and `jekyll-seo-tag` explicitly alongside `jekyll-include-cache` in `_config.yml` so local Jekyll builds match hosted GitHub Pages link rewriting and SEO tag output.

### Removed <a id="removed-in-190"></a>

- Removed the retired `strix-halo-guide` fork entry and purged the orphaned `[reconnect-soundbar]` and `[soundbar-test]` reference definitions left after the December 23 README edit.

### Fixed <a id="fixed-in-190"></a>

- Reconciled the opening project count (`23` indexed projects rather than `24`) with the rendered entries.
- Replaced the positional `li > p:nth-child(3)` warning selector—which falsely styled the third paragraph of `RetroArch per-core profiles` as a hazard—with a semantic selector matching only body paragraphs that open with bold stop/warning text.
- Replaced inline run-on paragraph concatenation in `@media print` with a clean two-column specification grid that preserves paragraph boundaries, section numbers and hazard callout rules on paper, and suppressed screen background artwork in print and forced-colors modes.
- Recorded the December 23 commits shared by versions 1.8.7–1.8.10.

Source commit · [a973c1e](https://github.com/ryanmusante/ryanmusante.github.io/commit/a973c1edac2faf81913f1ff5d274a6f15008208c)

## [1.8.10] - 2026-12-23

### Added <a id="added-in-1810"></a>

- Listed the files to back up before switching Vox Populi versions.
- Identified `build-linux/ZeroHourReforged` as the folder a Zero Hour source build replaces.
- Added separate backup steps for router settings and SSD data, plus baseline tests for Wi-Fi expansion.
- Documented USB activation before the first Mecha 65 pairing.
- Added a check for the Kenwood unit’s market of sale before selecting firmware.

### Fixed <a id="fixed-in-1810"></a>

- Clarified which menu to use for Vox Populi saves. A regular installation uses **MODS** and **NEXT**. A modpack uses the main menu.

## [1.8.9] - 2026-12-23

### Added <a id="added-in-189"></a>

- Documented how to pass a Steam AppID for games other than Deathtrap and collect a Proton trace.
- Explained how to rerun the Yamaha soundbar service after desktop audio starts.

### Fixed <a id="fixed-in-189"></a>

- Warned that the ISO builder can modify `/usr/bin/mkarchiso` on the build host.
- Flagged older Crostini checkpoints that can cause setup to skip steps.
- Removed duplicate print navigation that could leave the changelog with a page containing only links.

## [1.8.8] - 2026-12-23

### Fixed <a id="fixed-in-188"></a>

- Identified the `regex-easyesc` feature that the installer and verifier require in fish.
- Clarified that a Keychron permission check covers only the current device mode. Explained how to test Launcher without flashing firmware.
- Documented when to restart RetroArch and which settings to adjust with a custom global configuration.
- Explained how to regain access to Sega CD and Nintendo 64 saves after changing core options.

## [1.8.7] - 2026-12-23

### Changed <a id="changed-in-187"></a>

- Checked all 24 repository links and updated nine project references. The standalone installer and verifier moved to 7.312.0, the report builder to 7.42.0 and the tuning audit to 7.311.0.
- Updated both RetroArch guides and clarified when to verify a configuration uploaded to the Apple TV.
- Verified all 12 published PDF digests and all 15 RetroArch configuration digests against the linked revisions.

### Fixed <a id="fixed-in-187"></a>

- Corrected page references for the Mecha 65 and comics guides, and updated the Vox Populi installation paths.
- Clarified which bootloader IDs the Keychron rules cover.
- Kept the final checklist and the earliest changelog entries with their headings in print.

Versions 1.8.7–1.8.10 share commit [272ba3d](https://github.com/ryanmusante/ryanmusante.github.io/commit/272ba3d2f7b7aa11eeba0558c12a120f131203e7). Commit [391a576](https://github.com/ryanmusante/ryanmusante.github.io/commit/391a57622237215937b5b5fc246529e0196aab63) later removed the Yamaha soundbar entry from the README while retaining version 1.8.10.

## [1.8.6] - 2026-12-17

### Added <a id="added-in-186"></a>

- Linked each of the 24 projects to a reviewed revision while keeping project titles linked to the live repositories.

### Changed <a id="changed-in-186"></a>

- Updated the standalone installer and verifier to 7.311.0 and the report builder to 7.41.0. Kept separate version references for the ISO kit, KVM guide, dashboard and tuning audit.
- Updated the BIOS, keyboard, Kenwood and strategy game entries.
- Replaced outdated worksheet directions with worked examples in the Wi-Fi, Steam Link, reading and print guides. Updated the list of published checksums.

### Fixed <a id="fixed-in-186"></a>

- Distinguished the full workstation audit from the silent probe and explained how RetroArch handles shared and per-core options.
- Corrected the router audit’s SSH prerequisites and removed the suggestion to test TRIM.
- Reserved space for heading links and focus outlines on narrow screens and at small text sizes. Kept outlines inside navigation cells in forced colors and separated adjoining paragraphs in print.
- Linked the shared December 15 commit and corrected the record of files uploaded on December 12.

Source commit · [ab8914b](https://github.com/ryanmusante/ryanmusante.github.io/commit/ab8914b6f3a1051c23eb63b6b805eccaa6b8970b)

## [1.8.5] - 2026-12-15

### Fixed <a id="fixed-in-185"></a>

- Clarified where RetroArch loads per-core files and documented the global profile’s sync and playlist limits.
- Added a warning to back up custom boot entries and explained the scope of the silent verifier.
- Clarified the KVM recovery steps and the Keychron installer’s `jq` requirement.
- Made heading links visible on touchscreens and distinguished neighboring navigation cells in forced colors.

## [1.8.4] - 2026-12-15

### Fixed <a id="fixed-in-184"></a>

- Kept heading links and keyboard focus outlines on the page when readers enlarged the text.
- Adjusted navigation and project columns to fit the available width at the selected text size. Kept section numbers together.

## [1.8.3] - 2026-12-15

### Added <a id="added-in-183"></a>

- Added the GTRPR09 firmware comparison and links to the Wi-Fi report’s 22 designs and the 40-page Print Plan guide with its expanded index.

### Changed <a id="changed-in-183"></a>

- Moved all six source files to the repository root. Jekyll reads `head_custom.html` there and loads `project.css` after the theme’s light print stylesheet.
- Grouped workstation tools by task, separated project names from instructions and aligned the section links with the reading order. Preserved existing bookmarks.
- Reviewed all 24 project repositories, updated the tuning audit to 7.310.0 revision 2 and expanded the warning about incomplete boot files.
- Clarified joystick detection, Crostini recovery and Kenwood version checks.

Versions 1.8.3–1.8.5 share commit [9cbce88](https://github.com/ryanmusante/ryanmusante.github.io/commit/9cbce888a14286d207cf81ea3e1ed68d5cd543f7). The README advanced directly from 1.8.2 to 1.8.5.

## [1.8.2] - 2026-12-12

### Changed <a id="changed-in-182"></a>

- Updated the RetroArch setup guide to edition 5 and Reading & Collecting to revision 17. Linked the matching keyboard guide.
- Clarified log privacy, device access, Bluetooth playback, firmware applicability and the difference between requested and measured stream quality.
- Linked missing index commits and identified releases that shared an upload.

### Removed <a id="removed-in-182"></a>

- Removed stylesheet links from both Markdown files while preserving section bookmarks.

### Fixed <a id="fixed-in-182"></a>

- Distinguished the standalone installer and verifier at 7.310.0 from the ISO, KVM and dashboard references to 7.309.0 and the tuning audit at 7.302.0. Added the installer’s boot failure warning.
- Corrected the ISO rebuild instructions. Both replacement modes retain the old tree. The force option skips host verification and relaxes source checks while requiring the scripts to agree.
- Corrected the reading paths, indexes and worksheet page.

The [1.8.2 upload](https://github.com/ryanmusante/ryanmusante.github.io/commit/15085a9083a7a4de7551269e3b8e49e981411633) changed only the README, changelog and Pages configuration. The December 15 upload supplied the head fragment and stylesheet required for the planned focus and print changes.

## [1.8.1] - 2026-12-07

### Changed <a id="changed-in-181"></a>

- Replaced the KVM 7.1.0 Markdown guide with the [7.2.0 PDF and fish companion](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/cbcd483a17ded5c849421f17fb9e20748d7f4552). The offline procedure stages the companion and both pinned 7.309.0 checkouts before disconnecting the guest.
- Linked the [32-page Print Plan edition](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/3ef8b00cefbd288d882850835fe74b6e1cd5ce97), which retained all 66 records and gave the three-printer quote worksheet its own page.
- Added the revision, page and entry counts, and hardcover worksheet location for [Reading & Collecting revision 14](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/0c799c59785dbd5bb939ae0b5e0dab1589037d07).
- Documented the ISO kit’s force option as it worked at the time. Identified the profile used by the dashboard and tuning brief and expanded the list of guides with published PDF digests.
- Clarified Keychron rule and device-access checks and how RetroArch’s global and per-core packages work together.

The December 7 notes record a review of the index and all 24 projects. KVM and Print Plan changed files after 1.8.0. The [later Keychron commit](https://github.com/ryanmusante/keychron-udev/commit/6267cb707ae28d9fe78ffc881c4d3b38ece0c22f) had the same file tree as its parent.

Source commits · [bef0079](https://github.com/ryanmusante/ryanmusante.github.io/commit/bef0079847983bcf0407dc407802de7ff89b9d32) · [b574253](https://github.com/ryanmusante/ryanmusante.github.io/commit/b574253112d9981a4db0fbf8f392769b788d02ec). The second upload removed the ISO version comparison and its source links while retaining version 1.8.1.

## [1.8.0] - 2026-12-07

### Changed <a id="changed-in-180"></a>

- Replaced the “Start here” task table with six subject links. Moved installer requirements and the ISO’s network prerequisite beside their respective projects.
- Grouped Apple TV projects and the two CachyOS strategy games while preserving earlier section bookmarks.
- Shortened project descriptions and consolidated release and checksum guidance.

Source commit · [7227293](https://github.com/ryanmusante/ryanmusante.github.io/commit/722729383bd296f102af92bf3c91c902af8e4dde)

## [1.7.2] - 2026-12-07

### Fixed <a id="fixed-in-172"></a>

- Linked the [KVM 7.1.0 procedure](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/eaf53cc92ede39438f04ea939a358f8b7d230842) at its source revision after the standalone Markdown guide left the default branch.
- Documented the cached sudo credential required for the silent workstation probe and identified hidden and read-only controls in the firmware catalog.
- Clarified which account receives Keychron device access and how to select another Yamaha soundbar in the reconnect service.
- Added the FinalBurn Neo exception for existing core options. Distinguished Steam Link measurements of the received stream from host capture.
- Reserved space for heading links and keyboard focus outlines on narrow screens. Moved the legacy Civilization V bookmark into the heading to keep it with the entry in print.

## [1.7.1] - 2026-12-07

### Fixed <a id="fixed-in-171"></a>

- Corrected the December 7 Print Plan catalog total to 66. The [revised edition](https://github.com/ryanmusante/print-plan-and-collectors-guide/commit/9e86b62c30e849992234709b8c85e22af4286301) retained the original 65 IDs and added `E22`.
- Linked the ISO kit’s version number to its declaration in the pinned setup script.
- Clarified when to fetch pinned sources, remove the network adapter and verify that the guest is offline before a cold backup.
- Kept release citations with their preceding lists in print where space permitted.
- Clarified how the historical TTB Label Verify browser demo loaded its runtime.
- Linked the index license on GitHub for browser viewing.

Versions 1.7.1 and 1.7.2 share commit [2ed5437](https://github.com/ryanmusante/ryanmusante.github.io/commit/2ed5437f5e3a2342b04cf2e3125cf4a3d6687a76). The README advanced directly from 1.7.0 to 1.7.2.

## [1.7.0] - 2026-12-07

### Added <a id="added-in-170"></a>

- Added the Print Plan & Collector’s Guide for ordering a single full-color book in the United States and identifying horror-comic campaign editions. The December 7 catalog listed 24 projects, including one fork, plus this index.

### Changed <a id="changed-in-170"></a>

- Pinned the Just the Docs theme for the index and changelog. Each page gained a single main heading, a “Skip to main content” link and keyboard-accessible section links.
- Applied dark colors on screen and a light stylesheet in print. Enabled task table wrapping on narrow screens and discouraged print breaks after headings and within rows and project entries.

### Fixed <a id="fixed-in-170"></a>

- Updated the verifier’s silent checks, KVM networking and recovery steps, and supported browsers for Keychron Launcher.
- Corrected the soundbar service’s success condition and added a playback check.
- Linked the ISO kit’s conflicting version references and explained how to identify the required installer and verifier.
- Clarified the Proton trace check, the Steam Link trial target and the scope of the post-boot report’s follow-up commands.
- Corrected the 1.5.x and 1.6.0 release notes to distinguish proposed designs from files in the original commits. Linked those commits.

Source commit · [ccdead3](https://github.com/ryanmusante/ryanmusante.github.io/commit/ccdead37e4386aba0d96553279e803260f8d6e95)

## [1.6.0] - 2026-12-06

### Changed <a id="changed-in-160"></a>

- Updated the README version and release notes. The notes proposed dark screen colors and a light print background. The commit contained no stylesheet changes.

Source commit · [b18bd28](https://github.com/ryanmusante/ryanmusante.github.io/commit/b18bd286d929771c34ed5ade919e8cc72c3c47e1)

## [1.5.2] - 2026-12-06

### Fixed <a id="fixed-in-152"></a>

- Documented the workstation verifier’s silent probe, the settings it covers and how to interpret its result. Clarified that the ISO installer downloads packages for the target.
- Distinguished the soundbar’s Bluetooth connection from A2DP output and identified the PipeWire check for audio readiness.
- Distinguished the 1440p Steam Link stream from the Apple TV’s 4K HDMI output.
- Specified print refinements for wide paper, heading spacing and footer placement.
- Identified 1.4.0 as the release that assigned versions 1.0.0 through 1.3.0 retrospectively.

Versions 1.5.0–1.5.2 share commit [d4afc6e](https://github.com/ryanmusante/ryanmusante.github.io/commit/d4afc6ef49f98005e74ae4f579f4c9ddc6bd199f).

## [1.5.1] - 2026-12-06

### Fixed <a id="fixed-in-151"></a>

- Added release numbers to changelog category headings and supplied short bookmarks, including `#added` and `#fixed`. The notes specified how screen readers should announce sections with permalink controls.
- Specified print behavior for project entries, table rows, headings and margins.
- Linked the workstation setup task directly to installer requirements. Clarified the public repository count and the date of the Strix Halo fork’s source snapshot.

## [1.5.0] - 2026-12-06

### Added <a id="added-in-150"></a><a id="added"></a>

- Added four projects to the index and task table. Mechanical Keyboards & Accessories covered buying and Mecha 65 ownership. PC-to-TV Game Streaming covered Steam Link at 1440p. Zero Hour Reforged covered a native CachyOS build. Reading & Collecting covered horror and Roman comics.
- Added a “Reading and collecting” section and dedicated subsections for Steam Link and Zero Hour Reforged.

### Changed <a id="changed-in-150"></a><a id="changed"></a>

- Reconciled the catalog with the public GitHub account, which listed 23 projects, including one fork, plus this index.
- Revised the task table to distinguish streaming from local emulation, firmware lookup from installation and live monitoring from post-boot analysis.
- Updated the Pages descriptions for the home page and changelog. The notes described a shared layout with a main-content landmark, keyboard-accessible section links and underlined links in body text and tables.
- Grouped release history by change type, linked historical commits and added a return link to the project index.

### Fixed <a id="fixed-in-150"></a><a id="fixed"></a>

- Replaced three redirected repository names with `gtr9-pro-bios-reference`, `rt-be92u-wifi-expansion-report` and `vox-populi-linux-guide` throughout the index.
- Distinguished the shared RetroArch v5.8 configuration from the setup guide’s edition and the per-core package revision. Identified the 14 configuration files as seven pairs of overrides and core options.
- Corrected the Vox Populi entry to describe the illustrated PDF, edition comparison, required DLC folders and alternate Steam instructions.
- Specified JSONL inputs and attachment options for the post-boot report. Clarified log output, release pins and document verification in the engineering conventions.
- Retained the changelog’s Markdown heading and the index’s `#systems-field-notes` and `#platform-guides` bookmarks. The notes also specified a separate browser title.

## [1.4.0] - 2026-12-05

### Added <a id="added-in-140"></a><a id="added-1"></a>

- Added the MIT license and this changelog. The original release notes recorded the same license in 13 of the 18 other original repositories.
- Added the version and changelog link below the README title and identified the index license in the footer.
- Matched the Pages site title to the README heading, set the “Project index” tagline, supplied page descriptions and configured punctuation handling. Set `github.license` to `false` to suppress Primer’s optional “Improve this page” footer.

### Changed <a id="changed-in-140"></a><a id="changed-1"></a>

- Updated descriptions of installer upgrades and boot rebuilds, verifier runtime checks, dashboard colors and the report builder’s optional input, JSON output and log attachments. The original notes recorded a review of all 19 indexed repositories and the Strix Halo fork’s upstream.
- Documented the ISO kit’s pinned release and build host, BIOS catalog coverage, tuning brief risk and performance rankings, and the order and isolation of KVM setup steps.
- Identified the fork’s snapshot date and Ubuntu target, the router runbook’s 20 graded checks and four baseline items, and the Wi-Fi report’s 20 options.
- Clarified supported browsers, the udev rule and installation version requirement, and the soundbar unit’s target address and timing with lingering enabled.
- Expanded RetroArch and Vox Populi troubleshooting and updated the Vox Populi DLC guidance. Identified the Chromebook’s ARM64 target and both supported Kenwood models.
- Split “Platform guides” into “Civilization V on CachyOS” and “Other devices” while retaining `#platform-guides`. Revised the introduction and navigation labels to match the catalog.
- Refined six task descriptions, specified post-reboot verification and the ISO build host, added soundbar, Chromebook and head-unit tasks, and left-aligned table columns.
- Renamed “Project site” to “Website” and “Browse all repositories” to “All repositories.” Adjusted the Bash label and navigation separators.
- Clarified which tools require privileges or support independent verification. Documented release pins, reproducible reports, idempotent scripts and the ISO kit’s force option.

The index, license and changelog were committed on December 4, Pacific time. The Pages configuration followed on December 5, the recorded release date. [4e174c9](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e174c9ca89668611d432999cd3c9fef8ae5b860) · [841cf74](https://github.com/ryanmusante/ryanmusante.github.io/commit/841cf74aed8135782e0170311e83be4903f1ec7c)

## [1.3.0] - 2026-11-26

### Changed <a id="changed-in-130"></a><a id="changed-2"></a>

- Converted the section tables to lists and retained the “Start here” table. Each entry paired the repository name with a task and a short, project-specific description.
- Documented the shared installer and verifier version and the installer’s Ryzen AI Max hardware check.
- Reworded four “Start here” goals. Directed RetroArch users to the setup guide before the per-core configurations.
- Restored the GPU alongside the CPU in the introduction and named keyboards and Bluetooth audio. Revised five of the six engineering conventions.

Source commit · [ed708df](https://github.com/ryanmusante/ryanmusante.github.io/commit/ed708df53fb4135a12ac51fe571b399ff08aee36)

## [1.2.0] - 2026-11-25

### Added <a id="added-in-120"></a><a id="added-2"></a>

- Added the “Reproducible Linux workstation engineering” introduction, an “All repositories” link, seven section links and a “Start here” table with ten goals.
- Added six engineering conventions and a section for builds and reference guides.

### Changed <a id="changed-in-120"></a><a id="changed-3"></a>

- Condensed the introduction around the CPU, the four host projects and the rest of the collection. Moved “Network” ahead of “Input and audio.”
- Grouped the four host projects by task and documented that the installer and verifier release as a pair.
- Added task labels to builds, network and platform entries. Centralized repository links and shortened descriptions.

### Removed <a id="removed-in-120"></a>

- Removed the worked CPU example and its deep links.
- Withdrew “Quick start,” “Field notes,” “Reference platform” and “Release index” the same evening they first appeared.

Source commits · [e6b2e53](https://github.com/ryanmusante/ryanmusante.github.io/commit/e6b2e530e29c26adf46f7475480260adfd01c24d) · [36f0343](https://github.com/ryanmusante/ryanmusante.github.io/commit/36f03439c47cee708fcb2d14cf0415fea74f4d6f)

## [1.1.0] - 2026-11-23

### Added <a id="added-in-110"></a><a id="added-3"></a>

- Added profile and website links, section navigation and footer links to all repositories and the index source.
- Added the Strix Halo fork, bringing the catalog to 19 projects.
- Added a worked example that used the verifier and dashboard to investigate a change in CPU behavior.

### Changed <a id="changed-in-110"></a><a id="changed-4"></a>

- Replaced the short-lived “Systems field notes” title with “Ryan Musante · Systems Engineering” and preserved its old bookmark.
- Used descriptive link titles for 13 of the 19 projects in the final revision. Added details on Calamares, v2.2 firmware and the Kenwood DDX5707S and DDX57S.
- Made “Builds and reference guides,” “RetroArch on Apple TV 4K” and “Platform guides” subsections.

Source commits · [294c224](https://github.com/ryanmusante/ryanmusante.github.io/commit/294c224cd27c1dbfe43459f77de856c14d552132) · [102e3f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/102e3f76408062c63c9db3abced0a35fdbdf3c80) (no file changes) · [d330550](https://github.com/ryanmusante/ryanmusante.github.io/commit/d3305500a64c44b505ec5079b8035a2197095bec)

## [1.0.0] - 2026-11-21

### Added <a id="added-in-100"></a><a id="added-4"></a>

- Published the first portfolio index in place of the placeholder. Four tables covered 18 repositories across CachyOS on the GTR9 Pro, input and audio, networking, and games and other devices.

Source commit · [eaafc15](https://github.com/ryanmusante/ryanmusante.github.io/commit/eaafc15648d28b17f6988f30d0ccc3af12b8fcf4)

## Before 1.0.0

- **2026-11-03** · Reduced the placeholder README heading to a single `#`. [4c791f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/4c791f73e70732c0287e10903ef4af2d869015d5)
- **2026-10-08** · Removed TTB Label Verify, including `ttb_verify.py`, `index.html` and `sample_labels/`. Replaced the README with a one-line placeholder. [86db75a](https://github.com/ryanmusante/ryanmusante.github.io/commit/86db75a12276c2f0c580b786a5cf6c53683bb55c) · [c386e1f](https://github.com/ryanmusante/ryanmusante.github.io/commit/c386e1fcab643760af30272a8a5b2d4aa5d58e37) · [5e2f59c](https://github.com/ryanmusante/ryanmusante.github.io/commit/5e2f59c8c1956252ccebaf76e72793e40928c8b6) · [41a515f](https://github.com/ryanmusante/ryanmusante.github.io/commit/41a515fac56e5d43e93cb94a4397f99b9495c3df)
- **2026-06-09** · Published TTB Label Verify 3.2.0, an offline command-line label checker with sample labels and a changelog in its README. The browser demo loaded Pyodide from jsDelivr. [485aa9b](https://github.com/ryanmusante/ryanmusante.github.io/commit/485aa9b0b4c80eb466170fee3add724b779156de)

[Back to top](#project-changelog) · [Return to the project index](README.md)

[Unreleased]: https://github.com/ryanmusante/ryanmusante.github.io/compare/20d40ff...HEAD
[2.0.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/20d40ff...HEAD
[1.9.9]: https://github.com/ryanmusante/ryanmusante.github.io/compare/a9572df...20d40ff
[1.9.8]: https://github.com/ryanmusante/ryanmusante.github.io/compare/4e1b242...a9572df
[1.9.7]: https://github.com/ryanmusante/ryanmusante.github.io/compare/e8c8760...4e1b242
[1.9.6]: https://github.com/ryanmusante/ryanmusante.github.io/compare/ec606c5...e8c8760
[1.9.5]: https://github.com/ryanmusante/ryanmusante.github.io/compare/713b4e8...ec606c5
[1.9.4]: https://github.com/ryanmusante/ryanmusante.github.io/compare/cf9d422...713b4e8
[1.9.3]: https://github.com/ryanmusante/ryanmusante.github.io/compare/afdc4eb...cf9d422
[1.9.2]: https://github.com/ryanmusante/ryanmusante.github.io/compare/c86549c...afdc4eb
[1.9.1]: https://github.com/ryanmusante/ryanmusante.github.io/compare/a973c1e...c86549c
[1.9.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/391a576...a973c1e
[1.8.10]: https://github.com/ryanmusante/ryanmusante.github.io/compare/272ba3d...391a576
[1.8.9]: https://github.com/ryanmusante/ryanmusante.github.io/commit/272ba3d2f7b7aa11eeba0558c12a120f131203e7
[1.8.8]: https://github.com/ryanmusante/ryanmusante.github.io/commit/272ba3d2f7b7aa11eeba0558c12a120f131203e7
[1.8.7]: https://github.com/ryanmusante/ryanmusante.github.io/compare/ab8914b...272ba3d
[1.8.6]: https://github.com/ryanmusante/ryanmusante.github.io/compare/9cbce88...ab8914b
[1.8.5]: https://github.com/ryanmusante/ryanmusante.github.io/commit/9cbce888a14286d207cf81ea3e1ed68d5cd543f7
[1.8.4]: https://github.com/ryanmusante/ryanmusante.github.io/commit/9cbce888a14286d207cf81ea3e1ed68d5cd543f7
[1.8.3]: https://github.com/ryanmusante/ryanmusante.github.io/compare/15085a9...9cbce88
[1.8.2]: https://github.com/ryanmusante/ryanmusante.github.io/compare/b574253...15085a9
[1.8.1]: https://github.com/ryanmusante/ryanmusante.github.io/compare/7227293...b574253
[1.8.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/2ed5437...7227293
[1.7.2]: https://github.com/ryanmusante/ryanmusante.github.io/commit/2ed5437f5e3a2342b04cf2e3125cf4a3d6687a76
[1.7.1]: https://github.com/ryanmusante/ryanmusante.github.io/compare/ccdead3...2ed5437
[1.7.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/b18bd28...ccdead3
[1.6.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/d4afc6e...b18bd28
[1.5.2]: https://github.com/ryanmusante/ryanmusante.github.io/commit/d4afc6ef49f98005e74ae4f579f4c9ddc6bd199f
[1.5.1]: https://github.com/ryanmusante/ryanmusante.github.io/commit/d4afc6ef49f98005e74ae4f579f4c9ddc6bd199f
[1.5.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/841cf74...d4afc6e
[1.4.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/ed708df...841cf74
[1.3.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/36f0343...ed708df
[1.2.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/d330550...36f0343
[1.1.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/eaafc15...d330550
[1.0.0]: https://github.com/ryanmusante/ryanmusante.github.io/commit/eaafc15648d28b17f6988f30d0ccc3af12b8fcf4
