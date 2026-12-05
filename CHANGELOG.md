Changes for ryanmusante.github.io
=================================

Newest first. Versioning is MAJOR.MINOR.PATCH. Versions 1.0.0 to 1.3.0
were assigned on 2026-12-05 from the git history; each of those entries
names its commits. Dates are the committer's local dates.

1.4.0 - 2026-12-05
------------------

  - license: add LICENSE, the MIT License text that 13 of the 18 other
    original repositories carry
  - changelog: add this file
  - config: add `_config.yml` for the Pages site: one H1 on the index
    instead of two, the tagline Project index in the page title in place
    of Ryan, descriptions for both pages, punctuation shown as typed, and
    no theme footer
  - readme: a version line and changelog link under the title; the
    footer states the license
  - index: claims re-checked on 2026-12-05 against the 19 indexed
    repositories and the fork's upstream, and corrected
  - index: ry-install's system upgrade, run order and boot rebuild,
    ry-verify's live checks, ry-dashboard's colors; the report builder's
    optional input, `--json` and `--no-attach`
  - index: the ISO kit's pin, build host and lead phrase, the BIOS
    catalog's scope, the tuning brief's order and ranking, the KVM
    procedure's order, containment and lead phrase
  - index: the fork's snapshot date and Ubuntu target; the router
    runbook's twenty checks and four baseline items; the Wi-Fi report's
    twenty options
  - index: the udev rule's scope, browsers and udev floor for
    `--install`; the soundbar unit's address, timing and lingering
    caveat
  - index: the RetroArch and Vox Populi guides list troubleshooting; Vox
    Populi needs every expansion and DLC; ry-crostini is ARM64 only; the
    Kenwood guide names the DDX5707S and DDX57S
  - index: Platform guides splits into Civilization V on CachyOS and
    Other devices; an anchor keeps the old `#platform-guides` fragment
    working
  - readme: the tagline no longer calls the other repositories
    references, and the intro says what they cover
  - start: six goals name the hardware, firmware or Proton they apply
    to; the profile row adds after a reboot, the ISO row its build host;
    new rows for the soundbar, the Chromebook and the head unit; both
    columns left-aligned
  - nav: labels match the section headings
  - readme: Project site becomes Website, Browse all repositories
    becomes All repositories, and Bash becomes bash; non-breaking spaces
    keep the middle-dot separators from starting a line
  - conventions: Independent verification is scoped to the workstation
    profile; Least privilege names the four tools that never need sudo
  - conventions: derived kits and briefs pin a release that can trail
    the pair; the post-boot report's reproducibility conditions are
    complete
  - conventions: Safe to re-run becomes Safe re-runs, names the three
    idempotent tools and says what the ISO kit's `setup.fish` does


1.3.0 - 2026-11-26
------------------

  - index: the section tables, all but Start here, become lists; each
    entry is the repository link, a bold lead phrase and one line of
    description, and link texts are repository names throughout
  - index: descriptions regain specifics, mostly without counts
  - index: the CachyOS section adds that the installer pair shares one
    version number, and that ry-install exits on any CPU other than a
    Ryzen AI Max unless overridden
  - start: four goals reworded; the RetroArch goal names
    retroarch-appletv4k, then retroarch-configs
  - readme: the intro names the GPU again beside the CPU, drops its
    sentence on what the four host repositories do, and names keyboards
    and Bluetooth audio instead of input devices
  - conventions: five of the six principles reworded
  - commits: ed708df


1.2.0 - 2026-11-25
------------------

  - readme: tagline "Reproducible Linux workstation engineering", with
    the `systems-field-notes` anchor at its start; an All repositories
    link
  - readme: the intro becomes one paragraph that names the CPU but not
    the GPU, sums up the four host repositories and lists the others
  - nav: an "On this page" line with seven entries; Network moves ahead
    of Input and audio
  - start: new Start here table of ten goals, each naming the repository
    to open first
  - index: the CachyOS section opens with the closed loop of four
    repositories and says the installer and the verifier release as a
    pair
  - index: Builds and reference guides becomes a section of its own;
    the Builds, Network and Platform guides entries open with bold lead
    phrases, as the CachyOS ones already did; repository links become
    reference-style links, defined once at the end of the file
  - index: descriptions become general and drop most of the specifics
    1.1.0 added
  - conventions: new Engineering conventions section of six principles
  - index: the worked example and its deep links into other READMEs go;
    Quick start, Field notes, Reference platform and a Release index were
    published in e6b2e53 and withdrawn in 36f0343 the same evening
  - commits: e6b2e53, 36f0343


1.1.0 - 2026-11-23
------------------

  - readme: the H1 names Ryan Musante and Systems Engineering, after 15
    minutes as Systems field notes; an anchor keeps the old
    `#systems-field-notes` fragment working
  - readme: links to the GitHub profile and the Pages site; a footer
    with Browse all repositories and Source for this index
  - nav: a jump line to the sections
  - index: add strix-halo-guide, a fork of
    hogeheer499-commits/strix-halo-guide; 19 repositories
  - index: 13 of the 19 link texts become descriptive titles, and
    descriptions gain specifics such as Calamares, the v2.2 board
    firmware and the DDX5707S and DDX57S
  - index: Builds and reference guides, RetroArch on Apple TV 4K and
    Platform guides become subsections
  - index: a worked example, Tracing a change in CPU behavior, links
    into the ry-verify and ry-dashboard READMEs
  - commits: 294c224, 102e3f7 (no file changed), d330550


1.0.0 - 2026-11-21
------------------

  - index: first portfolio index, replacing the placeholder: 18
    repositories in four sections (CachyOS on the GTR9 Pro, Input and
    audio, Network, Games and other devices), one table each
  - commits: eaafc15


Before 1.0.0
------------

  - readme: 2026-11-03 the placeholder heading is cut to a bare `#`
    (4c791f7)
  - site: 2026-10-08 TTB Label Verify is removed (`ttb_verify.py`,
    `index.html`, `sample_labels/`) and the README becomes a one-line
    placeholder (86db75a, c386e1f, 5e2f59c, 41a515f)
  - site: 2026-06-09 first upload, TTB Label Verify 3.2.0, an offline
    label pre-check with a browser front end, sample labels, and a
    README that carries its changelog (485aa9b)
