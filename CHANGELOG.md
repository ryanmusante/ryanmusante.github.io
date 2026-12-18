# Project changelog

<a id="changes-for-ryanmusantegithubio"></a>[Return to the project index](README.md)

Releases appear newest first, using Pacific dates. Version 1.4.0 assigned numbers to earlier revisions using their commit dates. Three groups of releases each share a commit — 1.5.0–1.5.2, 1.7.1–1.7.2 and 1.8.3–1.8.5.

**Earlier releases** [1.8.x](#185---2026-12-15) [1.7.x](#172---2026-12-07) [1.6.x](#160---2026-12-06) [1.5.x](#152---2026-12-06) [1.4.x](#140---2026-12-05) [1.3.x](#130---2026-11-26) [1.2.x](#120---2026-11-25) [1.1.x](#110---2026-11-23) [1.0.x](#100---2026-11-21) [Before 1.0](#before-100)

## 1.8.6 - 2026-12-17

### Fixed in 1.8.6

- Checked all 24 project repositories. Kept project titles linked to the live repositories and added a link to a reviewed revision for every project.
- Updated the index to reflect version 7.311.0 of the standalone installer and verifier and version 7.41.0 of the report builder. Distinguished the full audit from the silent probe. Retained the separate versions used by the ISO kit, KVM guide, dashboard and tuning audit.
- Updated the BIOS, keyboard and Kenwood references. Corrected the router audit’s SSH prerequisites and removed the suggestion to test TRIM. Clarified the difference between shared and per-core RetroArch options.
- Replaced outdated worksheet directions with the worked examples in the Wi-Fi, Steam Link, reading and print guides. Updated the two strategy game entries and the coverage of published checksums.
- Reserved space for heading links and keyboard focus at small text sizes and narrow widths. Kept navigation outlines inside their cells in forced colors and separated adjacent paragraphs in print.
- Linked the shared December 15 source commit and corrected the account of the December 12 upload.

## 1.8.5 - 2026-12-15

### Fixed in 1.8.5

- Clarified where RetroArch loads per-core files. Added the global profile’s sync and playlist limits.
- Added a backup warning for custom boot entries and explained what the silent verifier checks. Clarified the KVM recovery steps and the Keychron installer’s `jq` requirement.
- Made heading links visible on touchscreens and kept navigation cells distinct in forced colors.

## 1.8.4 - 2026-12-15

### Fixed in 1.8.4

- Kept heading links and keyboard focus outlines inside the page when readers enlarge the text.
- Adjusted navigation and project columns to fit the available width at the chosen text size. Section numbers stay together.

## 1.8.3 - 2026-12-15

### Changed in 1.8.3

- Placed all six source files in the repository root. Jekyll reads `head_custom.html` from that directory and loads `project.css` after the theme’s light print stylesheet.
- Grouped workstation tools by task, separated project names from instructions and aligned the section links with the reading order. Preserved existing bookmarks.
- Reviewed all 24 project repositories. Updated the tuning audit to 7.310.0 revision 2 and expanded the warning about incomplete boot files. Added the GTRPR09 firmware comparison and linked the 22-design Wi-Fi report.
- Clarified joystick detection, Crostini recovery and Kenwood version checks. Linked the 40-page Print Plan guide and its expanded index.

Source commit for 1.8.3 through 1.8.5 · [9cbce88](https://github.com/ryanmusante/ryanmusante.github.io/commit/9cbce888a14286d207cf81ea3e1ed68d5cd543f7). The README advanced directly from 1.8.2 to 1.8.5.

## 1.8.2 - 2026-12-12

### Fixed in 1.8.2

- Distinguished the standalone installer and verifier at 7.310.0 from the ISO, KVM and dashboard references to 7.309.0 and the tuning audit at 7.302.0. Added the installer’s boot failure warning.
- Corrected the ISO rebuild instructions. Both replacement modes preserve the old tree. The force option skips host verification and relaxes source checks while still requiring agreement between the scripts.
- Updated the RetroArch setup guide to edition 5 and Reading & Collecting to revision 17. Linked the matching keyboard guide and corrected the reading paths, indexes and worksheet page.
- Clarified log privacy, device access, Bluetooth playback, firmware applicability and the difference between a requested stream and its measured output.
- Removed the stylesheet links from both Markdown files and retained the existing section bookmarks. The planned focus and print changes depended on two files missing from this upload.
- Linked the missing index commits and identified the releases that shared an upload.

The [1.8.2 upload](https://github.com/ryanmusante/ryanmusante.github.io/commit/15085a9083a7a4de7551269e3b8e49e981411633) changed only the README, changelog and Pages configuration. The December 15 upload supplied the head fragment and custom stylesheet.

## 1.8.1 - 2026-12-07

### Changed in 1.8.1

- Replaced the KVM 7.1.0 Markdown link with the 7.2.0 PDF and its fish companion. The offline procedure stages both pinned 7.309.0 checkouts and the companion before disconnecting the guest. [KVM release files](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/cbcd483a17ded5c849421f17fb9e20748d7f4552)
- Updated Print Plan to the 32-page edition. Its three-printer quote worksheet has its own page, and the catalog retains all 66 records. Added the revision, page count, entry count, and hardcover worksheet location for the separate Reading & Collecting guide. [Print Plan edition](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/3ef8b00cefbd288d882850835fe74b6e1cd5ce97) · [Reading & Collecting revision 14](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/0c799c59785dbd5bb939ae0b5e0dab1589037d07)
- Described the ISO kit’s force option as it worked at the time. Identified the profile used by the dashboard and tuning brief. Expanded the list of guides that publish a digest for their PDF.
- Clarified the Keychron rule and device-access checks, and how the RetroArch global and per-core packages work together.

The December 7 notes report a review of the index and all 24 projects. KVM and Print Plan changed files after 1.8.0. The [later Keychron commit](https://github.com/ryanmusante/keychron-udev/commit/6267cb707ae28d9fe78ffc881c4d3b38ece0c22f) has the same file tree as its parent.

Source commits · [bef0079](https://github.com/ryanmusante/ryanmusante.github.io/commit/bef0079847983bcf0407dc407802de7ff89b9d32) · [b574253](https://github.com/ryanmusante/ryanmusante.github.io/commit/b574253112d9981a4db0fbf8f392769b788d02ec). The second upload removed the ISO version comparison and its source links while retaining version 1.8.1.

## 1.8.0 - 2026-12-07

### Changed in 1.8.0

- Removed the “Start here” task table. The index opens with six subject links. Installer requirements and the ISO’s network prerequisite now appear alongside their projects.
- Grouped the Apple TV projects and the two CachyOS strategy games, keeping earlier section bookmarks. Shortened the project descriptions and consolidated release and checksum guidance.

Source commit · [7227293](https://github.com/ryanmusante/ryanmusante.github.io/commit/722729383bd296f102af92bf3c91c902af8e4dde)

## 1.7.2 - 2026-12-07

### Fixed in 1.7.2

- Linked the [KVM 7.1.0 procedure](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/eaf53cc92ede39438f04ea939a358f8b7d230842) at its source revision after the standalone Markdown guide was removed from the default branch.
- Documented the cached sudo credential required for the silent workstation probe and identified hidden and read-only controls in the firmware catalog.
- Clarified which user receives Keychron device access and how to select a different Yamaha soundbar in the reconnect service.
- Added the FinalBurn Neo exception for existing core options. Specified which Steam Link measurements describe the received stream and which describe host capture.
- Reserved room for heading links and their keyboard focus outlines on narrow screens. Moved the legacy Civilization V bookmark into the heading so the heading and its entry stay together in print.

## 1.7.1 - 2026-12-07

### Fixed in 1.7.1

- Corrected the Print Plan guide’s December 7 catalog total to 66. The [revised edition](https://github.com/ryanmusante/print-plan-and-collectors-guide/commit/9e86b62c30e849992234709b8c85e22af4286301) retains the original 65 IDs and adds E22.
- Linked the ISO kit’s version number to its declaration in the pinned setup script.
- Clarified when to fetch the pinned sources, remove the network adapter and verify the guest is offline before its cold backup.
- Adjusted print styles to keep release citations with the preceding list where space permits.
- Clarified how the historical TTB Label Verify browser demo loaded its runtime.
- Linked to the index license on GitHub so readers could view it in the browser.

Source commit for 1.7.1 and 1.7.2 · [2ed5437](https://github.com/ryanmusante/ryanmusante.github.io/commit/2ed5437f5e3a2342b04cf2e3125cf4a3d6687a76). The README advanced directly from 1.7.0 to 1.7.2.

## 1.7.0 - 2026-12-07

### Added in 1.7.0

- Added the Print Plan & Collector’s Guide, which covers ordering one full-color book in the United States and identifying horror-comic campaign editions. The December 7 catalog lists 24 projects, including one fork, plus this index.

### Changed in 1.7.0

- Switched the index and changelog to a pinned version of the Just the Docs theme. Each page has one main heading, a “Skip to main content” link, and keyboard-accessible section links.
- Applied dark colors on screen and a light stylesheet for print. The task table wraps on narrow screens. Print styles discourage breaks after headings and within table rows and project entries.

### Fixed in 1.7.0

- Updated the verifier’s silent checks, the KVM guide’s network and recovery procedure, and the browsers documented for Keychron Launcher. Corrected the soundbar service’s success condition and added a playback check.
- Linked the ISO kit’s mismatched version references and explained how to identify the required installer and verifier. Clarified the Proton trace check, the Steam Link trial target, and the scope of the post-boot report’s follow-up commands.
- Corrected the 1.5.x and 1.6.0 release notes to distinguish the recorded design from the files in those releases. Linked the entries to the original commits.

Source commit · [ccdead3](https://github.com/ryanmusante/ryanmusante.github.io/commit/ccdead37e4386aba0d96553279e803260f8d6e95)

## 1.6.0 - 2026-12-06

### Changed in 1.6.0

- The release notes specified dark colors for screen and a light background for print. This commit changed only the README version and the notes.

Source commit · [b18bd28](https://github.com/ryanmusante/ryanmusante.github.io/commit/b18bd286d929771c34ed5ade919e8cc72c3c47e1)

## 1.5.2 - 2026-12-06

### Fixed in 1.5.2

- Documented the workstation verifier’s silent probe, the settings it covers, and how to read its result. Clarified that the ISO installer downloads packages for the target.
- Distinguished the soundbar’s Bluetooth connection from its A2DP output and identified the PipeWire check for audio readiness.
- Distinguished the 1440p Steam Link stream from the Apple TV’s 4K HDMI output.
- Specified print refinements for wide paper, heading spacing, and footer placement.
- Identified version 1.4.0 as the source of the retrospective numbers for versions 1.0.0 through 1.3.0.

Source commit for 1.5.0 through 1.5.2 · [d4afc6e](https://github.com/ryanmusante/ryanmusante.github.io/commit/d4afc6ef49f98005e74ae4f579f4c9ddc6bd199f)

## 1.5.1 - 2026-12-06

### Fixed in 1.5.1

- Added release numbers to changelog category headings and supplied short bookmark aliases, including `#added` and `#fixed`. The release notes also specified how screen readers should announce sections with permalink controls.
- Specified print behavior for project entries, table rows, headings, and page margins.
- Linked the workstation setup task directly to the installer requirements. Clarified the public repository count and the date of the source snapshot held by the Strix Halo fork.

## 1.5.0 - 2026-12-06

### <a id="added"></a>Added in 1.5.0

- Added four projects to the index and its task table. Mechanical Keyboards & Accessories covers buying and Mecha 65 ownership. PC-to-TV Game Streaming covers Steam Link at 1440p. Zero Hour Reforged covers a native CachyOS build. Reading & Collecting covers horror and Roman comics.
- Added a Reading and collecting section and dedicated subsections for Steam Link and Zero Hour Reforged.

### <a id="changed"></a>Changed in 1.5.0

- Reconciled the catalog with the public GitHub account. At the time, it listed 23 projects, including one fork, plus this index.
- Revised the task table to distinguish streaming from local emulation, firmware lookup from installation, and live monitoring from post-boot analysis.
- Updated the GitHub Pages descriptions for the home page and changelog. The release notes described a shared layout with a main-content landmark, keyboard-accessible section links, and underlined links in body text and tables.
- Organized the release history by change type and linked the historical commits. Added a return link to the project index.

### <a id="fixed"></a>Fixed in 1.5.0

- Replaced three redirected repository names with their current names throughout the index. The BIOS reference is `gtr9-pro-bios-reference`, the Wi-Fi report is `rt-be92u-wifi-expansion-report`, and the Vox Populi guide is `vox-populi-linux-guide`.
- Distinguished the shared RetroArch v5.8 configuration from the setup guide’s documentation edition and the per-core package revision. Identified the 14 configuration files as seven override and core-option pairs.
- Corrected the Vox Populi entry to describe the illustrated PDF, edition comparison, required DLC folders, and alternate Steam instructions.
- Specified the post-boot report’s JSONL inputs and the scope of its attachment option. Clarified log output, release pins, and document verification in the engineering conventions.
- Kept the changelog’s Markdown heading. The notes also specified a separate browser title. Preserved the historical `#systems-field-notes` and `#platform-guides` destinations in the index.

## 1.4.0 - 2026-12-05

### <a id="added-1"></a>Added in 1.4.0

- Added the MIT license and this changelog. The original release notes recorded the same license in 13 of the 18 other original repositories.
- Added a version line and changelog link below the README title, and identified the index license in the footer.
- Matched the Pages site title to the README heading, set the “Project index” tagline, supplied page descriptions, and configured punctuation handling. Set `github.license` to `false` to suppress Primer’s optional “Improve this page” footer.

### <a id="changed-1"></a>Changed in 1.4.0

- The original release notes recorded a review of the 19 indexed repositories and the Strix Halo fork’s upstream. Updated the descriptions of the installer’s upgrade and boot rebuild, the verifier’s runtime checks, the dashboard’s color rules, and the report builder’s optional input, JSON output, and log attachments.
- Documented the ISO kit’s pinned release and build host, the BIOS catalog’s coverage, the tuning brief’s risk order and performance ranking, and the KVM procedure’s order and containment.
- Identified the fork’s snapshot date and Ubuntu target, the router runbook’s 20 graded checks and four baseline items, and the Wi-Fi report’s 20 options.
- Clarified supported browsers, the udev rule and version requirement for installation, and the soundbar unit’s target address and timing with lingering enabled.
- Expanded the RetroArch and Vox Populi troubleshooting descriptions and the then-current Vox Populi DLC guidance. Identified the Chromebook’s ARM64 target and both supported Kenwood models.
- Split Platform guides into Civilization V on CachyOS and Other devices. Retained the `#platform-guides` fragment. Updated the introduction and navigation labels to match the catalog.
- Refined six task descriptions, specified post-reboot verification and the ISO build host, added soundbar, Chromebook, and head-unit tasks, and left-aligned the table columns.
- Changed “Project site” to “Website” and “Browse all repositories” to “All repositories.” Adjusted the Bash label and navigation separators.
- Scoped independent verification and privilege claims to the relevant tools. Documented release pins, report reproducibility, idempotent scripts, and the ISO kit’s force option.

The index, license, and changelog were committed on December 4, Pacific time. The Pages configuration followed on December 5, the recorded release date. [4e174c9](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e174c9ca89668611d432999cd3c9fef8ae5b860) · [841cf74](https://github.com/ryanmusante/ryanmusante.github.io/commit/841cf74aed8135782e0170311e83be4903f1ec7c)

## 1.3.0 - 2026-11-26

### <a id="changed-2"></a>Changed in 1.3.0

- Converted the section tables to lists, keeping the Start here table. Each project entry used the repository name, a task, and a short description. Descriptions regained project-specific details.
- Documented the shared installer and verifier version and the installer’s Ryzen AI Max hardware check.
- Reworded four Start here goals. The RetroArch route pointed to the setup guide first and the per-core configurations second.
- Restored the GPU alongside the CPU in the introduction and named keyboards and Bluetooth audio. Revised five of the six engineering conventions.

Source commit · [ed708df](https://github.com/ryanmusante/ryanmusante.github.io/commit/ed708df53fb4135a12ac51fe571b399ff08aee36)

## 1.2.0 - 2026-11-25

### <a id="added-2"></a>Added in 1.2.0

- Added the “Reproducible Linux workstation engineering” introduction, an All repositories link, a seven-section navigation line, and a ten-goal Start here table.
- Added six engineering conventions. Gave builds and reference guides their own section.

### <a id="changed-3"></a>Changed in 1.2.0

- Condensed the introduction around the CPU, the four host projects, and the rest of the collection. Moved Network ahead of Input and audio.
- Grouped the four host projects by task and documented that the installer and verifier release as a pair.
- Added task labels to the builds, network, and platform entries. Centralized repository links and shortened descriptions.
- Removed the worked CPU example and its deep links. The intermediate revision included Quick start, Field notes, Reference platform, and a Release index. A second revision withdrew those sections the same evening.

Source commits · [e6b2e53](https://github.com/ryanmusante/ryanmusante.github.io/commit/e6b2e530e29c26adf46f7475480260adfd01c24d) · [36f0343](https://github.com/ryanmusante/ryanmusante.github.io/commit/36f03439c47cee708fcb2d14cf0415fea74f4d6f)

## 1.1.0 - 2026-11-23

### <a id="added-3"></a>Added in 1.1.0

- Added profile and website links, section navigation, and footer links to all repositories and the index source.
- Added the Strix Halo fork, bringing the catalog to 19 projects. Added a worked example that used the verifier and dashboard to investigate a change in CPU behavior.

### <a id="changed-4"></a>Changed in 1.1.0

- Replaced the short-lived “Systems field notes” title with “Ryan Musante · Systems Engineering” and preserved the old fragment.
- Used descriptive link titles for 13 of the 19 projects in the final revision. Added details on Calamares, the v2.2 firmware, and the Kenwood DDX5707S and DDX57S.
- Made Builds and reference guides, RetroArch on Apple TV 4K, and Platform guides subsections.

Source commits · [294c224](https://github.com/ryanmusante/ryanmusante.github.io/commit/294c224cd27c1dbfe43459f77de856c14d552132) · [102e3f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/102e3f76408062c63c9db3abced0a35fdbdf3c80) (no file changes) · [d330550](https://github.com/ryanmusante/ryanmusante.github.io/commit/d3305500a64c44b505ec5079b8035a2197095bec)

## 1.0.0 - 2026-11-21

### <a id="added-4"></a>Added in 1.0.0

- Published the first portfolio index in place of the placeholder. Four tables covered 18 repositories across CachyOS on the GTR9 Pro, input and audio, networking, and games and other devices.

Source commit · [eaafc15](https://github.com/ryanmusante/ryanmusante.github.io/commit/eaafc15648d28b17f6988f30d0ccc3af12b8fcf4)

## Before 1.0.0

- **2026-11-03.** Reduced the placeholder README heading to a single `#`. [4c791f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/4c791f73e70732c0287e10903ef4af2d869015d5)
- **2026-10-08.** Removed TTB Label Verify, including `ttb_verify.py`, `index.html`, and `sample_labels/`. Replaced the README with a one-line placeholder. [86db75a](https://github.com/ryanmusante/ryanmusante.github.io/commit/86db75a12276c2f0c580b786a5cf6c53683bb55c) · [c386e1f](https://github.com/ryanmusante/ryanmusante.github.io/commit/c386e1fcab643760af30272a8a5b2d4aa5d58e37) · [5e2f59c](https://github.com/ryanmusante/ryanmusante.github.io/commit/5e2f59c8c1956252ccebaf76e72793e40928c8b6) · [41a515f](https://github.com/ryanmusante/ryanmusante.github.io/commit/41a515fac56e5d43e93cb94a4397f99b9495c3df)
- **2026-06-09.** Published TTB Label Verify 3.2.0, an offline command-line label checker with sample labels and a changelog in its README. The browser demo loaded Pyodide from jsDelivr. [485aa9b](https://github.com/ryanmusante/ryanmusante.github.io/commit/485aa9b0b4c80eb466170fee3add724b779156de)

[Back to top](#project-changelog) · [Return to the project index](README.md)
