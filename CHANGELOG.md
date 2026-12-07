# Changelog

## Illustrated field guide — 2026-12-06

The 18-page edition follows the 12-page Compact guide. The revision restores the historical navy-and-gold cover, the original hex artwork and the Poppins/Carlito typography. Earlier entries below describe their respective editions.

| Audit finding | Change in the illustrated guide | PDF pages |
|---|---|---:|
| The compact pages lost the original setup and loading diagrams. | Restored the folder tree and redraws of the install, selection, validation, solo/pack, rollback and crash routes. | 2, 5, 7–9, 12–13, 15 |
| An archived version plot mixed package observations with installation advice. | Reproduced four recorded version labels as ordered categories, accounted for both unnumbered rows, and dated the reference line. Current parser-fix guidance is separately sourced. | 6 |
| Free-address-space figures appeared in historical prose. | Graphed the community tester’s two measurements with a zero baseline, identified the save, platform and configuration, and linked the original report. | 10 |
| Readers needed space for lookup and note-taking. | Restored thirteen tables and a campaign sheet with eight writable rows. Each diagram has a caption, a bookmark and an accessible text equivalent. | 3–18 |
| Several archived PDFs shared edition names while differing at the byte level. | Compared revisions by PDF digest. The edition comparison records 36 public revisions and eight additional exports, with page references for the restored subjects. | Supporting files |

The GitHub package contains the illustrated PDF, README, changelog, MIT license and edition comparison at its root. The PDF includes all ten vector figures. The README gives its SHA-256, and the edition comparison includes the historical PDF inventory. [Edition comparison](EDITION-COMPARISON.md) · [PDF verification](README.md#verify-the-pdf)

## Compact edition — 2026-12-06

Based on the supplied revision 12.3.0. The revised guide has 12 pages. The 14-page reduction comes from replacing repeated workflow panels and historical lists with a single route, component checks and a symptom table. Main prose is 11 pt and table body text is 10.35 pt.

### Audit findings and fixes

| Finding in the supplied edition | Applied change | PDF pages |
|---|---|---:|
| The latest download, the beta channel and save compatibility were easy to conflate. | Made 5.4.8 stable the default for a first campaign. Added exact 5.4.8 and 5.5.0 asset hashes and the beta's new-campaign requirement. | 1–2 |
| Backup lists could omit modded campaigns and persistent mod state. | Back up the whole active profile, including ModdedSaves, Saves and ModUserData. Locate a known save in the backup and prove a reload on the matching setup. | 2, 5, 8 |
| A drive letter could pass the quick check even when the wrong Steam tree was selected. | Compare both full wizard destinations with Steam and the active profile. Added a real secondary-library example and labeled S:/Z: checks. | 3–5, 11 |
| Broad DLC advice and mismatched UI checks obscured why different setups succeeded. | Named all ten checked folders. Mapped CP, full VP, EUI, 43-civ variants, optional Squads and Maker to their components and file markers. | 3, 5 |
| A community-reported runtime/font recipe, third-party DLL workaround, legacy performance values and old add-on listings distracted from the first launch. | Replaced blanket prescriptions with a stock Proton baseline, supported packages, release-specific add-on checks and reversible experiments. Linked the actual scope of the November 2026 game hotfix. | 3, 6, 9 |
| Broad cleanup advice could remove ModUserData or mix old and new DLC assets. | Scoped cache handling, documented exact installer effects, and added pack staging, map backups, per-player checks and switch-back instructions. | 6–9 |
| Recovery and bug reporting were scattered. | Added symptom-first triage, scoped logging, distinct save paths, release-specific crash evidence and a printable campaign record. | 8–12 |
| The print source was missing and the attached ZIP contained macOS packaging metadata. | Included self-contained HTML/CSS and a deterministic PDF builder. Packaged six named files and preserved the original MIT license and historical entries below. | Package |

### Release checks

- Rendered all 12 US Letter pages in MuPDF and Poppler at 144 dpi. Checked typography, spacing, text bounds, searchable code, folios and printed destinations.
- Verified 15 bookmarks, 37 internal link annotations, 56 external link annotations and 26 distinct external URLs. PDF language is en-US. All fonts are embedded.
- Passed veraPDF 1.30.4's PDF/UA-1 profile with 106 passing rules and zero failing rules. Verified 67 unique table-header IDs and every data-cell reference. Assistive-technology testing remains open.
- Ran the PDF-extracted fish checks on nine fixture layouts, including a path with spaces, a custom prefix, redirected Documents, a missing DLC and a misleading Steam tree. The launcher was exercised through a stand-in. The game and installers were not run.
- Computed SHA-256 for both VP installers and both Linux launcher v1.1.0 assets. Each matched its published size and digest. The README records the measured values.
- Rebuilt from the supplied HTML and build script, verified the packaged PDF digest, and tested the ZIP from a clean extraction.

## 12.3.0 — 2026-12-06

### Changed

- Refined diagram caption separation, warning emphasis, long path example sizing and cover text measure; retained 26 pages, all 18 sections and nine vector diagrams.
- Made the actual S: and Z: mappings explicit in installation and troubleshooting, including optional read-only `readlink -e` checks. The wizard destination must match Steam’s actual game path, not merely begin with S: or Z:.
- Replaced overly definitive explanations of Protontricks detection failures, extraction errors, missing mods, UI problems, language issues, thread affinity, WoW64 and modpack mismatches with conditional diagnosis and reversible checks.
- Qualified historical package and save compatibility assumptions, cache handling and setup-dependent changes in the removal matrix.
- Rechecked Valve’s documented game-drive option and the reported Protontricks custom CachyOS detection issue (#454). Retained the previous edition’s three published installer digests without claiming a new binary verification.

### Verification

- Used the v12.2.0 ZIP as the authoritative baseline; its PDF matched the README checksum. The separately supplied v12.2.0 PDF differed in bytes and was not used as the baseline.
- Rendered all 26 pages in MuPDF at 200 dpi and Poppler at 96 dpi; inspected contact sheets. Verified all 18 numbered contents destinations, 50 bookmarks, 194 named internal links, 59 named destinations, 39 external annotations (25 unique URLs), page counters, embedded fonts, text bounds and absence of embedded raster images or Unicode replacement characters.
- Tagged PDF/UA-1 identification retained; formal conformance, screen-reader testing, exhaustive live URL checks, live installation and fish execution remain outstanding. Original build script remains unavailable; reconstructed HTML/CSS source retained outside the release.
- Preserved the original license byte-for-byte, refreshed the README checksum, and verified exactly four archive members and byte-for-byte agreement between the packaged PDF and its README digest.

## 12.2.0 — 2026-12-06

### Added

- Direct contents shortcuts for installer digest, wizard destinations, placement verification, troubleshooting and the printable compatibility worksheet.
- Ten-field compatibility worksheet with a release gate, local privacy guidance and a linked recovery route.
- Distinct published-digest labels and explicit PASS/CHECK messages in optional read-only fish checks; added Flathub package reference.

### Changed

- Corrected running headers to identify the first numbered section beginning on a page, or the carried section on continuation pages; added a contents-page locator to the footer.
- Refined diagram caption typography, table header semantics and pagination, preserving all 18 sections and nine vector diagrams.
- Qualified historical package versions, first-load duration, prefix architecture, stable-release classification and save compatibility. Clarified digest mismatch handling and placement stop conditions.
- Updated the source register to distinguish published-asset verification from hands-on testing; retained historical reports and provenance limitations.

### Verification

- Rechecked the upstream VP release listing, all three installer asset SHA-256 digests, Valve Proton documentation and Protontricks/Flathub permissions guidance. Did not download or execute installers.
- Rendered all 26 pages in MuPDF at 200 dpi and Poppler at 96 dpi; reviewed contact sheets, checked all 18 contents entries, 50 bookmarks, 197 named internal annotations, 59 destinations and 37 external annotations (24 unique URLs), page counters, fonts and text bounds. Zero embedded raster images or Unicode replacement characters detected.
- Tagged PDF/UA-1 identification retained; formal conformance, screen-reader, exhaustive link availability, live game and fish execution tests remain outstanding. Original build source remains unavailable; reconstructed HTML/CSS source is outside the release.
- Preserved the original license and exactly four archive members. README checksum refreshed to match the actual packaged PDF.

## 12.1.0 — 2026-12-06

### Added

- Running section-context headers, explicit back-to-contents labels and a standalone evidence/source register page.
- Custom Steam-library path example, custom prefix override caveat and upstream Flatpak permission guidance.
- Backup integrity and rollback checklist, least-disruptive recovery options, multiplayer archive-versus-installed-content distinction and minimal bug reproduction guidance.

### Changed

- Refined table padding, atomic short installation steps, table grouping, navigation spacing, callouts and diagram labels; retained all 18 numbered sections and nine vector diagrams.
- Split long fish path assignments into short copyable commands; distinguished terminal commands from Steam launch options.
- Clarified active-prefix removal versus permanent deletion, save compatibility, historical distro packages and community mod examples; removed unsupported popularity ranking and duplicate WoW64 warning.
- Qualified community DLL workaround and diagnostic causes; emphasized provenance, backup and reversible recovery. No new binary tested or endorsed.
- Clarified installer hash verification scope; preserved all three published version-specific digests from 12.0.0.

### Verification

- Rechecked selected Valve Proton and Protontricks documentation and Flathub guidance; remaining historical package and forum claims are not certified current.
- Rendered all 25 pages with MuPDF at 200 dpi and Poppler at 96 dpi. Reviewed contact sheets; verified 18 contents references, 50 bookmarks, 191 resolving internal annotations, 59 named destinations, 35 external annotations (23 unique URLs), page counters and text bounds. Zero embedded raster images or Unicode replacement characters detected.
- Retained tagged PDF/UA-1 identification; no formal veraPDF or assistive-technology test, live game/installer execution or exhaustive external-link availability test performed. Fish syntax reviewed but shell unavailable for execution.
- Preserved the original license; ZIP restricted to README.md, CHANGELOG.md, LICENSE and PDF. Original print build unavailable; revised reconstructed source kept outside release.

## 12.0.0 — 2026-12-06

### Added

- Standalone linked contents page; seven thematic parts; two new reference sections with optional fish-compatible read-only checks, glossary, recovery and source register.
- Nine vector workflow diagrams covering the installation sequence, directory architecture, compatibility, setup type, verification, crash diagnosis, multiplayer, update/recovery and troubleshooting.
- Preinstallation readiness, backup and restore checkpoints, multiplayer version record, test-save checks, privacy review and bug-report template.
- Stable/beta selection notes, evidence classifications, upstream asset links and the preferred Launcher v1.1.0 Linux archive SHA-256.
- Explicit decimal PDF page labels and per-section contents links.

### Changed

- Reconstructed the missing print pipeline as standalone HTML/CSS; retained navy/gold visual identity and used Noto Sans for headings because Poppins was unavailable in the rebuild environment.
- Increased body, code and table typography; converted Unicode box tables to semantic tables with repeated headers and corrected wrapped rows and path joins.
- Reorganized warnings, checkpoints and reference material; retained all sixteen original subject sections and substantive procedures, with targeted qualifications and safety edits.
- Qualified the historical Protontricks 1.12.0 minimum, version snapshot, untested package matrix, community crash workarounds and historical performance settings.
- Clarified reversible prefix recovery, backup before installation/removal, cache operations, and handling of configuration changes.
- Replaced the full-guide README with a concise repository overview, primary references and PDF verification instructions. Preserved the original license unchanged.

### Verification

- Matched the published SHA-256 values for both original installers and the additional compressed launcher asset against upstream GitHub release assets; did not execute or locally hash the binaries.
- Rendered all 24 pages at 200 dpi in MuPDF and 96 dpi in Poppler; reviewed page contact sheets, page counters, font embedding, text bounds and vector preservation.
- Verified 49 bookmarks, 18 contents page numbers, 173 internal named link annotations, 31 external annotations, explicit page labels and zero embedded raster images.
- Rebuilt with WeasyPrint 68.0, tagged PDF/UA-1 identification; full veraPDF validation, screen-reader testing, exhaustive external-link availability and live game/installer testing were not performed.
- ZIP limited to the four requested files; standalone build source is separate. No image downsampling or rasterization introduced.

## 11.11.0 — 2026-12-03

- Added across 11.0.0–11.11.0: tagged PDF, six figures, mods, VP 5.5.0 and memory tips.
- Fixed in 11.11.0: civ5vp-installer 1.1.0 digest; renamed Vox Populi Launcher.
- Documentation in 11.11.0: PDF/UA-1 rebuild with navy cover, contents page and part openers.

## 10.9.3 — 2026-10-03

- Added across 10.0.0–10.9.3: GUI-only procedure, English game language, configuration and mod sections.

## 9.0.6 — 2026-09-22

- Added across 9.0.0–9.0.6: other distributions, vcrun2008 and corefonts, and civ5vp-installer.

## 8.0.0 — 2026-09-12

- Added across 1.0.0–8.0.0: first guide (thread 702075), built from the Inno script.

Earlier revision ranges are retained as documented in the supplied changelog; individual historical entries were not available.
