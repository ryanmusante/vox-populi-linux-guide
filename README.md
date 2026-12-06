# Vox Populi on CachyOS

**Illustrated field guide · 18 US Letter pages · December 6, 2026**

[Open the illustrated PDF](vox-populi-cachyos.pdf) · [Read the HTML edition](vox-populi-cachyos.html) · [Compare editions and find restored material](EDITION-COMPARISON.md)

The PDF covers installation through Steam and Proton, verification, modpacks, maintenance and recovery. Extract the ZIP before opening the editable HTML so it can find its local figures and fonts.

| Reader’s task | PDF pages |
|---|---:|
| Follow a first installation through a successful save and reload | 2–9 |
| Verify a download, the two destinations or a setup choice | 3, 5, 7–8 |
| Tune a game, add a mod or use a multiplayer pack | 10–12 |
| Roll back or isolate a crash | 13–16 |
| Run the read-only fish checks or record a working campaign | 17–18 |

## Figures and edition history

The [ten numbered SVGs](figures/) include eight diagrams and two graphs. Page 6 redraws the original Protontricks distribution plot using the exact recorded versions. Page 10 visualizes a single tester’s report from the earlier text. Its two measurements apply to one save and configuration. The independent edition comparison includes original page references and an [inventory of 44 distinct PDFs](edition-inventory.csv).

The cover uses the historical hex artwork, Poppins headings, Carlito body text and the earlier navy-and-gold palette. The two OFL notices accompany the bundled fonts. The original [guide license](LICENSE) applies to the guide and its illustrations. [Poppins license](fonts/LICENSE-poppins.txt) · [Carlito license](fonts/LICENSE-carlito.txt)

## Release choice

**[high]** The project identified 5.4.8 as stable and 5.5 as beta on the edition date. Use the campaign’s original release to resume an existing save. The 5.5 beta requires a fresh campaign. The wizard’s Windows executable labels that beta 5.5.0. [Project installation thread](https://forums.civfanatics.com/threads/what-is-vox-populi-%E2%80%93-how-to-install.528034/) · [Beta release notes](https://forums.civfanatics.com/threads/new-beta-version-%E2%80%93-5-5-november-24-2026.705505/)

## Alternate Linux configurations

For Flatpak Steam, install Flatpak Protontricks and allow access to the actual library and installer location. The regular wizard then uses the same two destination checks. The following command opens the verified stable installer. Change the filename for another release. [Flatpak package guidance](https://github.com/flathub/com.github.Matoking.protontricks/blob/master/README.md)

```fish
set installer "$HOME/Downloads/Vox.Populi.5.4.8.exe"
flatpak run --command=protontricks-launch com.github.Matoking.protontricks --appid 8930 "$installer"
```

For native Protontricks with a custom compatibility-data directory, pass the same value used by Civ V in Steam. Replace the example directory below with the existing directory that contains the active `pfx`. Use page 17 to check the mapping first. [Protontricks custom-prefix documentation](https://github.com/Matoking/protontricks)

```fish
set installer "$HOME/Downloads/Vox.Populi.5.4.8.exe"
set compat_dir "$HOME/Games/civ5-compatdata"
env STEAM_COMPAT_DATA_PATH="$compat_dir" protontricks-launch --appid 8930 "$installer"
```

Valve documents an optional game-library drive switch. When using it, inspect the resulting S: target on page 17 and match the complete wizard path with Steam’s **Installed Files → Browse**. A working Z: route needs no extra drive setting. [Valve runtime options](https://github.com/ValveSoftware/Proton#runtime-config-options)

```text
Steam Properties → General → Launch Options
PROTON_SET_GAME_DRIVE=1 %command%
```

## Verified release assets

**[high]** The listed sizes and SHA-256 values were computed from the four downloaded byte streams and compared with the respective GitHub release records. Obtain the exact asset for the release and channel you intend to use. [Stable asset record](https://api.github.com/repos/VoxPopuliTeam/Vox-Populi/releases/tags/Release-5.4.8) · [Beta asset record](https://api.github.com/repos/VoxPopuliTeam/Vox-Populi/releases/tags/Release-5.5) · [Community launcher v1.1.0 asset record](https://api.github.com/repos/Alpakinator/civ5vp-installer/releases/tags/v1.1.0)

| Asset | Bytes | SHA-256 |
|---|---:|---|
| `Vox.Populi.5.4.8.exe` | 110,434,971 | `af311eaf212e6c37f27d20b16e9d3fdc9f1ce73b3e7717bee1906635fbce183a` |
| `Vox.Populi.5.5.0.exe` | 109,826,403 | `ef13c55649ade074480da66a2da7d21a8dc742085e2ebc9fea8420eec6fa5e6e` |
| `civ5vp-installer-linux-x86_64` | 31,447,840 | `de9b4e63cdd23300e9b4e9688e50b11789c1bf2bc1a95858d0db23f854e41dcf` |
| `civ5vp-installer-linux-x86_64.tar.gz` | 14,499,103 | `88a6c4e6b410b1d575e4f7747e83ead3ce1471f275af4eb72b59ad9908477238` |


## Verify the release files

From the extracted guide folder, use the following commands in fish. The manifest covers every delivered file except itself.

```fish
sha256sum --check SHA256SUMS
pdfinfo vox-populi-cachyos.pdf | rg '^(Tagged|Pages|Page size):'
```

Expected PDF properties follow. Spacing varies by Poppler release.

```text
Tagged: yes
Pages: 18
Page size: 612 x 792 pts (letter)
```

The archive PDF’s SHA-256 is `0ee905143e5d86803141968e434655e2eff14bcf978160bd2ca1cf54cea9d5a6`.

## Rebuild the PDF

Use the included [HTML](vox-populi-cachyos.html), [artwork](art/), [figures](figures/), [fonts](fonts/) and [builder](build_pdf.py) together. This build used Python 3.12.16, WeasyPrint 68.0, pydyf 0.13.0, fontTools 4.69.1 and Pango 1.56.3. The diagrams use Noto Sans and bold. The code examples use DejaVu Sans Mono. Keep these installed when rebuilding. Rendered output may differ with another font or library version. [WeasyPrint installation](https://doc.courtbouillon.org/weasyprint/v68.0/first_steps.html)

```fish
env PYTHONHASHSEED=0 SOURCE_DATE_EPOCH=1796599343 python build_pdf.py --output rebuilt.pdf
cmp vox-populi-cachyos.pdf rebuilt.pdf
```

A successful comparison is silent. The archive was extracted and rebuilt in the documented environment.

## Verification scope

**[high]** All 18 pages were rendered with Poppler and MuPDF. The 16 contents entries and 30 bookmarks were checked against their actual destinations, including all ten figures. The PDF contains ten tagged vector figures with alternative text, thirteen tagged tables, 84 uniquely indexed table headers, and nine embedded fonts. veraPDF 1.30.4 passed its PDF/UA-1 machine profile with zero failed rules.

The fish snippets were checked against their printed versions. The diagnostic ran against nine simulated Steam layouts, including a secondary library, a redirected Documents folder, custom compatibility data, a missing required DLC and a misleading game directory. No live Civ V installation, campaign, multiplayer session or screen-reader test was performed. Use the new-game save/reload check on page 9 and the short shared test on page 12 for local acceptance.
