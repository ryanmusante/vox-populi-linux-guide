# Changelog

This changelog follows Keep a Changelog 1.1.0. Entries use the guide’s published edition names and revision numbers, newest first. Early entries summarize the ranges covered by the original notes. [Changelog format](https://keepachangelog.com/en/1.1.0/) · [Edition comparison](EDITION-COMPARISON.md)

## Illustrated Linux guide - 2026-12-12

### Added

- A new illustrated cover, six linked subject groups, sources beside the instructions and a full-page video settings reference.
- Current and prior download records for the two installation routes, with separate filenames, sizes and digests.
- Page 2 lists the five files in the guide archive. Page 15 points to the [component rules](README.md#component-rules) in the README. The read-only fish diagnostic is on page 24.
- [Edition comparison](EDITION-COMPARISON.md) includes the page maps for the 26-page and 18-page editions. The README includes the typeface notices.

### Changed

- Use [vox-populi-linux.pdf](vox-populi-linux.pdf) for the 25-page guide. The archive also contains [README.md](README.md), [EDITION-COMPARISON.md](EDITION-COMPARISON.md), [LICENSE](LICENSE) and this changelog.
- The [verification command](README.md#verify-the-package) checks the four other files directly from the README.
- Use VP 5.5.1 for a new campaign. Explain save compatibility separately for 5.4.x and 5.5.0.
- Move backup guidance before the first change. Update game-folder discovery for the 5.5.1 installer.
- Separate configuration, add-ons, pack building, rollback, removal, crash triage and reporting.
- Restore the purpose of each INI file, eight historical add-on examples, map placement, per-player autosave advice and a limited manual removal fallback.

### Fixed

- Reinstall the matching release before restoring local edits. Protect saved modpacks and distinguish companion-mod options from direct XML edits.
- Verify directory and file types for UI and wizard audio markers. Report a missing MODS path. Check profile tips separately.
- Distinguish prebuilt and generated packs. Check both custom and default profile paths. Treat the Linux launcher as a separate installation method.
- Restore distribution setup, optional Winetricks steps, all 23 block entries, eight add-on histories, crash workarounds and a complete video settings reference. Remove the blank worksheet.
- Give all data cells both row and column header references. Add bookmarks for every numbered figure.
- Replace the old navigation and counts. Entries below this one describe the packages released on their own dates.


## Illustrated field guide - 2026-12-06

The illustrated field guide expands the 12-page Compact edition to 18 pages.

### Added

- Two graphs pair historical data with its source and limits. Page 6 reproduces the four version labels from revision 11.11.0 and explains the two distribution rows without a version. Page 10 plots two free-address-space readings for one turn-282 save from a zero baseline.
- An edition comparison maps reader tasks to their earlier pages and identifies 36 public PDF revisions and eight additional archived exports by checksum. [Edition comparison](EDITION-COMPARISON.md)

### Changed

- Restored the navy-and-gold cover, hex artwork, Poppins headings and Carlito body text.
- Redrew the install sequence, folder tree, placement checks, component choices and save/reload test on pages 2, 5 and 7–9. Pages 12–13 and 15 show the multiplayer route, rollback and crash diagnosis.
- Restored thirteen tables, including the DLC requirements, component choices, recovery operations and the eight-row campaign worksheet. The PDF embeds all ten vector figures and their fonts.
- The five files in the 6 December archive were `vox-populi-cachyos.pdf`, `README.md`, `CHANGELOG.md`, `LICENSE`, and `EDITION-COMPARISON.md`.

### Removed

- Trimmed the initial illustrated ZIP by removing standalone HTML, build and artwork files, font files, the checksum manifest and the separate inventory CSV. The inventory is now in the edition comparison.

### Fixed

- Documented the Modpack Maker’s replacement of its previous output (page 12) and the files that can remain after uninstalling from a custom profile (pages 7 and 13).
- Moved the Ready-screen path check ahead of the post-install diagram on page 7 and identified the Deluxe scenario in the DLC table on page 4.
- Corrected the read-only fish diagnostic to find descriptor files in linked mod folders and ignore directories whose names end in `.modinfo` (page 17).
- Added the launch route to the printable campaign record (page 18) and included credits and license notices for all embedded typefaces in the README.
- Restored the archived Essential 13.0.0 entry and identified its relationship to the Compact edition.
- Dated the historical Protontricks reference line and distinguished its original meaning from later Steam database fixes (page 6).
- Updated the README and changelog to name all five packaged files. The README includes the upstream download checksums and a command that verifies the packaged PDF. [PDF verification](README.md#verify-the-package)

<details>
<summary>Release verification</summary>

- Rendered all 18 pages with Poppler and MuPDF. Verified the destinations of the 16 contents entries and all 30 bookmarks, including one for each figure.
- Checked figure alternative text, table-header associations and embedded fonts. The PDF passed veraPDF 1.30.4’s automated PDF/UA-1 checks.
- Matched the printed fish snippets to the guide source and exercised the read-only diagnostic on 15 simulated Steam layouts, including linked mod folders and missing descriptors. Live installation, gameplay, multiplayer and screen-reader testing remain unverified.
- Checked the ZIP after extraction. The five names in the README and this entry match the archive root. The packaged PDF matches the SHA-256 in the README.
- Checked the 44 historical inventory rows against the archived record. All 83 distinct external links in the PDF and rendered Markdown resolved on the review date.

</details>

## Compact edition - 2026-12-06

Based on the supplied revision 12.3.0. The revised guide has 12 pages. The 14-page reduction comes from replacing repeated workflow panels and historical lists with a single route, component checks and a symptom table. Main prose is 11 pt and table body text is 10.35 pt.

### Added

- Listed all ten required DLC folders and mapped Community Patch, full VP, EUI, the 43-civ variant, optional Squads and Modpack Maker to their component and file checks (pages 3 and 5).
- Added checks for each installer destination, including a secondary Steam library and the S: and Z: drive mappings (pages 3–5 and 11).
- Added symptom-based troubleshooting, logging instructions, save paths, release-specific crash evidence and a printable campaign record (pages 8–12).
- Included self-contained HTML/CSS and a deterministic PDF builder. The Compact ZIP contained six files and preserved the original MIT license and earlier changelog entries.

### Changed

- Used stable 5.4.8 for a new campaign. Listed the 5.4.8 and 5.5.0 installer hashes and the beta’s fresh-campaign requirement (pages 1–2).
- Recommended stock Proton, supported packages and reversible, release-specific tests. Explained the scope of the November 2026 game hotfix (pages 3, 6 and 9).

### Removed

- Removed macOS packaging metadata. Replaced the old runtime/font recipe, third-party DLL workaround, historical performance values and add-on listings with the baseline checks above.

### Fixed

- Expanded the backup to the whole active profile, including ModdedSaves, Saves and ModUserData. Added checks to locate a known save in the backup and reload it with its original setup (pages 2, 5 and 8).
- Clarified the installer’s actual cleanup, limited cache handling and documented pack staging, map backups, per-player checks and the switch back to solo play (pages 6–9).

<details>
<summary>Release verification</summary>

- Rendered all 12 US Letter pages in MuPDF and Poppler at 144 dpi. Checked typography, spacing, text bounds, searchable code, folios and printed destinations.
- Verified 15 bookmarks, 37 internal link annotations, 56 external link annotations and 26 distinct external URLs. PDF language is en-US. All fonts are embedded.
- Passed veraPDF 1.30.4's PDF/UA-1 profile with 106 passing rules and zero failing rules. Verified 67 unique table-header IDs and every data-cell reference. Assistive-technology testing remains open.
- Ran the PDF-extracted fish checks on nine fixture layouts, including a path with spaces, a custom prefix, redirected Documents, a missing DLC and a misleading Steam tree. The launcher was exercised through a stand-in. The game and installers were not run.
- Computed SHA-256 for both VP installers and both Linux launcher v1.1.0 assets. Each matched its published size and digest. The README records the measured values.
- Rebuilt from the supplied HTML and build script, verified the packaged PDF digest, and tested the ZIP from a clean extraction.

</details>

## 13.0.0 (Essential edition) - 2026-12-06

Essential and Compact were separate condensations of the 26-page 12.3.0 guide. The illustrated guide builds on Compact.

### Changed

- Condensed the guide to five pages. Kept the eight-step installation, the published 5.5.0 installer digest, the two wizard destinations, component checks, first launch, backup and recovery, mod compatibility, multiplayer requirements and troubleshooting.
- Rebuilt the five-page layout with linked navigation, bookmarks, readable tables and copyable fish commands. The archive contained four files.

### Removed

- Removed the standalone cover and contents pages, workflow diagrams, distribution tables, glossary, worksheets, extensive tuning tables, experimental DLL workarounds and the version-specific mod catalog.

<details>
<summary>Release verification</summary>

- Rendered the five pages in MuPDF and Poppler. Checked text bounds, replacement characters and internal destinations. The PDF was tagged. Formal accessibility validation was outstanding.
- Updated the README and PDF checksum and verified the four-file ZIP. The edition preserved the earlier changelog and original license. The release notes record no new installation test or upstream validation.

</details>

## 12.3.0 - 2026-12-06

### Changed

- Refined diagram caption separation, warning emphasis, long path example sizing and cover text measure; retained 26 pages, all 18 sections and nine vector diagrams.
- Qualified historical package and save compatibility assumptions, cache handling and setup-dependent changes in the removal matrix.
- Rechecked Valve’s documented game-drive option and the reported Protontricks custom CachyOS detection issue (#454). Retained the previous edition’s three published installer digests without claiming a new binary verification.

### Fixed

- Made the actual S: and Z: mappings explicit in installation and troubleshooting, including optional read-only `readlink -e` checks. The wizard destination must match Steam’s actual game path, not merely begin with S: or Z:.
- Replaced overly definitive explanations of Protontricks detection failures, extraction errors, missing mods, UI problems, language issues, thread affinity, WoW64 and modpack mismatches with conditional diagnosis and reversible checks.

<details>
<summary>Release verification</summary>

- Used the v12.2.0 ZIP as the authoritative baseline; its PDF matched the README checksum. The separately supplied v12.2.0 PDF differed in bytes and was not used as the baseline.
- Rendered all 26 pages in MuPDF at 200 dpi and Poppler at 96 dpi; inspected contact sheets. Verified all 18 numbered contents destinations, 50 bookmarks, 194 named internal links, 59 named destinations, 39 external annotations (25 unique URLs), page counters, embedded fonts, text bounds and absence of embedded raster images or Unicode replacement characters.
- Tagged PDF/UA-1 identification retained; formal conformance, screen-reader testing, exhaustive live URL checks, live installation and fish execution remain outstanding. Original build script remains unavailable; reconstructed HTML/CSS source retained outside the release.
- Preserved the original license byte-for-byte, refreshed the README checksum, and verified exactly four archive members and byte-for-byte agreement between the packaged PDF and its README digest.

</details>

## 12.2.0 - 2026-12-06

### Added

- Direct contents shortcuts for installer digest, wizard destinations, placement verification, troubleshooting and the printable compatibility worksheet.
- Ten-field compatibility worksheet with a release gate, local privacy guidance and a linked recovery route.
- Distinct published-digest labels and explicit PASS/CHECK messages in optional read-only fish checks; added Flathub package reference.

### Changed

- Refined diagram caption typography, table header semantics and pagination, preserving all 18 sections and nine vector diagrams.
- Qualified historical package versions, first-load duration, prefix architecture, stable-release classification and save compatibility. Clarified digest mismatch handling and placement stop conditions.
- Updated the source register to distinguish published-asset verification from hands-on testing; retained historical reports and provenance limitations.

### Fixed

- Corrected running headers to identify the first numbered section beginning on a page, or the carried section on continuation pages; added a contents-page locator to the footer.

<details>
<summary>Release verification</summary>

- Rechecked the upstream VP release listing, all three installer asset SHA-256 digests, Valve Proton documentation and Protontricks/Flathub permissions guidance. Did not download or execute installers.
- Rendered all 26 pages in MuPDF at 200 dpi and Poppler at 96 dpi; reviewed contact sheets, checked all 18 contents entries, 50 bookmarks, 197 named internal annotations, 59 destinations and 37 external annotations (24 unique URLs), page counters, fonts and text bounds. Zero embedded raster images or Unicode replacement characters detected.
- Tagged PDF/UA-1 identification retained; formal conformance, screen-reader, exhaustive link availability, live game and fish execution tests remain outstanding. Original build source remains unavailable; reconstructed HTML/CSS source is outside the release.
- Preserved the original license and exactly four archive members. README checksum refreshed to match the actual packaged PDF.

</details>

## 12.1.0 - 2026-12-06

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

<details>
<summary>Release verification</summary>

- Rechecked selected Valve Proton and Protontricks documentation and Flathub guidance; remaining historical package and forum claims are not certified current.
- Rendered all 25 pages with MuPDF at 200 dpi and Poppler at 96 dpi. Reviewed contact sheets; verified 18 contents references, 50 bookmarks, 191 resolving internal annotations, 59 named destinations, 35 external annotations (23 unique URLs), page counters and text bounds. Zero embedded raster images or Unicode replacement characters detected.
- Retained tagged PDF/UA-1 identification; no formal veraPDF or assistive-technology test, live game/installer execution or exhaustive external-link availability test performed. Fish syntax reviewed but shell unavailable for execution.
- Preserved the original license; ZIP restricted to README.md, CHANGELOG.md, LICENSE and PDF. Original print build unavailable; revised reconstructed source kept outside release.

</details>

## 12.0.0 - 2026-12-06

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

<details>
<summary>Release verification</summary>

- Matched the published SHA-256 values for both original installers and the additional compressed launcher asset against upstream GitHub release assets; did not execute or locally hash the binaries.
- Rendered all 24 pages at 200 dpi in MuPDF and 96 dpi in Poppler; reviewed page contact sheets, page counters, font embedding, text bounds and vector preservation.
- Verified 49 bookmarks, 18 contents page numbers, 173 internal named link annotations, 31 external annotations, explicit page labels and zero embedded raster images.
- Rebuilt with WeasyPrint 68.0, tagged PDF/UA-1 identification; full veraPDF validation, screen-reader testing, exhaustive external-link availability and live game/installer testing were not performed.
- ZIP limited to the four requested files; standalone build source is separate. No image downsampling or rasterization introduced.

</details>

## 11.11.0 - 2026-12-03

### Added

- Across 11.0.0–11.11.0, introduced PDF tagging, six figures, mod guidance, VP 5.5.0 coverage and memory tips.

### Changed

- Rebuilt the PDF for PDF/UA-1 with a navy cover, a contents page and part openers. Updated the Vox Populi Launcher name.

### Fixed

- Corrected the SHA-256 digest for civ5vp-installer 1.1.0.

## 10.9.3 - 2026-10-03

### Added

- Across 10.0.0–10.9.3, added a GUI-only installation procedure, the English-language game setup, and sections on configuration and mods.

## 9.0.6 - 2026-09-22

### Added

- Across 9.0.0–9.0.6, added coverage of other Linux distributions, vcrun2008, corefonts and civ5vp-installer.

## 8.0.0 - 2026-09-12

### Added

- Across 1.0.0–8.0.0, published the first installation guide using the Inno Setup script and the procedure in [CivFanatics thread 702075](https://forums.civfanatics.com/threads/vox-populi-5-1-4-on-linux-cachyos-using-steam-proton.702075/).
