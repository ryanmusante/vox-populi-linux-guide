# Changelog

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
