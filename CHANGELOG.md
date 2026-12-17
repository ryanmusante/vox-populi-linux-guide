# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The Vox Populi Linux guide uses dated editions and numbered revisions.

## Illustrated Linux guide - 2026-12-16

### Technical review

- Replaced the campaign prompts with a [reference table](README.md#campaign-record) that relates each file or setting to a recovery or troubleshooting task.
- Checked the Windows installer and Linux launcher against their GitHub release records. Matched all 41 dependency, conflict and reference entries to the six tagged component descriptors.
- Clarified the Ubuntu package choices on page 4 and the two V42 fixes on page 7. The native launch command bypasses fish aliases.
- Documented the two audio variants and the location of a redirected Proton log. Added a directory check for the custom prefix.
- Updated the [page 24 diagnostic](README.md#inspect-a-regular-installation) to test readability, report absent UI folders and distinguish a failed directory scan from an empty list.

### Added

- Added [Steam and Protontricks checks](README.md#before-running-the-windows-wizard) for App ID 8930, the `pfx` directory and its adjacent `pfx.lock` file.
- Added an APT check for matching Steam installer and library versions.
- Separated [launcher, VP and LuaJIT versions](README.md#download-records) for returning players and multiplayer groups.

### Changed

- Moved the [campaign backup](vox-populi-linux.pdf#page=5) ahead of Proton changes. Explained which default profile files the wizard clears even with a custom destination.
- Identified the expansion package and audio XML to preserve before running the wizard.
- Updated [page 7](vox-populi-linux.pdf#page=7) to check the native Protontricks version and search for Civilization V. Identified the Steam V42 fixes in 1.15.1 and 1.15.2.
- Checked seven download records and 41 [component rules](README.md#component-rules) against the release assets and six descriptors.
- Confirmed page counts and digests for [40 historical PDFs](EDITION-COMPARISON.md#public-pdf-history). Preserved the [25-page guide’s](vox-populi-linux.pdf) numbering.

### Fixed

- Replaced the [Ubuntu links on page 4](vox-populi-linux.pdf#page=4) with Launchpad records for Steam and Protontricks.

## Illustrated Linux guide - 2026-12-15

### Added

- Restored a copyable [campaign record](README.md#campaign-record) and recovery steps for incomplete modpacks.

### Changed

- Updated pages 21 and 23 to [launcher v2.1.7](https://github.com/Alpakinator/civ5vp-installer/releases/tag/v2.1.7) for Debian 13 startup compatibility. Retained the v2.1.3 digest for older downloads.
- Distinguished launcher recipes from prebuilt packs and Modpack Maker. Required matching pack codes and LuaJIT builds for shared recipes.
- Set the PDF to open with bookmarks. The edited file is unsigned. Content Credentials apply only to the [12 December original](https://github.com/ryanmusante/vox-populi-linux-guide/blob/476533c68d3aae6b5a90faf573415fb0f2b22b6c/vox-populi-linux.pdf).
- Distinguished public revisions from archived exports in the [edition comparison](EDITION-COMPARISON.md).

### Fixed

- Required Steam to close before copying a working profile.
- Corrected the page 24 diagnostic to reject empty executables, settings, descriptors, XML and core DLLs. Preserved valid links and checked the DLL for both civilization limits.
- Aligned the five-file inventory with the [verification command](README.md#verify-the-guide-files), which checks the four files beside the README.

## Illustrated Linux guide - 2026-12-12

### Added

- Added an illustrated cover, six linked subject groups, figure bookmarks and a full page of video settings.
- Added download sizes and digests for both installation routes, a read-only fish diagnostic and page maps for the 26- and 18-page guides.
- Restored optional Winetricks steps, all 23 conflict entries, eight historical add-on examples and crash workarounds.

### Changed

- Recommended VP 5.5.1 for new games. Distinguished 5.5.0 saves from 5.4.x campaigns that need their original setup.
- Separated the Windows wizard and Linux launcher procedures. Updated folder discovery, INI settings, map placement, autosaves and manual removal.
- Renamed the 25-page guide to `vox-populi-linux.pdf`. Included font notices in the [README](README.md) and retained the [MIT license](LICENSE).

### Removed

- Removed the blank worksheet.

### Fixed

- Protected saved modpacks during recovery. Required reinstalling the matching release before restoring local edits.
- Distinguished missing MODS folders, UI directories, profile tips and wizard audio files.
- Associated table cells with both row and column headers.

## Illustrated field guide - 2026-12-06

### Added

- Plotted the historical Protontricks versions from 11.11.0 and two memory readings from one turn-282 save. Identified the missing distribution values and limits of the comparison.
- Mapped reader tasks to earlier pages and indexed 36 public PDFs and eight archived exports by checksum.

### Changed

- Expanded Compact from 12 to 18 pages. Restored the illustrated cover, ten vector figures, thirteen tables and a campaign worksheet with the launch route.
- Added font credits and download checksums to the five-file package containing `vox-populi-cachyos.pdf`.

### Removed

- Removed separate build, HTML, artwork, font, manifest and inventory files. Moved the inventory into the edition comparison.

### Fixed

- Warned that Modpack Maker replaces its previous output and that uninstalling can leave files in a custom profile.
- Moved the destination check to the wizard’s Ready screen and identified the Deluxe scenario.
- Corrected the diagnostic to follow linked mod folders and skip directories ending in `.modinfo`.

## Compact edition - 2026-12-06

### Added

- Listed ten required DLC folders and mapped each component choice to its expected files.
- Added secondary library and drive checks, symptom-based troubleshooting, log and save locations, and a printable campaign record.

### Changed

- Condensed 12.3.0 to 12 pages. Included HTML and a PDF builder in the six-file archive.
- Documented stable 5.4.8 and the fresh-game requirement for the 5.5.0 beta. Included both installer digests and explained the November hotfix.

### Removed

- Removed macOS metadata, the old runtime and font recipe, third-party DLL advice and historical tuning and add-on lists.

### Fixed

- Extended backups to the whole profile, including `ModdedSaves`, `Saves` and `ModUserData`. Added a known-save reload test with the original setup.
- Clarified cache cleanup, map backups, pack staging and the return to solo play.

## 13.0.0 (Essential edition) - 2026-12-06

### Changed

- Condensed 12.3.0 independently of Compact. Retained the eight installation steps, 5.5.0 digest, both destinations, component checks, multiplayer and recovery in five pages.
- Kept linked navigation, bookmarks and copyable fish commands in a four-file archive.

### Removed

- Removed separate cover and contents pages, diagrams, worksheets, extended reference tables, the mod catalog and experimental DLL workarounds.

## 12.3.0 - 2026-12-06

### Changed

- Used the v12.2.0 ZIP as the baseline. Its PDF matched the README digest. The separately supplied PDF differed.
- Refined captions, paths and warnings across 26 pages. Qualified package versions, save compatibility and cleanup behavior.

### Fixed

- Added read-only `readlink -e` checks for `S:` and `Z:`. Required the actual Steam game directory regardless of drive letter.
- Replaced assumed causes with reversible tests for Protontricks discovery, UI failures, CPU affinity, WoW64 and mismatched packs. Flagged CachyOS detection issue #454.

## 12.2.0 - 2026-12-06

### Added

- Added direct procedure links, a ten-field compatibility worksheet, privacy guidance and a recovery route.
- Added PASS and CHECK messages to the read-only fish checks and linked Flathub guidance.

### Changed

- Distinguished published installer digests from local testing. Explained when a mismatched digest or destination should stop installation.

### Fixed

- Corrected section headers on continuation pages and added a contents locator to the footer.

## 12.1.0 - 2026-12-06

### Added

- Added section headers, contents links, a source register and examples for custom Steam libraries, prefixes and Flatpak permissions.
- Added backup and rollback checks, multiplayer file comparisons and a minimal bug report.

### Changed

- Separated fish commands from Steam launch options. Distinguished moving a prefix from deleting it and qualified the community DLL workaround.

### Removed

- Removed an unsupported popularity ranking and a duplicate WoW64 warning.

## 12.0.0 - 2026-12-06

### Added

- Added linked contents, nine workflow diagrams, read-only fish checks, a glossary and a source register.
- Added backup, restore and reload checkpoints, a multiplayer record and privacy checks for bug reports.
- Documented stable and beta choices and the published SHA-256 for the launcher v1.1.0 Linux archive.

### Changed

- Rebuilt the 24-page guide from HTML and CSS with larger text, repeated table headers and linked navigation.
- Qualified the historical Protontricks 1.12.0 minimum, distribution matrix, performance settings and crash reports.

## 11.11.0 - 2026-12-03

### Added

- Introduced PDF tagging, six figures, mod guidance, VP 5.5.0 and memory advice across 11.0.0–11.11.0.

### Changed

- Redesigned the PDF for PDF/UA-1 and adopted the Vox Populi Launcher name.

### Fixed

- Corrected the SHA-256 for civ5vp-installer 1.1.0.

## 10.9.3 - 2026-10-03

### Added

- Added graphical installation, English-language setup, configuration and mod instructions across 10.0.0–10.9.3.

## 9.0.6 - 2026-09-22

### Added

- Extended distribution coverage and documented `vcrun2008`, `corefonts` and civ5vp-installer across 9.0.0–9.0.6.

## 8.0.0 - 2026-09-12

### Added

- Published the first installation guide across 1.0.0–8.0.0 using the Inno Setup script and [CivFanatics thread 702075](https://forums.civfanatics.com/threads/vox-populi-5-1-4-on-linux-cachyos-using-steam-proton.702075/).

---

**Verification limits.** Compact and the illustrated field guide passed automated PDF/UA-1 checks with veraPDF 1.30.4. Their diagnostics ran on nine and fifteen simulated layouts respectively. Live installs, gameplay, multiplayer and screen-reader use remained untested.
