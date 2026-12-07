# Changes for ryanmusante.github.io

[Return to the project index](README.md)

Releases use MAJOR.MINOR.PATCH and appear newest first. The 1.4.0 changelog assigned versions 1.0.0 through 1.3.0 retrospectively. Those entries use the committer’s local dates. Commit links identify the historical revisions.

## 1.6.0 - 2026-12-06

### Changed in 1.6.0

- The project index and changelog now open with a dark background, light text, and blue links on screen. Table rows, borders, and inline code use the same palette. Print uses a light background.

## 1.5.2 - 2026-12-06

### Fixed in 1.5.2

- Documented the workstation verifier’s silent probe, the settings it covers, and how to read its result. Clarified that the ISO installer downloads packages for the target.
- Distinguished the soundbar’s Bluetooth connection from its A2DP output and identified the PipeWire check for audio readiness.
- Distinguished the 1440p Steam Link stream from the Apple TV’s 4K HDMI output.
- Removed the screen-width limit for landscape and wide paper. Tightened heading spacing in print and kept the index footer with the preceding content.
- Attributed the retrospective release numbering to its original changelog entry. This avoids confusion between the commit’s Pacific and UTC dates.

## 1.5.1 - 2026-12-06

### Fixed in 1.5.1

- Kept the permalink label out of the accessible name of each section heading. Changelog category links now name their release and keep the same destination when a newer release is added. Earlier bookmarks remain available.
- Kept project entries and table rows together across printed page breaks and kept headings with the following text. Removed the screen margins from print so the page setup controls the printable width.
- Linked the workstation setup task directly to the installer requirements. Clarified the public repository count and the date of the source snapshot held by the Strix Halo fork.

## 1.5.0 - 2026-12-06

### <a id="added"></a>Added in 1.5.0

- Added four projects to the index and its task table. Mechanical Keyboards & Accessories covers buying and Mecha 65 ownership. PC-to-TV Game Streaming covers Steam Link at 1440p. Zero Hour Reforged covers a native CachyOS build. Reading & Collecting covers horror and Roman comics.
- Added a Reading and collecting section and dedicated subsections for Steam Link and Zero Hour Reforged.

### <a id="changed"></a>Changed in 1.5.0

- Reconciled the catalog with the public GitHub account. It lists 23 projects, including one fork. The account lists 24 public repositories including this index.
- Revised the task table to distinguish streaming from local emulation, firmware lookup from installation, and live monitoring from post-boot analysis.
- Updated the home page and changelog descriptions for GitHub Pages. A shared layout keeps the Primer stylesheet, supplies a main-content landmark, and gives section headings keyboard-accessible permalinks. Underlined text links are identifiable within paragraphs and tables.
- Organized the release history by change type and linked the historical commits. Added a return link to the project index.

### <a id="fixed"></a>Fixed in 1.5.0

- Replaced three redirected repository names with their current names throughout the index. The BIOS reference is `gtr9-pro-bios-reference`, the Wi-Fi report is `rt-be92u-wifi-expansion-report`, and the Vox Populi guide is `vox-populi-linux-guide`.
- Distinguished the shared RetroArch v5.8 configuration from the setup guide’s documentation edition and the per-core package revision. Identified the 14 configuration files as seven override and core-option pairs.
- Corrected the Vox Populi entry to describe the illustrated PDF, edition comparison, required DLC folders, and alternate Steam instructions.
- Specified the post-boot report’s JSONL inputs and the scope of its attachment option. Clarified log output, release pins, and document verification in the engineering conventions.
- The changelog renders with one main heading and retains its own browser title. Preserved the historical `#systems-field-notes` and `#platform-guides` destinations.

## 1.4.0 - 2026-12-05

### <a id="added-1"></a>Added in 1.4.0

- Added the MIT license and this changelog. At the time, 13 of the 18 other original repositories carried the same license.
- Added a version line and changelog link below the README title, and identified the index license in the footer.
- Added GitHub Pages settings for the home-page heading, the “Project index” title tagline, descriptions for both pages, punctuation handling, and removal of the theme footer.

### <a id="changed-1"></a>Changed in 1.4.0

- Rechecked the 19 indexed repositories and the Strix Halo fork’s upstream. Expanded the installer’s upgrade, run order, and boot rebuild details, the verifier’s runtime checks, the dashboard’s color rules, and the report builder’s optional input, JSON output, and attachment option.
- Documented the ISO kit’s pinned release and build host, the BIOS catalog’s coverage, the tuning brief’s risk order and performance ranking, and the KVM procedure’s order and containment.
- Identified the fork’s snapshot date and Ubuntu target, the router runbook’s 20 graded checks and four baseline items, and the Wi-Fi report’s 20 options.
- Clarified supported browsers, the udev rule and version requirement for installation, and the soundbar unit’s target address and timing with lingering enabled.
- Expanded the RetroArch and Vox Populi troubleshooting descriptions and the then-current Vox Populi DLC guidance. Identified the Chromebook’s ARM64 target and both supported Kenwood models.
- Split Platform guides into Civilization V on CachyOS and Other devices. Retained the `#platform-guides` fragment. Updated the introduction and navigation labels to match the catalog.
- Refined six task descriptions, specified post-reboot verification and the ISO build host, added soundbar, Chromebook, and head-unit tasks, and left-aligned the table columns.
- Changed “Project site” to “Website” and “Browse all repositories” to “All repositories.” Adjusted the Bash label and navigation separators.
- Scoped independent verification and privilege claims to the relevant tools. Documented release pins, report reproducibility, idempotent scripts, and the ISO kit’s force option.

Source commits · [4e174c9](https://github.com/ryanmusante/ryanmusante.github.io/commit/4e174c9ca89668611d432999cd3c9fef8ae5b860) · [841cf74](https://github.com/ryanmusante/ryanmusante.github.io/commit/841cf74aed8135782e0170311e83be4903f1ec7c)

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
- Introduced the deployment, verification, observation, and diagnosis sequence and the installer pair’s shared version.
- Added task labels to the builds, network, and platform entries. Centralized repository links and shortened descriptions.
- Removed the worked CPU example and its deep links. The intermediate revision included Quick start, Field notes, Reference platform, and a Release index. A second revision withdrew those sections the same evening.

Source commits · [e6b2e53](https://github.com/ryanmusante/ryanmusante.github.io/commit/e6b2e530e29c26adf46f7475480260adfd01c24d) · [36f0343](https://github.com/ryanmusante/ryanmusante.github.io/commit/36f03439c47cee708fcb2d14cf0415fea74f4d6f)

## 1.1.0 - 2026-11-23

### <a id="added-3"></a>Added in 1.1.0

- Added profile and website links, section navigation, and footer links to all repositories and the index source.
- Added the Strix Halo fork, bringing the catalog to 19 projects. Added a worked example that used the verifier and dashboard to investigate a change in CPU behavior.

### <a id="changed-4"></a>Changed in 1.1.0

- Replaced the short-lived “Systems field notes” title with “Ryan Musante · Systems Engineering” and preserved the old fragment.
- Changed 13 repository link labels to descriptive titles. Added details on Calamares, the v2.2 firmware, and the Kenwood DDX5707S and DDX57S.
- Made Builds and reference guides, RetroArch on Apple TV 4K, and Platform guides subsections.

Source commits · [294c224](https://github.com/ryanmusante/ryanmusante.github.io/commit/294c224cd27c1dbfe43459f77de856c14d552132) · [102e3f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/102e3f76408062c63c9db3abced0a35fdbdf3c80) (no file changes) · [d330550](https://github.com/ryanmusante/ryanmusante.github.io/commit/d3305500a64c44b505ec5079b8035a2197095bec)

## 1.0.0 - 2026-11-21

### <a id="added-4"></a>Added in 1.0.0

- Published the first portfolio index in place of the placeholder. Four tables covered 18 repositories across CachyOS on the GTR9 Pro, input and audio, networking, and games and other devices.

Source commit · [eaafc15](https://github.com/ryanmusante/ryanmusante.github.io/commit/eaafc15648d28b17f6988f30d0ccc3af12b8fcf4)

## Before 1.0.0

- **2026-11-03.** Reduced the placeholder README heading to a single `#`. [4c791f7](https://github.com/ryanmusante/ryanmusante.github.io/commit/4c791f73e70732c0287e10903ef4af2d869015d5)
- **2026-10-08.** Removed TTB Label Verify, including `ttb_verify.py`, `index.html`, and `sample_labels/`. Replaced the README with a one-line placeholder. [86db75a](https://github.com/ryanmusante/ryanmusante.github.io/commit/86db75a12276c2f0c580b786a5cf6c53683bb55c) · [c386e1f](https://github.com/ryanmusante/ryanmusante.github.io/commit/c386e1fcab643760af30272a8a5b2d4aa5d58e37) · [5e2f59c](https://github.com/ryanmusante/ryanmusante.github.io/commit/5e2f59c8c1956252ccebaf76e72793e40928c8b6) · [41a515f](https://github.com/ryanmusante/ryanmusante.github.io/commit/41a515fac56e5d43e93cb94a4397f99b9495c3df)
- **2026-06-09.** Published TTB Label Verify 3.2.0, an offline label pre-check with a browser front end, sample labels, and a README that included its changelog. [485aa9b](https://github.com/ryanmusante/ryanmusante.github.io/commit/485aa9b0b4c80eb466170fee3add724b779156de)
