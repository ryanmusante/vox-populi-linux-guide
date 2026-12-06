# Vox Populi on CachyOS

**Civilization V + Vox Populi via Steam and Proton**  
Revision **12.3.0** · 2026-12-06 · Independent community guide

[Open the complete PDF guide](vox-populi-cachyos.pdf) · [Revision history](CHANGELOG.md) · [License](LICENSE)

A GUI-first handbook for installing, configuring and maintaining Vox Populi on CachyOS with native Steam. It also covers other Linux distributions, optional tuning, multiplayer modpacks, recovery and troubleshooting. The PDF is the complete guide; this README is a repository overview.

## Compatibility snapshot

| Item | Documented target |
|---|---|
| Game | Civilization V: Brave New World, all DLC; Windows build via Proton |
| Vox Populi | 5.5.0 beta (November 24, 2026 release); 5.4.8 is identified as the preceding stable line in the prior edition |
| Steam | Native Steam on CachyOS; other packagings described in §3 |
| Proton | 11.0 / Experimental and the documented CachyOS variant |
| Protontricks | 1.14.1-1 in the original package snapshot; prefer a currently supported version |
| Alternative launcher | Vox Populi Launcher v1.1.0 |

These are the guide's documented targets, not a guarantee that every current software combination works. The PDF explicitly separates upstream verification, source-derived behavior, community reports and untested paths. No live game or installer execution was performed in this editorial rebuild.

## Using the guide

1. Read §§1–3 for the architecture, prerequisites and distribution differences.
2. Follow §§4–6 in order, including each verification checkpoint.
3. Back up saves, settings and mods before changing the installation.
4. Use §§7–12 for configuration, extensions and maintenance.
5. Use §§13–18 for diagnostics, recovery, optional terminal checks, the printable compatibility worksheet, terminology and sources. The contents page includes direct links to the digest and placement checks.

Keep the actual Steam game directory and the Proton Documents directory distinct. The PDF's two-path installer explanation is essential. Avoid the phantom Windows Steam installation directory. Verify the actual S: drive mapping (or use the full Z: path); the optional checks include read-only canonical path inspection. When selecting a release, distinguish stable from beta and verify the exact downloaded asset's SHA-256 against the upstream listing.

## Main references

- [Vox Populi releases](https://github.com/VoxPopuliTeam/Vox-Populi/releases)
- [Vox Populi 5.5 asset digests](https://github.com/VoxPopuliTeam/Vox-Populi/releases/expanded_assets/Release-5.5)
- [Valve Proton FAQ](https://github.com/ValveSoftware/Proton/wiki/Proton-FAQ)
- [Protontricks](https://github.com/Matoking/protontricks)
- [Vox Populi Launcher](https://github.com/Alpakinator/civ5vp-installer/releases)
- [Vox Populi issue tracker](https://github.com/LoneGazebo/Community-Patch-DLL/issues)
- [Guide issue tracker](https://github.com/ryanmusante/vox-populi-cachyos/issues)

Additional references and their evidence status are in the PDF. Selected upstream release and compatibility references were rechecked on 2026-12-06, including the standard Proton prefix, S: drive concept and Flatpak permissions. The three installer asset digests were matched against upstream listings in v12.2.0 and are unchanged in this revision. The v12.3.0 pass rechecked Valve’s game-drive documentation and the reported Protontricks custom CachyOS tool detection issue. Other software versions remain historical snapshots. The two original installer digests and the additional Linux archive digest were matched to upstream published values, not independently computed from downloaded executables.

## PDF release verification

- 26 US Letter pages; searchable text and vector diagrams, no embedded raster images.
- 50 bookmarks, 194 internal link annotations and 39 external link annotations (25 unique URLs).
- All 18 contents page numbers match the corresponding bookmarks.
- All 194 internal links resolve to 59 named destinations; every page was rendered in MuPDF and Poppler.
- Tagged PDF with PDF/UA-1 identification; formal conformance and assistive-technology testing remain outstanding.

PDF SHA-256:

```text
d618463c7ce9897a109cb97de9ccecf3d4cd24ae7f5fa2e841a68f33c1889164
```

Optional local verification (fish-compatible):

```fish
sha256sum vox-populi-cachyos.pdf
pdfinfo vox-populi-cachyos.pdf
pdffonts vox-populi-cachyos.pdf
pdfimages -list vox-populi-cachyos.pdf
```

The release archive intentionally contains only README.md, CHANGELOG.md, LICENSE and the PDF. The revised PDF uses a reconstructed HTML/CSS pipeline (WeasyPrint 68.0; Carlito, Noto Sans and DejaVu Sans Mono), with decimal page labels and lossless PDF object-stream packaging via PyMuPDF. The build source is not included in the four-file release. Exact byte-for-byte reproducibility is not established.

## License

See [LICENSE](LICENSE). Civilization, Steam, Proton and Vox Populi names identify the relevant projects and products; this guide is independent and does not imply endorsement.
