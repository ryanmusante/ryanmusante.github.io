# Project changelog

<a id="changes-for-ryanmusantegithubio"></a>[Return to the project index](README.md)

Dates use Pacific time. Versions, prices and instructions reflect each edition. See the [project index](README.md) for current guidance. This history follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Versions 2.0.1–2.0.3, 2.0.8, 2.2.0 and 2.3.1 were local revisions. Version 1.4.0 numbered the first four releases retrospectively. Some editions share a commit.

**Release history** [2.4.x](#241---2027-01-02) [2.3.x](#231---2027-01-01) [2.2.x](#220---2027-01-01) [2.1.x](#210---2026-12-31) [2.0.x](#209---2026-12-30) [1.9.x](#199---2026-12-27) [1.8.x](#1810---2026-12-23) [1.7.x](#172---2026-12-07) [1.6.x](#160---2026-12-06) [1.5.x](#152---2026-12-06) [1.4.x](#140---2026-12-05) [1.3.x](#130---2026-11-26) [1.2.x](#120---2026-11-25) [1.1.x](#110---2026-11-23) [1.0.x](#100---2026-11-21) [Before 1.0](#before-100)

## Unreleased

No pending changes.

## 2.4.1 - 2027-01-02

Based on [index 3e2efe1](https://github.com/ryanmusante/ryanmusante.github.io/commit/3e2efe14ab23b2c56f95661422eeae8d8dce6775) and [profile 4ea707a](https://github.com/ryanmusante/ryanmusante/commit/4ea707a25f59c6efb10afc9906212d3416c2e032).

### Changed in 2.4.1

- Updated [RT-BE92U SSH audit](https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/CHANGELOG.md#1100---2027-01-02) to 1.10.0. Scoped the runbook to Wireless Router mode, noted hidden SSH key controls when SSH is off, separated IPv4 and IPv6 checks and hardened the optional OpenSSH snapshot and listener check.
- Updated [RT-BE92U Wi-Fi expansion](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/CHANGELOG.md#1131---2027-01-02) to 1.13.1 and linked [`wifi-expansion-report-v1.13.1.pdf`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/wifi-expansion-report-v1.13.1.pdf), including the DOCSIS 3.1 and MoCA 2.5 passband overlap check, FCC Conditional Approval scope and PDF/UA-1 fixes.
- Updated [PBTfans Blush buying guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/d3999cf935249ceddef86231c6131f2a49748038/CHANGELOG.md#revision-6---2027-01-02) to Revision 6 for the 2 January 2027 stock and tariff recheck, DDP versus DDU confirmation and the page 5 CachyOS WebHID `udev` rule and Evo75 VIA setup.
- Updated [Marshall Middleton II](https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/CHANGELOG.md#270---2027-01-02) to 2.7.0, covering host-profile coexistence, WirePlumber headset autoswitch settings, read-time 64 KiB configuration enforcement and the hardened login user unit.
- Extended the MIT copyright notice to 2026–2027 in both directory licenses and updated the asset cache-busters to `?v=2.4.1`.

### Fixed in 2.4.1

- Linked the published changes for 2.3.0 and 2.4.0.

## [2.4.0] - 2027-01-01

Based on [index 4deaaaf](https://github.com/ryanmusante/ryanmusante.github.io/commit/4deaaaf8965b04915cd9424ceeb90ef3160008ea) and [profile 5722a30](https://github.com/ryanmusante/ryanmusante/commit/5722a30d54be8538bd57fd2111480f9c162d708e). This edition retains the file guidance from 2.3.1.

### Changed in 2.4.0

- Updated both directories for [ry-benchmark 2.0](https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/CHANGELOG.md#20---2027-01-02). The [benchmark entry](README.md#ry-benchmark) links to the complete application, local and Phoronix workloads, paired comparisons and GTR9 Pro monitoring.
- Linked the [recorded CPU study](https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/paired-cpu.svg) separately from the [synthetic MangoHud example](https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#check-frame-times). The `frames` command supports raw CSV pairs. Earlier flag-only commands still work.

### Fixed in 2.4.0

- The finder ranks whole words above partial matches in descriptions. Searching for MangoHud now puts the benchmark ahead of the verifier’s configuration file.
- Updated the profile’s [version and file checks](README.md#version-and-file-checks) link to describe the current section.

## 2.3.1 - 2027-01-01

### Changed in 2.3.1

- Removed both PDF tables and their screen and print styles. All 20 PDFs remain linked from their project entries.
- Updated the site description and the [version and file checks](README.md#version-and-file-checks). The section keeps its existing bookmarks.

## [2.3.0] - 2027-01-01

Based on [index 6f4e758](https://github.com/ryanmusante/ryanmusante.github.io/commit/6f4e758691470c11f910915ae7d12305ff7930e7) and [profile 225f23d](https://github.com/ryanmusante/ryanmusante/commit/225f23de8f4cce49f39270c370461591d0185e02). The 25 project revisions are unchanged from 2.2.0.

### Added in 2.3.0

- The project finder now recognizes filenames, file extensions, command options and section names. Use the arrow keys to move through matches, Enter to follow a link and Escape to clear the search.

### Fixed in 2.3.0

- The finder matches complete version components, accepts different hyphens in Wi-Fi and gives exact project names priority. Searches for a section include its subsections.
- Separated the ISO builder fork from the 25 project headings in the profile. Clarified the verifier’s exit status, the logs attached to post-boot reports and when to back up saves before changing RetroArch.
- Clarified the free space needed to resume a ChromeOS setup, the order of the Zero Hour backup and the Kenwood version check.

## 2.2.0 - 2027-01-01

Based on [index 6f4e758](https://github.com/ryanmusante/ryanmusante.github.io/commit/6f4e758691470c11f910915ae7d12305ff7930e7) and [profile 225f23d](https://github.com/ryanmusante/ryanmusante/commit/225f23de8f4cce49f39270c370461591d0185e02).

### Added in 2.2.0

- Added [ry-benchmark 1.03](https://github.com/ryanmusante/ry-benchmark/tree/5238ddf22986dce221819a5bef66f22b39a46693) to both directories. Its synthetic example shows how two runs with the same average frame rate can differ at the 99th percentile.
- Added direct links to each of the 25 project entries. The project finder searches the index in your browser. The six section links work without JavaScript.
- The collection now spans 865 pages in 20 PDFs across 28 public repositories.

### Changed in 2.2.0

- Updated the [CachyOS Tuning Audit](https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CHANGELOG.md#73130rev25---2027-01-01) to 7.313.0+rev.25 with Cover 16. The corrected interior retains the same revision number.
- The pinned [ry-dashboard snapshot](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/README.md#profile-baseline) still reports 1.9.0 and now checks the 7.313.0 profile. The ISO kit and offline KVM review retain the 7.312.0 pair.
- Updated [Marshall Middleton II 2.4.0](https://github.com/ryanmusante/reconnect-middleton-ii/tree/5619ee8cade584ee407d713e962776e10beca345) to the 11-page guide. Page 3 covers switching from A2DP to LC3. Page 5 covers playback checks.
- Updated [ry-crostini 9.0.3](https://github.com/ryanmusante/ry-crostini/tree/5f6c3e7121ccca55e1c747a25753f0c3c6444794) for both Crostini containers and ChromeOS M147+ Baguette VMs.
- Linked the profile banner to the index, adjusted the masthead for small screens and added the site address and page numbers to printed sheets in supporting browsers.

### Fixed in 2.2.0

- Restored the intended heading sizes over the theme defaults. Improved contrast for the heading link over the processor.
- Linked the published changes for 2.1.0.

## [2.1.0] - 2026-12-31

Based on [index afefd0b](https://github.com/ryanmusante/ryanmusante.github.io/commit/afefd0bda6eaa313a8ba70745fea822c245c076c) and [profile ccfa987](https://github.com/ryanmusante/ryanmusante/commit/ccfa98701ab8dd608d3294f9bd5c863e9e8d5dc0).

### Added in 2.1.0

- Added [Marshall Middleton II 2.3.0](https://github.com/ryanmusante/reconnect-middleton-ii/tree/e0b3f4252b20209cd4eb29322d70835b6a5667da) to both directories. The entry links to the Fish script, playback guide and optional user service. It explains when to select Classic A2DP and how to confirm playback after reconnecting.
- The index now covers 24 projects across 27 public repositories. The 10-page playback guide brings the total to 864 pages across 20 PDFs, including the hardcover spread.

### Changed in 2.1.0

- Updated the [CachyOS Tuning Audit](https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/CHANGELOG.md#73130rev21---2026-12-31) to 7.313.0+rev.21. It covers the 7.313.0 scripts, analyzer 7.43.0 and UEFI guide 1.14.6. The ISO kit, offline KVM review and dashboard retain their 7.312.0 baseline.
- Clarified how the ISO installer generates the final managed file, how the dashboard records missing readings and which versions the RetroArch guides cover.
- Adjusted margins and spacing on small sheets to keep the index at eight A5 pages in Chromium. Linked the published changes for 2.0.9.

## [2.0.9] - 2026-12-30

### Fixed in 2.0.9

- Removed obsolete installer and verifier tag references from both directories. The standalone scripts remain at 7.313.0. The ISO kit and offline KVM review still use 7.312.0.
- Clarified installer requirements, the 85 W tuning profile and the ISO build steps. Updated the profile source link label.
- Corrected the Proton trace comparison, RetroArch restart and save sequence, and Steam Link measurement instructions.
- Linked the published changes for versions 2.0.6 and 2.0.7.

## 2.0.8 - 2026-12-30

### Changed in 2.0.8

- Removed the download table from the end of the index. All seven files remain linked in their project descriptions.

## [2.0.7] - 2026-12-30

### Fixed in 2.0.7

- Distinguished 918 UEFI settings from 900 marked defaults. Clarified package removal, interrupted installation recovery, ISO host requirements, dashboard readings and report comparisons.
- Corrected the Wi-Fi comparison label and explained how to check individual Proton sessions, replace the RetroArch configuration with WebDAV and choose a Zero Hour download or source build.
- Qualified the tuning book’s ink coverage and the keyboard guide’s print and accessibility targets. Updated the image descriptions to include the processor caption and all six project sections. Aligned the heading links on the changelog and 404 pages.

## [2.0.6] - 2026-12-30

Based on [index 3988458](https://github.com/ryanmusante/ryanmusante.github.io/commit/3988458c2a0e5ac64971a1c6401a4498e82670da) and [profile f04685a](https://github.com/ryanmusante/ryanmusante/commit/f04685aeb8b02ea7360d7e74df4710d6a1014c71).

### Changed in 2.0.6

- Updated the standalone [installer](https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91) and [verifier](https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38) to 7.313.0. The ISO kit, offline KVM review, dashboard and tuning book still use 7.312.0. Added guidance on SSH access, boot entries and MangoHud configuration changes.
- Updated [post-boot log analysis](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc) to 7.43.0. The builder now flags KWin display timeouts and systemd device timeouts. Clarified when to capture both logs and how to keep the original logs out of the PDF.
- Updated [Horror and Rome in Comics](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/9f9fd1483b9815048b7a1e53af1f4234be6ae267) to Revision 18.2. The 135-page edition adds six publisher covers on pages 81–83, corrects catalog entries and revises links and print settings.
- Counted **854 pages across 19 PDFs**. The installation guide grew from 19 to 20 pages and the verification guide from 10 to 11. The post-boot guide remains at 19 pages.

### Fixed in 2.0.6

- Repaired the boot loader link. At the time, the installer and verifier tags pointed to older scripts.
- Kept the earliest changelog entries together on paper.

## [2.0.5] - 2026-12-29

This archive builds on [index 864379a](https://github.com/ryanmusante/ryanmusante.github.io/commit/864379ae33384ad700d417382e53b492295c3633) and [profile 88b5ab0](https://github.com/ryanmusante/ryanmusante/commit/88b5ab0f7d214ca17ad3cdbc54e471554935f382).

### Changed in 2.0.5

- Updated [`mechanical-keyboards-and-accessories`](https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/57f53738242d456a9b50aca621fbf7db4d071799) to Revision 59 (`57f5373`, 115 US Letter pages with 0.125 in bleed, dual `PDF/X-4` `Coated FOGRA39` and `PDF/UA-1` alignment, 32 keyboards, 143 accessories and three builds, with the Mecha 65 guide on pages 90–102, desk card on page 95, keyboard straps on pages 103–104 ahead of the glossary and indexes) across the index and companion profile.
- Updated [`reading-collecting-horror-rome-comics`](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/f4d50ed462262b8d84c07c172ea6f13a41301595) to Revision 18.1 (135 pages, 288 entries under 264 title headings and 415 indexed creators, with Roman readings starting on page 87, read-only reference charts, binding schematics and nine completed-sale benchmarks on pages 115–124, and back-of-book title and creator indexes on pages 128–135).
- Updated the 19-PDF portfolio total from 849 to **852 pages** (`849 − 125 + 115 − 122 + 135`) and distinguished ISO 15930-7 (`PDF/X-4`, `GRACoL2006_Coated1v2` on `cachyos-tuning-audit` and `Coated FOGRA39` with 0.125 in bleed on `mechanical-keyboards-and-accessories`) print checks from ISO 14289-1 (`PDF/UA-1`) accessibility checks on tagged guides.
- Embedded IEC 61966-2.1 (`sRGB`) ICC color profiles across the shared processor artwork in `hero-blueprint.svg` (`2400 × 960` 4:4:4 JPEG, 300 dpi), `project.css` (`2400 × 960` WebP) and `social-card.png` (`2400 × 1260` 24-bit Truecolor PNG rendered from a `4800 × 2520` supersampled canvas at 300 dpi), as well as the `8×` (`1440 × 1440` → `180 × 180`, 326 dpi) full-bleed 24-bit RGB `apple-touch-icon.png`, and set explicit `color-interpolation="sRGB"` and RFC 2397 percent-encoding across all vector schematics and favicons.
- Expanded the home page’s JSON-LD metadata to `["CollectionPage", "ProfilePage"]` linked via `isPartOf`, `mainEntity`, `inLanguage`, `license` and `ImageObject` `encodingFormat`, added `og:image:type` (`image/png`) and `strict-origin-when-cross-origin` referrer metadata, and bumped asset cache-busters to `?v=2.0.5`.

### Fixed in 2.0.5

- Raised navigation badge contrast (`.main-content nav a::before`, `#87ebd3` on `#0e1d29`, `12.11:1`, plus `prefers-contrast: more` and `LinkText` `forced-colors` borders), warning-panel link contrast (`#9ad6ff`, `7.33:1` on hover) and linked inline-code contrast (`7.22:1` on hover) to WCAG 2.2 Level AAA (`>= 7.0:1`), and raised warning code-pill borders (`3.63:1` on hover) plus masthead, schematic, favicon and profile SVG borders (`#5a86a5`, `#5c87a3` and `#638ea8`, `>= 3.53:1`) above WCAG 2.2 SC 1.4.11 (`>= 3.0:1`) while synchronizing all `rgba(154, 214, 255, ...)` `--link` tokens.
- Added two-column `@media print` CSS Grid row spans (`grid-row: 1 / span 2..4` with narrow-sheet `grid-row: auto` reset), `box-decoration-break: clone` and inline print margins on bordered `code` tokens, inline zero-padded `01 ·` numbering on printed 404 navigation, four-page US Letter index pagination without trailing orphan spill, consolidated duplicate CSS rules and standard OpenType `400` weight on `.discipline`.
- Removed `textLength` glyph distortion and duplicate `xlink:href` Base64 bloat from `hero-blueprint.svg` (W3C SVG 2 `href`, quiet-zone grid mask and calibrated `<= 650px` mobile optical alignment while preserving fluid `width="100%"` Markdown scaling), upgraded legacy HTML4 `<a name>` anchors in the profile README to WHATWG `<a id>` attributes, sorted reference link tables alphabetically across both READMEs and normalized non-breaking spaces to explicit `&nbsp;` entities.
- Recorded [`864379a`](https://github.com/ryanmusante/ryanmusante.github.io/commit/864379ae33384ad700d417382e53b492295c3633) and [`88b5ab0`](https://github.com/ryanmusante/ryanmusante/commit/88b5ab0f7d214ca17ad3cdbc54e471554935f382) for version 2.0.4 and packaged both archives with standard POSIX `0755`/`0644` permissions.

Source commits · [Index 3988458](https://github.com/ryanmusante/ryanmusante.github.io/commit/3988458c2a0e5ac64971a1c6401a4498e82670da) · [Profile 45767bd](https://github.com/ryanmusante/ryanmusante/commit/45767bd0ecc7c906fcb53558705ac62281ddff52)

## [2.0.4] - 2026-12-28

Built on the [published draft](https://github.com/ryanmusante/ryanmusante.github.io/commit/813ad4b21088485a94c3419d2fa5c4201b92e4ce) and the [companion profile](https://github.com/ryanmusante/ryanmusante/commit/04eeba8eb4e1fd01153c29692fd823a5d0209a6d).

### Changed in 2.0.4

- Updated the [UEFI reference](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d642e574ad9566a2d6db4fa83c08df953d00d92c) to 1.14.6 and [joystick checks](https://github.com/ryanmusante/joystick-ignore-check/tree/513b781671f6a42b1b82a4edb9d0b75c14d43774) to 1.13.6. Clarified how to identify the board and compare game sessions.
- Linked the corrected [CachyOS tuning audit, Revision 16](https://github.com/ryanmusante/cachyos-tuning-audit/tree/dd92d2f805a12563dc7b1893e3abd9047dfbd344). Replaced the earlier lock warning with the current recovery references. Kept UEFI guide 1.13.0 as the book’s historical source.
- Updated the [keyboard guide](https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/03e8258d21f4d7018fd5b986388a18a88225f45b) to Revision 58. The two new strap pages bring the collection to 849 pages across 19 PDFs.
- Added navigation to all six profile sections. The site and profile now share a processor illustration.

### Fixed in 2.0.4

- Identified the installer version at the release tag. Distinguished the installer’s supported boot layouts from the ISO kit’s direct mount requirement.
- Clarified when to preserve automatic saves, how to check an unconfirmed transfer and how Sega CD and Nintendo 64 options affect access to existing saves.
- Separated the installed BIOS identifier from the guide version. Recorded edition dates separately from the review date.

### Fixed in draft 2.0.4

- Restored Fish requirements, separated disk checks from package space estimates and clarified boot recovery after an interrupted run.
- Distinguished package power from GPU power and online ISO tests from offline script review. Corrected RetroArch backup and recovery steps.
- Repaired links to historical releases and preserved earlier bookmarks. Corrected records for the installer, firmware, tuning, joystick, profile and index revisions.
- Fixed navigation, heading links and warning contrast at high zoom. Improved print pagination on narrow paper and kept commit IDs together on A6.
- Aligned the site title and author metadata, restricted the page layout to Markdown and preserved the theme’s navigation stylesheet.

Source commits · [Index 864379a](https://github.com/ryanmusante/ryanmusante.github.io/commit/864379ae33384ad700d417382e53b492295c3633) · [Profile 88b5ab0](https://github.com/ryanmusante/ryanmusante/commit/88b5ab0f7d214ca17ad3cdbc54e471554935f382)

## 2.0.3 - 2026-12-28

### Fixed in 2.0.3

- Repaired nine error-page links for GitHub readers. Linked JSON export and comparison to their separate instructions.
- Included the shared release commit in the 1.8.10 comparison.
- Stacked project details on narrow paper so command options stay legible.

## 2.0.2 - 2026-12-28

### Fixed in 2.0.2

- Explained which boot entries the installer and later kernel updates remove, what the silent verifier checks and how to keep reports from the same day.
- Distinguished the upstream ISO builder from its mirror. Clarified offline recovery, LAN access, USB permissions, RetroArch transfers and receiver firmware checks.
- Identified the streaming example as a trial plan and distinguished seven print pricing formulas from three hypothetical quotes including delivery.
- Kept heading links clear of enlarged text and adjusted navigation for wider letter spacing. Underlined linked versions and kept individual release notes together in print.
- Corrected the index metadata and favicon URL. Excluded pages from the unused search index.

## 2.0.1 - 2026-12-28

### Changed in 2.0.1

- Updated the [UEFI reference](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d8aed5cf553e49c7b742979f107043b0f0a1e875) to 1.14.0, [joystick checker](https://github.com/ryanmusante/joystick-ignore-check/tree/47702852b1bcd48c1777eabd65fd3338a0cd7ce0) to 1.13.0 and [tuning book](https://github.com/ryanmusante/cachyos-tuning-audit/tree/296cb06223ab11461ebada6a6eaaf7a7f9942da1) to 7.312.0+rev.12.3. The book updated its UEFI reference from 1.12.0 to 1.13.0.
- Shortened 23 project entries and put boot recovery, report privacy and firmware compatibility checks next to the relevant tools.
- Redrew the social preview as a six-section processor diagram and added alternative text. Simplified the error page and preserved the existing section links.

### Fixed in 2.0.1

- Removed the retired joystick preview flag. Clarified that the report builder compares a previous JSON summary.
- Distinguished 799 standalone PDF pages from 48 pages in three README guides.
- Corrected the 2.0.0 comparison and clarified which files remained on GitHub in 1.9.7. Shortened long release notes and linked two unavailable tuning revisions to the index entries that recorded them.
- Kept navigation labels together on narrow screens and separated heading links from changelog text. Fixed overflow with enlarged text and removed decorative space in forced colors.

## [2.0.0] - 2026-12-27

### <a id="added-"></a>Added in 2.0.0

- Specified the 2400 × 1260 Open Graph image dimensions. Added an `ImageObject` and version 2.0.0 to the home page’s Schema.org `ProfilePage`.
- Linked the MIT license from the error page.

### <a id="changed-"></a>Changed in 2.0.0

- Updated the [`ryanmusante`](https://github.com/ryanmusante/ryanmusante) profile alongside the index after commits [`15da0fa`](https://github.com/ryanmusante/ryanmusante/commit/15da0fae9aacacc35dbba0531290fd97795d8e35) and [`833c356`](https://github.com/ryanmusante/ryanmusante/commit/833c356760bec3b6cd85fd20bba481e6955bd67d).
- Linked [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/b371e772a89245dfcc54bef5e1958848ed281415) 1.13.0, including the Strix Halo cover, board reset notes on page 54 and standby guidance on page 33.
- Linked the 208-page [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/b324e679a8967ad72dec257575be3e51ab9834a9) with 271 bookmarks, four hardware illustrations and a new chapter on UEFI, live ISO recovery, KVM and log review.
- Updated [`joystick-ignore-check`](https://github.com/ryanmusante/joystick-ignore-check/tree/780deb42842b57d641e251b992198122da903764) to 1.12.0 for parallel self-tests, concurrent SDL2 probes and Snap Steam detection. The `--udev-db` option reads JSON exports from `udevadm`.
- Aligned project summaries and version labels across the index and profile. Documented both forms of the dashboard logging option. Updated the 2400 × 1260 social preview, 180 × 180 touch icon and SVG favicon, and changed the stylesheet and touch icon query strings to `?v=2.0.0`.

### <a id="fixed-"></a>Fixed in 2.0.0

- Shortened the networking and reading entries and separated two overlapping lines in the profile illustration.
- Increased comment contrast, refined forced-color styles and corrected the narrow-screen error indicator. Updated the PDF standard reference on the error page.
- Recorded [`8d10fa4`](https://github.com/ryanmusante/ryanmusante.github.io/commit/8d10fa4677cc9ec67d5c4c25f575e91fe48d4af9) and [`20d40ff`](https://github.com/ryanmusante/ryanmusante.github.io/commit/20d40ffa62a8e4993454172dd666f98015cee6ce) for version 1.9.9.

Source commits · [Index fd8f2fc](https://github.com/ryanmusante/ryanmusante.github.io/commit/fd8f2fc050446cf5fce34a96291998bbe2c2cef6) · [Profile 5e29b49](https://github.com/ryanmusante/ryanmusante/commit/5e29b4913ffdf3649b8d3d04684f99d353418f72)

## [1.9.9] - 2026-12-27

### <a id="added--1"></a>Added in 1.9.9

- Revised the workstation introduction and added introductions to the other six sections. Linked the contents and reference hardware for [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/770c70b485e6006b0c08a827d33f7adf0eb480c2).
- Linked the control list in [`rt-be92u-ssh-audit`](https://github.com/ryanmusante/rt-be92u-ssh-audit/tree/ab20794662c1c7d3428ef79d959a4224afcaeb88), plus trial and US model notes in [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09).
- Added links to [`mechanical-keyboards-and-accessories`](https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/3653dc8bbc02613216d372ddec97f44dbd7d5dd4), [`reading-collecting-horror-rome-comics`](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/7d8056d9122dfe992be681246ba950dd2b92b616) and [`print-plan-and-collectors-guide`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/44745297dbb185f6bedc4222e86c47f544a0b2ec). The print links also cover pricing and prepress.
- Added syntax checks and script-specific test options to **Version and file checks**. Added LinkedIn to the page’s `rel="me"` metadata and two labels to the profile illustration.

### <a id="changed--1"></a>Changed in 1.9.9

- Linked the revised README for the Cover 3 edition of [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/770c70b485e6006b0c08a827d33f7adf0eb480c2). Both PDF files were unchanged. The edition paired a 208-page interior with a 19.62 × 12.60 in hardcover spread and a 0.62 in spine. The interior included 262 bookmarks and a comparison of two CachyOS kernel package builds.
- Aligned the seven index sections with the four profile tables, updated the social preview and touch icon, and changed the asset query strings to `?v=1.9.9`.

### <a id="fixed--1"></a>Fixed in 1.9.9

- When the tuning README changed, replaced the earlier `#find-a-procedure` link with `#contents` and `#reference-platform`. Split the networking and reading entries into shorter paragraphs.
- Adjusted the verification list and section introductions for print and forced colors. Fixed nested link parsing in **Keyboards and input**. Recorded [`a9572df`](https://github.com/ryanmusante/ryanmusante.github.io/commit/a9572df70d64ec0dd8b9cd78721c1b9829be74bc) for 1.9.8.

Source commits · [8d10fa4](https://github.com/ryanmusante/ryanmusante.github.io/commit/8d10fa4677cc9ec67d5c4c25f575e91fe48d4af9) · [20d40ff](https://github.com/ryanmusante/ryanmusante.github.io/commit/20d40ffa62a8e4993454172dd666f98015cee6ce)

## [1.9.8] - 2026-12-27

### <a id="added--2"></a>Added in 1.9.8

- Linked the [`CachyOS-Live-ISO`](https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df) fork to account for all 26 public repositories. It mirrors the upstream commit pinned by `ISO_COMMIT` in the [GTR9 setup script](https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/setup.fish).
- Linked the interior and case wrap for [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/8f9f1560bf843a7a969500c193696d009d0bebb2), the Linux checks in [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/12fa94192a91631a5bc7a86ef6da972d89278749/README.md#interpret-the-linux-checks) and the Wayland capture checks in [`pc-to-tv-game-streaming-1440p`](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks).
- Linked the version table in [`kenwood-ddx57-firmware-update-guide`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair) and the single-copy price comparison in [`print-plan-and-collectors-guide`](https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges).

### <a id="changed--2"></a>Changed in 1.9.8

- Updated seven projects using commits dated December 25–27.
- [`cachyos-tuning-audit`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/8f9f1560bf843a7a969500c193696d009d0bebb2) paired a 208-page interior and 262 bookmarks with a hardcover spread. Page 208 contained the reboot checklist.
- [`gtr9-pro-bios-reference`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/12fa94192a91631a5bc7a86ef6da972d89278749) 1.12.0 marked the five `CHANGE` entries with diamonds, added firmware notes and expanded the Linux checks on page 98.
- [`pbtfans-blush-buying-guide`](https://github.com/ryanmusante/pbtfans-blush-buying-guide/tree/0c01394882d274a4855b70fd2567f83b91b4b6af) revision 5 compared a single-store order with a two-order alternative and documented estimated import costs.
- [`keychron-udev`](https://github.com/ryanmusante/keychron-udev/tree/914237086b28cd3379ac16b6f0fcfeec0bc304f9) 1.8.0 covered six bootloader IDs, rule conflicts, Bluetooth detection, backups and JSON output.
- [`pc-to-tv-game-streaming-1440p`](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/tree/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4) revision 23 added local discovery, router, HDMI and Wayland capture notes.
- [`kenwood-ddx57-firmware-update-guide`](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/tree/0cdff5efbb00c073e7749535b32f7df7b11e2c1e) 1.3.0 listed excluded models, FAT32 drive checks and USB removal before reset.
- [`print-plan-and-collectors-guide`](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/44745297dbb185f6bedc4222e86c47f544a0b2ec) revision 9 added a 67th record, a page 12 lookup table, prepress illustrations and an expanded index.
- Reconciled all ten files retained on the site’s default branch. Restored the page title, tagline and error-page styling. Updated both PNGs and the asset version strings.
- Counted 26 repositories with license files. All 19 PDFs, including the three README guides, totaled 847 pages.

### <a id="fixed--2"></a>Fixed in 1.9.8

- Replaced obsolete tuning links with PDF and README targets. Removed the PDF/UA-1 label from the untagged KVM guide.
- Updated Keychron 1.7.x migration notes and prevented the index header from overriding compact headers on secondary pages. Recorded [`4e1b242`](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e1b242ab36d2b3ecd13643c585f825c082f4915) for 1.9.7.

Source commit · [a9572df](https://github.com/ryanmusante/ryanmusante.github.io/commit/a9572df70d64ec0dd8b9cd78721c1b9829be74bc)

## [1.9.7] - 2026-12-25

### <a id="added--3"></a>Added in 1.9.7

- Appended a release cache-buster (`?v=1.9.7`) to `project.css` in `head_custom.html`, added an inline fallback metadata separator (`span.meta-sep`) across all 23 project cards for GitHub’s class-stripping Markdown viewer and Reader Mode, and linked `https://ryanmusante.com` in Schema.org `sameAs` and `_config.yml` `social.links`.

### <a id="changed--3"></a>Changed in 1.9.7

- The release notes describe a six-file archive for `ryanmusante.github.io` and a two-file archive for the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) (`REV 1.9.7`, following commit [`ddc0cd1`](https://github.com/ryanmusante/ryanmusante/commit/ddc0cd1f0ec992fd0012707269a4c617bff58fa6)). The profile replaced per-project `[notes]` links with links in all six section headings. The site moved `span.card-meta { display: block }` into the base stylesheet.

### <a id="removed-"></a>Removed in 1.9.7

- The notes list five archive omissions. The site omitted `404.md`, `apple-touch-icon.png`, `robots.txt` and `social-card.png` and dropped references in `_config.yml`, `head_custom.html` and the `#page-not-found` styles. The profile omitted `LICENSE`. The site also dropped redundant repository names from the `ry-install`, `ry-verify` and `ry-dashboard` card headers.

### <a id="fixed--3"></a>Fixed in 1.9.7

- Separated titles from version labels on all 23 cards and limited profile metadata to the home page.
- Strengthened table, card and print dividers. Clarified the license note for the profile archive. Corrected the 1.9.5 link to [`ec606c5`](https://github.com/ryanmusante/ryanmusante.github.io/commit/ec606c5a2bc13431652767336a4b350eb1d18fb8) and recorded [`e8c8760`](https://github.com/ryanmusante/ryanmusante.github.io/commit/e8c87604377811ec967be4907f4214f535428c96) for 1.9.6.

Source commit · [4e1b242](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e1b242ab36d2b3ecd13643c585f825c082f4915) · The web uploads retained all four site files and the profile license on GitHub. The profile README was [empty for one revision](https://github.com/ryanmusante/ryanmusante/commit/78d44b349ef6423f5a8d3a3b44f49a1c4f558689) before [c7eb2ad](https://github.com/ryanmusante/ryanmusante/commit/c7eb2ad0af954f290b727e1af63d505f13899b6e) restored it. Version 1.9.8 reconciled the archives with those repositories.

## [1.9.6] - 2026-12-25

### <a id="added--4"></a>Added in 1.9.6

- Enabled the sitemap and added author, social and dark-mode metadata. Added `rel="me"` metadata for GitHub and ORCID.
- Introduced the error page, robots file, touch icon, social preview and profile license. The 1.9.7 notes report that the next archives omitted those files. Both Git repositories retained them.
- Added `@media screen and (prefers-contrast: more)` accessibility rules and defensive Markdown `<table>` styles to `project.css`, release metadata (`span.card-meta`) on every project card, Keep a Changelog `1.1.0` `/compare/` reference links across release sections and ISO 14289-1:2014 (PDF/UA-1) versus ISO 32000-1 (PDF 1.7) guidance in **Version and file checks**.

### <a id="changed--4"></a>Changed in 1.9.6

- Consolidated `:root` surface and border custom properties (`--paper-elev`, `--panel`, `--accent-soft`, `--rule` and `--border-strong`) across `project.css`, normalized intermediate font weights to standard OpenType `600` and `700` steps, harmonized the **Networking** heading (`#networking` while preserving `#network`) and noted Fish `4.x` (`4.10.0`) compatibility plus CachyOS `7.3.9`–`7.3.10` kernel mirror checks.
- Synchronized the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) (`REV 1.9.6`) with immutable reviewed commit SHAs, aligned `01–02` row ordering and a dedicated **Architecture Index & Profile Repositories** table accounting explicitly for all 25 public repositories.

### <a id="removed--1"></a>Removed in 1.9.6

- Removed `CNAME` from `_config.yml` `exclude:`, stripped redundant `"Rev R22"` / `"Revision R22"` prefixing in favor of `Rev 22` / `Revision 22` (`R22`), removed collapsed multi-space ASCII padding and duplicate inline `font-family` strings from `hero-blueprint.svg` and replaced self-competing `!important` heading overrides with clean root-scoped specificity.

### <a id="fixed--4"></a>Fixed in 1.9.6

- Increased border contrast on warnings, section labels and release categories. Kept the skip link visible on focus and set a light color scheme for printing.
- Aligned the title and nodes in the profile illustration and recorded [`ec606c5`](https://github.com/ryanmusante/ryanmusante.github.io/commit/ec606c5a2bc13431652767336a4b350eb1d18fb8) for 1.9.5.

Source commit · [e8c8760](https://github.com/ryanmusante/ryanmusante.github.io/commit/e8c87604377811ec967be4907f4214f535428c96)

## [1.9.5] - 2026-12-25

### <a id="changed--5"></a>Changed in 1.9.5

- Increased contrast on card outlines, headings, navigation controls and the profile schematic. Brightened the section markers and coordinate labels.
- Described `reading-collecting-horror-rome-comics` as a tagged, 122-page PDF 1.7 document. Set the outer circuit gaps in `hero-blueprint.svg` to 33 SVG units. Clarified how to run scripts uploaded with mode `0644` and used `Mesen (1).cfg` as the example of a duplicate browser upload.

### <a id="fixed--5"></a>Fixed in 1.9.5

- Raised the threshold for the full-width header from 46rem to 50rem. Aligned heading links, provided 24px targets for release links and added borders for forced-color displays.
- Pointed the `Earlier releases` `[1.9.x]` quick-jump pill to the top of the `1.9.x` series (`#195---2026-12-25`), removed spaces around the introductory em-dash and recorded commit [713b4e8](https://github.com/ryanmusante/ryanmusante.github.io/commit/713b4e89b036100a08356a3b0e382254b39a2665) for version 1.9.4.

Source commit · [ec606c5](https://github.com/ryanmusante/ryanmusante.github.io/commit/ec606c5a2bc13431652767336a4b350eb1d18fb8)

## [1.9.4] - 2026-12-25

### <a id="added--5"></a>Added in 1.9.4

- Linked the hierarchical table of contents (`#toc`) and three-part reference index (`#index`) in `cachyos-tuning-audit` alongside the CachyOS `mt7925` MLO and `WFDMA0` fieldwork section (`#field-notes-for-cachyos`) in `rt-be92u-wifi-expansion-report`.

### <a id="changed--6"></a>Changed in 1.9.4

- The release notes describe Markdown tables and numbered sections in the tuning reference. See the [index record for 384fc136](https://github.com/ryanmusante/ryanmusante.github.io/blob/713b4e89b036100a08356a3b0e382254b39a2665/README.md?plain=1#L200-L204). The original revision `384fc136c14e1f50ac8e9a5f383482d02ce39ba2` is unavailable.
- Linked [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09) 1.13.0 with the Linux wireless notes and updated the [`ryanmusante` profile repository](https://github.com/ryanmusante/ryanmusante) to match.

### <a id="fixed--6"></a>Fixed in 1.9.4

- Updated `wifi-expansion-report-v1.13.pdf` page references from `v1.12.1` pagination (`page 5` and `page 17`) to `v1.13` pagination (`pages 5–6` for Ethernet, MoCA 2.5 and 6 GHz backhaul; `pages 8 and 18` for US FCC Covered List rules, `DA 26-454` and `DA 26-957`).
- Recorded commit [cf9d422](https://github.com/ryanmusante/ryanmusante.github.io/commit/cf9d4221b00781d993fe28eec0eb5977980c38bc) for version 1.9.3.

Source commit · [713b4e8](https://github.com/ryanmusante/ryanmusante.github.io/commit/713b4e89b036100a08356a3b0e382254b39a2665)

## [1.9.3] - 2026-12-25

### <a id="added--6"></a>Added in 1.9.3

- Added a 116px index header and a 72px changelog header with a processor, signal traces, decorative scale marks and a network illustration.
- Added six section icons and a 1200 × 356 diagram for the [`ryanmusante` profile repository](https://github.com/ryanmusante/ryanmusante).
- Linked the 18-model benchmark section (`#curated-18-router-multi-brand-benchmark`) in `rt-be92u-wifi-expansion-report`.

### <a id="changed--7"></a>Changed in 1.9.3

- Applied a darker background to the index, changelog and favicon. Added title dividers, section headings, focus styles and release category labels.
- Documented 18 managed files, display troubleshooting and 40 gaming settings for profile 7.312.0. See the [index record for 602ec1df](https://github.com/ryanmusante/ryanmusante.github.io/blob/cf9d4221b00781d993fe28eec0eb5977980c38bc/README.md?plain=1#L200-L202). The original tuning revision `602ec1df258a755d00004e509a6458e5543ef89f` is unavailable.
- Updated [`rt-be92u-wifi-expansion-report`](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/79d456626516354692399b592973fb352f128fd0) to the 18-model US comparison in edition 1.13.
- Linked [`zero-hour-reforged-linux-guide`](https://github.com/ryanmusante/zero-hour-reforged-linux-guide/tree/53afa5c4caeb7242db51e67f773543f0a70e6a1e) revision 59 with v6.0.1 multiplayer compatibility, launcher 2.1.0 and hotkey profile backups.

### <a id="fixed--7"></a>Fixed in 1.9.3

- Hid all six section icons in forced colors and in containers narrower than `20rem`.
- Recorded commit [afdc4eb](https://github.com/ryanmusante/ryanmusante.github.io/commit/afdc4eb49f3d3f09dec4f4862268a8127f77f6ac) for version 1.9.2.

Source commit · [cf9d422](https://github.com/ryanmusante/ryanmusante.github.io/commit/cf9d4221b00781d993fe28eec0eb5977980c38bc)

## [1.9.2] - 2026-12-25

### <a id="added--7"></a>Added in 1.9.2

- Explained how to select a revision and run a script without the executable bit.
- Clarified the installer lock, boot-entry backups and verifier exit codes. Documented the report builder’s comparison input and dashboard recording options.
- Distinguished normal and bootloader USB modes, and added notes about Steam Input and Proton log handling.
- Mirrored Keep a Changelog category prefixes (`+`, `~`, `✓` and `−`) and a monochrome `▲` safety-stop hazard marker into `@media print` so black-and-white laser printouts preserve visual differentiation across all 49 changelog subsections and the installer’s reboot warning.

### <a id="changed--8"></a>Changed in 1.9.2

- Kept the repeating scale between the two ends of the header and switched to the compact illustration below 32rem.
- Reorganized the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) into two-column tables with direct links to scripts and manuals.

### <a id="fixed--8"></a>Fixed in 1.9.2

- Removed opaque `#0d161e` background rectangles from the masthead and footer SVG schematics and split the footer datum line into two outer gradients (`calc(50% - 2.35rem)`), eliminating dark rectangular cutouts across the top radial glow and blueprint micro-grid.
- Restored link color inheritance and underline propagation on linked `<code>` tokens (`a[href] code`) across screen, print and `forced-colors` modes, aligned `.anchor-heading` permalink icons to the first line of wrapped headings (`height: 1.3em`), removed dead `< 16rem` anchor-width rules and neutralized Just the Docs’s `.main-content a` `overflow: hidden` clipping.
- Recorded commit [c86549c](https://github.com/ryanmusante/ryanmusante.github.io/commit/c86549c22c81f112812b3cf743a49c9fa612e6df) for version 1.9.1.

Source commit · [afdc4eb](https://github.com/ryanmusante/ryanmusante.github.io/commit/afdc4eb49f3d3f09dec4f4862268a8127f77f6ac)

## [1.9.1] - 2026-12-25

### <a id="added--8"></a>Added in 1.9.1

- Linked the CachyOS Proton and Wayland joystick filter notes (`#proton-and-cachyos`), Keychron WebHID and DFU device IDs (`#devices-covered`), KVM Fish companion workflow (`#using-the-fish-companion`), Vox Populi `vp-check` verification (`#check-an-installation`), CachyOS tuning audit host and 33-candidate gaming sections (`#host` and `#gaming`) and Zero Hour `profile-backup.fish` (`#back-up-and-restore-a-profile`).
- Added layered SVG diagrams, an eight-pin favicon, project markers, a footer divider and symbols for the changelog categories.

### <a id="changed--9"></a>Changed in 1.9.1

- Documented the installer lock, unsupported boot layouts, verifier permissions, report options and dashboard terminal requirements.
- Distinguished the Realtek and Intel board revisions. Added recovery warnings and KVM prerequisites.
- Added guidance on preserving router logs, checking the 10 Gb/s port assignment and testing wireless backhaul.
- Explained the Blush shopping scenarios, keyboard cable mode and controller check results.
- Updated RetroArch device support, transfer warnings, save behavior and profile filenames. Added Vox Populi launcher notes, Zero Hour backup instructions and Crostini disk requirements.
- Expanded **Version and file checks** to document repository license variations (`MIT`, `CC BY 4.0`, combined `SIL OFL 1.1` font terms, third-party exclusions and repositories without a `LICENSE` file) and `SOURCE_DATE_EPOCH` report reproduction.
- Upgraded the companion [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) into three aligned `01`–`06` domain tables covering all 24 sibling repositories.

### <a id="fixed--9"></a>Fixed in 1.9.1

- Preserved SVG aspect ratios on mobile and desktop. Hid the right side of the header below 28rem to prevent collisions.
- Kept legacy link targets out of the layout. Increased section-marker contrast, corrected forced-color spacing and allowed long checklists to flow across print pages.
- Recorded commit [a973c1e](https://github.com/ryanmusante/ryanmusante.github.io/commit/a973c1edac2faf81913f1ff5d274a6f15008208c) for version 1.9.0 and added explicit anchors to earlier `Removed` subsections.

Source commit · [c86549c](https://github.com/ryanmusante/ryanmusante.github.io/commit/c86549c22c81f112812b3cf743a49c9fa612e6df)

## [1.9.0] - 2026-12-25

### <a id="added--9"></a>Added in 1.9.0

- Added the [PBTfans Blush buying guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide/tree/637cdd73012244166eae38aae731ea29cbd5b78f) (Revision 4, nine-page PDF/UA-1 US cart, row map, import fee and builder comparison) and linked the [`ryanmusante` profile overview](https://github.com/ryanmusante/ryanmusante) so the index accounts for all 25 public repositories (`23` indexed projects, this index and the profile repository).
- Linked the existing `README.pdf` guides for `ry-install`, `ry-verify` and `gtr9-postboot-log-analysis`, plus the optional BusyBox `netstat -lntu` listener check in `rt-be92u-ssh-audit`.
- Added an inline SVG blueprint reticle favicon and dark `theme-color` metadata to `head_custom.html` without adding extra files to the six-file root tree.
- Added systems-engineering vector artwork to `project.css`: an orthographic blueprint micro-grid backdrop, a schematic masthead with decorative scale marks, section telemetry badges, directional card reticles, a verification shield emblem and changelog navigation pills.

### <a id="changed--10"></a>Changed in 1.9.0

- Updated eight project links. The installer, verifier, dashboard, ISO kit and KVM guide shared the **7.312.0** workstation baseline. The tuning brief still covered **7.311.0**. The new references were `ry-install` ([82d7513](https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b)), `ry-verify` ([b179ac7](https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359)), `gtr9-postboot-log-analysis` `7.42.0` ([663a185](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde)), `ry-dashboard` `1.9.0` ([7a587f9](https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b)), `cachyos-gtr9-iso` `7.312.0` ([eec5804](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92)), `cachyos-kvm-configuration` `7.3.0` ([7ddbe83](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4)), `rt-be92u-ssh-audit` December 23 revision ([ab20794](https://github.com/ryanmusante/rt-be92u-ssh-audit/tree/ab20794662c1c7d3428ef79d959a4224afcaeb88)) and `keychron-udev` `1.7.4` ([7c8972d](https://github.com/ryanmusante/keychron-udev/tree/7c8972d231e89935f706e61f60440d3a8a4605c4)).
- Documented Strix Halo UMA `GTT` and Wi-Fi 7 MLO reporting in `ry-dashboard` `1.9.0`, non-interactive `sudo -n` `/boot` probing in `cachyos-gtr9-iso` `7.312.0`, 75 indexed listings and `--self-test` in `cachyos-kvm-configuration` `7.3.0`, and root and daemon checks in `keychron-udev` `1.7.4`. An incomplete device inventory can return `5` during `--verify` or `--install`. The rule check (`--check`) warns and reports its result.
- Renamed section `04` from “Input and audio” to “Keyboards and input” while preserving the `#input-and-audio` bookmark.
- Declared `jekyll-relative-links` and `jekyll-seo-tag` explicitly alongside `jekyll-include-cache` in `_config.yml` so local Jekyll builds match hosted GitHub Pages link rewriting and SEO tag output.

### <a id="removed--2"></a>Removed in 1.9.0

- Removed the retired `strix-halo-guide` fork entry and purged the orphaned `[reconnect-soundbar]` and `[soundbar-test]` reference definitions left after the December 23 README edit.

### <a id="fixed--10"></a>Fixed in 1.9.0

- Corrected the introduction to match the 23 project entries.
- Replaced `li > p:nth-child(3)`, which applied a warning style to the third paragraph of **RetroArch per-core profiles**. The new selector matches a paragraph with a direct `strong.stop` child in any position.
- Replaced inline run-on paragraph concatenation in `@media print` with a clean two-column specification grid that preserves paragraph boundaries, section numbers and hazard callout rules on paper, and suppressed screen background artwork in print and forced-colors modes.
- Recorded the shared 1.8.7–1.8.10 commit and its December 23 follow-up.

Source commit · [a973c1e](https://github.com/ryanmusante/ryanmusante.github.io/commit/a973c1edac2faf81913f1ff5d274a6f15008208c)

## [1.8.10] - 2026-12-23

### <a id="added--10"></a>Added in 1.8.10

- Listed the files to back up before switching Vox Populi versions.
- Identified `build-linux/ZeroHourReforged` as the folder a Zero Hour source build replaces.
- Added separate backup steps for router settings and SSD data, plus baseline tests for Wi-Fi expansion.
- Documented USB activation before the first Mecha 65 pairing.
- Added a check for the Kenwood unit’s market of sale before selecting firmware.

### <a id="fixed--11"></a>Fixed in 1.8.10

- Clarified which menu to use for Vox Populi saves. A regular installation uses **MODS** and **NEXT**. A modpack uses the main menu.

## [1.8.9] - 2026-12-23

### <a id="added--11"></a>Added in 1.8.9

- Documented how to pass a Steam AppID for games other than Deathtrap and collect a Proton trace.
- Explained how to rerun the Yamaha soundbar service after desktop audio starts.

### <a id="fixed--12"></a>Fixed in 1.8.9

- Warned that the ISO builder can modify `/usr/bin/mkarchiso` on the build host.
- Flagged older Crostini checkpoints that can cause setup to skip steps.
- Removed duplicate print navigation that could leave the changelog with a page containing only links.

## [1.8.8] - 2026-12-23

### <a id="fixed--13"></a>Fixed in 1.8.8

- Identified the `regex-easyesc` feature that the installer and verifier require in fish.
- Clarified that a Keychron permission check covers only the current device mode. Explained how to test Launcher without flashing firmware.
- Documented when to restart RetroArch and which settings to adjust with a custom global configuration.
- Explained how to regain access to Sega CD and Nintendo 64 saves after changing core options.

## [1.8.7] - 2026-12-23

### <a id="changed--11"></a>Changed in 1.8.7

- Checked all 24 repository links and updated nine project references. The standalone installer and verifier moved to 7.312.0, the report builder to 7.42.0 and the tuning audit to 7.311.0.
- Updated both RetroArch guides and clarified when to verify a configuration uploaded to the Apple TV.

### <a id="fixed--14"></a>Fixed in 1.8.7

- Corrected page references for the Mecha 65 and comics guides, and updated the Vox Populi installation paths.
- Clarified which bootloader IDs the Keychron rules cover.
- Kept the final checklist and the earliest changelog entries with their headings in print.

Versions 1.8.7–1.8.10 share commit [272ba3d](https://github.com/ryanmusante/ryanmusante.github.io/commit/272ba3d2f7b7aa11eeba0558c12a120f131203e7). Commit [391a576](https://github.com/ryanmusante/ryanmusante.github.io/commit/391a57622237215937b5b5fc246529e0196aab63) later removed the Yamaha soundbar entry from the README while retaining version 1.8.10.

## [1.8.6] - 2026-12-17

### <a id="added--12"></a>Added in 1.8.6

- Linked each of the 24 projects to a reviewed revision while keeping project titles linked to the live repositories.

### <a id="changed--12"></a>Changed in 1.8.6

- Updated the standalone installer and verifier to 7.311.0 and the report builder to 7.41.0. Kept separate version references for the ISO kit, KVM guide, dashboard and tuning audit.
- Updated the BIOS, keyboard, Kenwood and strategy game entries.
- Replaced outdated worksheet directions with worked examples in the Wi-Fi, Steam Link, reading and print guides.

### <a id="fixed--15"></a>Fixed in 1.8.6

- Distinguished the full workstation audit from the silent probe and explained how RetroArch handles shared and per-core options.
- Corrected the router audit’s SSH prerequisites and removed the suggestion to test TRIM.
- Reserved space for heading links and focus outlines on narrow screens and at small text sizes. Kept outlines inside navigation cells in forced colors and separated adjoining paragraphs in print.
- Linked the shared December 15 commit and corrected the record of files uploaded on December 12.

Source commit · [ab8914b](https://github.com/ryanmusante/ryanmusante.github.io/commit/ab8914b6f3a1051c23eb63b6b805eccaa6b8970b)

## [1.8.5] - 2026-12-15

### <a id="fixed--16"></a>Fixed in 1.8.5

- Clarified where RetroArch loads per-core files and documented the global profile’s sync and playlist limits.
- Added a warning to back up custom boot entries and explained the scope of the silent verifier.
- Clarified the KVM recovery steps and the Keychron installer’s `jq` requirement.
- Made heading links visible on touchscreens and distinguished neighboring navigation cells in forced colors.

## [1.8.4] - 2026-12-15

### <a id="fixed--17"></a>Fixed in 1.8.4

- Kept heading links and keyboard focus outlines on the page when readers enlarged the text.
- Adjusted navigation and project columns to fit the available width at the selected text size. Kept section numbers together.

## [1.8.3] - 2026-12-15

### <a id="added--13"></a>Added in 1.8.3

- Added the GTRPR09 firmware comparison and links to the Wi-Fi report’s 22 designs and the 40-page Print Plan guide with its expanded index.

### <a id="changed--13"></a>Changed in 1.8.3

- Added `head_custom.html` and `project.css` alongside the four existing files at the repository root. Jekyll reads `head_custom.html` there and loads `project.css` after the theme’s light print stylesheet.
- Grouped workstation tools by task, separated project names from instructions and aligned the section links with the reading order. Preserved existing bookmarks.
- Reviewed all 24 project repositories, updated the tuning audit to 7.310.0 revision 2 and expanded the warning about incomplete boot files.
- Clarified joystick detection, Crostini recovery and Kenwood version checks.

Versions 1.8.3–1.8.5 share commit [9cbce88](https://github.com/ryanmusante/ryanmusante.github.io/commit/9cbce888a14286d207cf81ea3e1ed68d5cd543f7). The README advanced directly from 1.8.2 to 1.8.5.

## [1.8.2] - 2026-12-12

### <a id="changed--14"></a>Changed in 1.8.2

- Updated the RetroArch setup guide to edition 5 and Reading & Collecting to revision 17. Linked the matching keyboard guide.
- Clarified log privacy, device access, Bluetooth playback, firmware applicability and the difference between requested and measured stream quality.
- Linked missing index commits and identified releases that shared an upload.

### <a id="removed--3"></a>Removed in 1.8.2<a id="removed"></a>

- Removed stylesheet links from both Markdown files while preserving section bookmarks.

### <a id="fixed--18"></a>Fixed in 1.8.2

- Distinguished the standalone installer and verifier at 7.310.0 from the ISO, KVM and dashboard references to 7.309.0 and the tuning audit at 7.302.0. Added the installer’s boot failure warning.
- Corrected the ISO rebuild instructions. Both replacement modes retain the old tree. The force option skips host verification and relaxes source checks while requiring the scripts to agree.
- Corrected the reading paths, indexes and worksheet page.

The [1.8.2 upload](https://github.com/ryanmusante/ryanmusante.github.io/commit/15085a9083a7a4de7551269e3b8e49e981411633) changed only the README, changelog and Pages configuration. The December 15 upload supplied the head fragment and stylesheet required for the planned focus and print changes.

## [1.8.1] - 2026-12-07

### <a id="changed--15"></a>Changed in 1.8.1

- Replaced the KVM 7.1.0 Markdown guide with the [7.2.0 PDF and fish companion](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/cbcd483a17ded5c849421f17fb9e20748d7f4552). The offline procedure stages the companion and both pinned 7.309.0 checkouts before disconnecting the guest.
- Linked the [32-page Print Plan edition](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/3ef8b00cefbd288d882850835fe74b6e1cd5ce97), which retained all 66 records and gave the three-printer quote worksheet its own page.
- Added the revision, page and entry counts, and hardcover worksheet location for [Reading & Collecting revision 14](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/0c799c59785dbd5bb939ae0b5e0dab1589037d07).
- Documented the ISO kit’s force option as it worked at the time. Identified the profile used by the dashboard and tuning brief.
- Clarified Keychron rule and device-access checks and how RetroArch’s global and per-core packages work together.

The December 7 notes record a review of the index and all 24 projects. KVM and Print Plan changed files between 1.8.0 and the first 1.8.1 upload. The dashboard changed between the two 1.8.1 uploads. The [later Keychron commit](https://github.com/ryanmusante/keychron-udev/commit/6267cb707ae28d9fe78ffc881c4d3b38ece0c22f) had the same file tree as its parent.

Source commits · [bef0079](https://github.com/ryanmusante/ryanmusante.github.io/commit/bef0079847983bcf0407dc407802de7ff89b9d32) · [b574253](https://github.com/ryanmusante/ryanmusante.github.io/commit/b574253112d9981a4db0fbf8f392769b788d02ec). The second upload removed the ISO version comparison and its source links while retaining version 1.8.1.

## [1.8.0] - 2026-12-07

### <a id="changed--16"></a>Changed in 1.8.0

- Replaced the “Start here” task table with six subject links. Moved installer requirements and the ISO’s network prerequisite beside their respective projects.
- Grouped Apple TV projects and the two CachyOS strategy games while preserving earlier section bookmarks.
- Shortened project descriptions and consolidated release guidance.

Source commit · [7227293](https://github.com/ryanmusante/ryanmusante.github.io/commit/722729383bd296f102af92bf3c91c902af8e4dde)

## [1.7.2] - 2026-12-07

### <a id="fixed--19"></a>Fixed in 1.7.2

- Linked the [KVM 7.1.0 procedure](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/eaf53cc92ede39438f04ea939a358f8b7d230842) at its source revision after the standalone Markdown guide left the default branch.
- Documented the cached sudo credential required for the silent workstation probe and identified hidden and read-only controls in the firmware catalog.
- Clarified which account receives Keychron device access and how to select another Yamaha soundbar in the reconnect service.
- Added the FinalBurn Neo exception for existing core options. Distinguished Steam Link measurements of the received stream from host capture.
- Reserved space for heading links and keyboard focus outlines on narrow screens. Moved the legacy Civilization V bookmark into the heading to keep it with the entry in print.

## [1.7.1] - 2026-12-07

### <a id="fixed--20"></a>Fixed in 1.7.1

- Corrected the December 7 Print Plan catalog total to 66. The [revised edition](https://github.com/ryanmusante/print-plan-and-collectors-guide/commit/9e86b62c30e849992234709b8c85e22af4286301) retained the original 65 IDs and added `E22`.
- Linked the ISO kit’s version number to its declaration in the pinned setup script.
- Clarified when to fetch pinned sources, remove the network adapter and verify that the guest is offline before a cold backup.
- Kept release citations with their preceding lists in print where space permitted.
- Clarified how the historical TTB Label Verify browser demo loaded its runtime.
- Linked the index license on GitHub for browser viewing.

Versions 1.7.1 and 1.7.2 share commit [2ed5437](https://github.com/ryanmusante/ryanmusante.github.io/commit/2ed5437f5e3a2342b04cf2e3125cf4a3d6687a76). The README advanced directly from 1.7.0 to 1.7.2.

## [1.7.0] - 2026-12-07

### <a id="added--14"></a>Added in 1.7.0

- Added the Print Plan & Collector’s Guide for ordering a single full-color book in the United States and identifying horror-comic campaign editions. The December 7 catalog listed 24 projects, including one fork, plus this index.

### <a id="changed--17"></a>Changed in 1.7.0

- Pinned the Just the Docs theme for the index and changelog. Each page gained a single main heading, a “Skip to main content” link and keyboard-accessible section links.
- Applied dark colors on screen and a light stylesheet in print. Enabled task table wrapping on narrow screens and discouraged print breaks after headings and within rows and project entries.

### <a id="fixed--21"></a>Fixed in 1.7.0

- Updated the verifier’s silent checks, KVM networking and recovery steps, and supported browsers for Keychron Launcher.
- Corrected the soundbar service’s success condition and added a playback check.
- Linked the ISO kit’s conflicting version references and explained how to identify the required installer and verifier.
- Clarified the Proton trace check, the Steam Link trial target and the scope of the post-boot report’s follow-up commands.
- Corrected the 1.5.x and 1.6.0 release notes to distinguish proposed designs from files in the original commits. Linked those commits.

Source commit · [ccdead3](https://github.com/ryanmusante/ryanmusante.github.io/commit/ccdead37e4386aba0d96553279e803260f8d6e95)

## [1.6.0] - 2026-12-06

### <a id="changed--18"></a>Changed in 1.6.0

- Updated the README version and release notes. The notes proposed dark screen colors and a light print background. The commit contained no stylesheet changes.

Source commit · [b18bd28](https://github.com/ryanmusante/ryanmusante.github.io/commit/b18bd286d929771c34ed5ade919e8cc72c3c47e1)

## [1.5.2] - 2026-12-06

### <a id="fixed--22"></a>Fixed in 1.5.2

- Documented the workstation verifier’s silent probe, the settings it covers and how to interpret its result. Clarified that the ISO installer downloads packages for the target.
- Distinguished the soundbar’s Bluetooth connection from A2DP output and identified the PipeWire check for audio readiness.
- Distinguished the 1440p Steam Link stream from the Apple TV’s 4K HDMI output.
- Specified print refinements for wide paper, heading spacing and footer placement.
- Identified 1.4.0 as the release that assigned versions 1.0.0 through 1.3.0 retrospectively.

Versions 1.5.0–1.5.2 share commit [d4afc6e](https://github.com/ryanmusante/ryanmusante.github.io/commit/d4afc6ef49f98005e74ae4f579f4c9ddc6bd199f).

## [1.5.1] - 2026-12-06

### <a id="fixed--23"></a>Fixed in 1.5.1

- Added release numbers to changelog category headings and supplied short bookmarks, including `#added` and `#fixed`. The notes specified how screen readers should announce sections with permalink controls.
- Specified print behavior for project entries, table rows, headings and margins.
- Linked the workstation setup task directly to installer requirements. Clarified the public repository count and the date of the Strix Halo fork’s source snapshot.

## [1.5.0] - 2026-12-06

### <a id="added--15"></a>Added in 1.5.0<a id="added"></a>

- Added four projects to the index and task table. Mechanical Keyboards & Accessories covered buying and Mecha 65 ownership. PC-to-TV Game Streaming covered Steam Link at 1440p. Zero Hour Reforged covered a native CachyOS build. Reading & Collecting covered horror and Roman comics.
- Added a “Reading and collecting” section and dedicated subsections for Steam Link and Zero Hour Reforged.

### <a id="changed--19"></a>Changed in 1.5.0<a id="changed"></a>

- Reconciled the catalog with the public GitHub account, which listed 23 projects, including one fork, plus this index.
- Revised the task table to distinguish streaming from local emulation, firmware lookup from installation and live monitoring from post-boot analysis.
- Updated the Pages descriptions for the home page and changelog. The notes described a shared layout with a main-content landmark, keyboard-accessible section links and underlined links in body text and tables.
- Grouped release history by change type, linked historical commits and added a return link to the project index.

### <a id="fixed--24"></a>Fixed in 1.5.0<a id="fixed"></a>

- Replaced three redirected repository names with `gtr9-pro-bios-reference`, `rt-be92u-wifi-expansion-report` and `vox-populi-linux-guide` throughout the index.
- Distinguished the shared RetroArch v5.8 configuration from the setup guide’s edition and the per-core package revision. Identified the 14 configuration files as seven pairs of overrides and core options.
- Corrected the Vox Populi entry to describe the illustrated PDF, edition comparison, required DLC folders and alternate Steam instructions.
- Specified JSONL inputs and attachment options for the post-boot report. Clarified log output, release pins and document verification in the engineering conventions.
- Retained the changelog’s Markdown heading and the index’s `#systems-field-notes` and `#platform-guides` bookmarks. The notes also specified a separate browser title.

## [1.4.0] - 2026-12-05

### <a id="added--16"></a>Added in 1.4.0<a id="added-1"></a>

- Added the MIT license and this changelog. The original release notes recorded the same license in 13 of the 18 other original repositories.
- Added the version and changelog link below the README title and identified the index license in the footer.
- Matched the Pages site title to the README heading, set the “Project index” tagline, supplied page descriptions and configured punctuation handling. Set `github.license` to `false` to suppress Primer’s optional “Improve this page” footer.

### <a id="changed--20"></a>Changed in 1.4.0<a id="changed-1"></a>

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

### <a id="changed--21"></a>Changed in 1.3.0<a id="changed-2"></a>

- Converted the section tables to lists and retained the “Start here” table. Each entry paired the repository name with a task and a short, project-specific description.
- Documented the shared installer and verifier version and the installer’s Ryzen AI Max hardware check.
- Reworded four “Start here” goals. Directed RetroArch users to the setup guide before the per-core configurations.
- Restored the GPU alongside the CPU in the introduction and named keyboards and Bluetooth audio. Revised five of the six engineering conventions.

Source commit · [ed708df](https://github.com/ryanmusante/ryanmusante.github.io/commit/ed708df53fb4135a12ac51fe571b399ff08aee36)

## [1.2.0] - 2026-11-25

### <a id="added--17"></a>Added in 1.2.0<a id="added-2"></a>

- Added the “Reproducible Linux workstation engineering” introduction, an “All repositories” link and a “Start here” table with ten goals. Expanded navigation from five section links to seven.
- Added six engineering conventions and gave builds and reference guides their own section.

### <a id="changed--22"></a>Changed in 1.2.0<a id="changed-3"></a>

- Condensed the introduction around the CPU, the four host projects and the rest of the collection. Moved “Network” ahead of “Input and audio.”
- Grouped the four host projects by task and documented that the installer and verifier release as a pair.
- Added task labels to builds, network and platform entries. Centralized repository links and shortened descriptions.

### <a id="removed--4"></a>Removed in 1.2.0<a id="removed-1"></a>

- Removed the worked CPU example and its deep links.
- Withdrew “Quick start,” “Field notes,” “Reference platform” and “Release index” the same evening they first appeared.

Source commits · [e6b2e53](https://github.com/ryanmusante/ryanmusante.github.io/commit/e6b2e530e29c26adf46f7475480260adfd01c24d) · [36f0343](https://github.com/ryanmusante/ryanmusante.github.io/commit/36f03439c47cee708fcb2d14cf0415fea74f4d6f)

## [1.1.0] - 2026-11-23

### <a id="added--18"></a>Added in 1.1.0<a id="added-3"></a>

- Added profile and website links, section navigation and footer links to all repositories and the index source.
- Added the Strix Halo fork, bringing the catalog to 19 projects.
- Added a worked example that used the verifier and dashboard to investigate a change in CPU behavior.

### <a id="changed--23"></a>Changed in 1.1.0<a id="changed-4"></a>

- Replaced the short-lived “Systems field notes” title with “Ryan Musante · Systems Engineering” and preserved its old bookmark.
- Used descriptive link titles for 13 of the 19 projects in the final revision. Added details on Calamares, v2.2 firmware and the Kenwood DDX5707S and DDX57S.
- Made “Builds and reference guides,” “RetroArch on Apple TV 4K” and “Platform guides” subsections.

Source commits · [294c224](https://github.com/ryanmusante/ryanmusante.github.io/commit/294c224cd27c1dbfe43459f77de856c14d552132) · [102e3f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/102e3f76408062c63c9db3abced0a35fdbdf3c80) (no file changes) · [d330550](https://github.com/ryanmusante/ryanmusante.github.io/commit/d3305500a64c44b505ec5079b8035a2197095bec)

## [1.0.0] - 2026-11-21

### <a id="added--19"></a>Added in 1.0.0<a id="added-4"></a>

- Published the first portfolio index in place of the placeholder. Four tables covered 18 repositories across CachyOS on the GTR9 Pro, input and audio, networking, and games and other devices.

Source commit · [eaafc15](https://github.com/ryanmusante/ryanmusante.github.io/commit/eaafc15648d28b17f6988f30d0ccc3af12b8fcf4)

## Before 1.0.0

- **2026-11-03** · Reduced the placeholder README heading to a single `#`. [4c791f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/4c791f73e70732c0287e10903ef4af2d869015d5)
- **2026-10-08** · Removed TTB Label Verify, including `ttb_verify.py`, `index.html` and `sample_labels/`. Replaced the README with a one-line placeholder. [86db75a](https://github.com/ryanmusante/ryanmusante.github.io/commit/86db75a12276c2f0c580b786a5cf6c53683bb55c) · [c386e1f](https://github.com/ryanmusante/ryanmusante.github.io/commit/c386e1fcab643760af30272a8a5b2d4aa5d58e37) · [5e2f59c](https://github.com/ryanmusante/ryanmusante.github.io/commit/5e2f59c8c1956252ccebaf76e72793e40928c8b6) · [41a515f](https://github.com/ryanmusante/ryanmusante.github.io/commit/41a515fac56e5d43e93cb94a4397f99b9495c3df)
- **2026-06-09** · Published TTB Label Verify 3.2.0, an offline command-line label checker with sample labels and a changelog in its README. The browser demo loaded Pyodide from jsDelivr. [485aa9b](https://github.com/ryanmusante/ryanmusante.github.io/commit/485aa9b0b4c80eb466170fee3add724b779156de)

[Back to top](#project-changelog) <span>·</span> [Return to the project index](README.md)

[2.4.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/4deaaaf...3e2efe1
[2.3.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/6f4e758...4deaaaf
[2.1.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/afefd0b...6f4e758
[2.0.9]: https://github.com/ryanmusante/ryanmusante.github.io/compare/71470c9...afefd0b
[2.0.7]: https://github.com/ryanmusante/ryanmusante.github.io/compare/42cb68c...71470c9
[2.0.6]: https://github.com/ryanmusante/ryanmusante.github.io/compare/3988458...42cb68c
[2.0.5]: https://github.com/ryanmusante/ryanmusante.github.io/compare/864379a...3988458
[2.0.4]: https://github.com/ryanmusante/ryanmusante.github.io/compare/fd8f2fc...864379a
[2.0.0]: https://github.com/ryanmusante/ryanmusante.github.io/compare/20d40ff...fd8f2fc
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
[1.8.10]: https://github.com/ryanmusante/ryanmusante.github.io/compare/ab8914b...391a576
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
