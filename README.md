# Vox Populi on CachyOS

**Illustrated field guide · 18 US Letter pages · December 6, 2026**

[Open the PDF](vox-populi-cachyos.pdf) · [Compare editions](EDITION-COMPARISON.md) · [Read the changelog](CHANGELOG.md)

This guide covers Civilization V’s Windows build on Linux through Steam and Proton. For a first installation, start on page 2 and finish by saving a small game, quitting, and reloading it through **MODS → NEXT** on page 9. For an existing campaign, back up the active profile and check the recorded release, components and launch route before changing the installation. If the installer uses a custom profile, back up the default one too. The installer still cleans named files there.

| What you need | PDF pages |
|---|---:|
| Choose a release, verify its download and check the ten required DLC folders | 3–4 |
| Locate the game and profile, choose Protontricks and run the two-path installer | 5–7 |
| Choose components and verify a single-player save | 8–9 |
| Adjust settings or test an add-on | 10–11 |
| Set up a shared multiplayer pack | 12 |
| Update the installation or restore a working campaign | 13 |
| Diagnose a symptom, collect logs and report a reproducible failure | 14–16 |
| Inspect local paths in fish and record the setup that reloaded your save | 17–18 |

Print the worksheet on page 18 or copy its fields into a text file. Record the launch route, installer or pack checksum, and reload result alongside the save.

## Package contents

The **5 files** at the root of the illustrated ZIP are `vox-populi-cachyos.pdf`, `README.md`, `CHANGELOG.md`, `LICENSE`, and `EDITION-COMPARISON.md`.

The PDF contains all eight diagrams, both graphs and all thirteen tables. Page 6 restores the historical Protontricks package-version plot. Page 10 compares free virtual address space in two configurations using one reported turn-282 save. The edition comparison gives the original page references and identifies all 44 historical PDFs by checksum.

The cover restores the navy-and-gold hex artwork, Poppins headings and Carlito body type. The figures and code also use Noto Sans, DejaVu Sans and DejaVu Sans Mono. Ryan Musante’s MIT license covers the guide and its illustrations. The embedded fonts have their own licenses, reproduced under [font notices](#font-notices). [Guide license](LICENSE) · [Poppins](https://github.com/google/fonts/blob/main/ofl/poppins/OFL.txt) · [Carlito](https://github.com/google/fonts/blob/main/ofl/carlito/OFL.txt) · [Noto Sans](https://github.com/google/fonts/blob/main/ofl/notosans/OFL.txt) · [DejaVu fonts](https://github.com/dejavu-fonts/dejavu-fonts/blob/master/LICENSE)

## Release choice

**[high]** On December 6, 2026, the project listed 5.4.8 as stable and 5.5 as beta. The guide uses 5.4.8 for a new campaign. The beta installer is labeled 5.5.0 and requires a fresh campaign. Resume an existing save with its original release and component set. [Project installation thread](https://forums.civfanatics.com/threads/what-is-vox-populi-%E2%80%93-how-to-install.528034/) · [5.5 beta notes](https://forums.civfanatics.com/threads/new-beta-version-%E2%80%93-5-5-november-24-2026.705505/)

## Alternate Steam installations

**Flatpak Steam.** Install Flatpak Protontricks and grant it access to the installer and the actual Steam library. The following fish command opens the stable installer in Civilization V’s prefix, Steam App ID 8930. For a different release, change the filename. [Flatpak package instructions](https://github.com/flathub/com.github.Matoking.protontricks/blob/master/README.md)

```fish
set installer "$HOME/Downloads/Vox.Populi.5.4.8.exe"
flatpak run --command=protontricks-launch com.github.Matoking.protontricks --appid 8930 "$installer"
```

**Custom prefix with native Protontricks.** Set the compatibility-data path to the same directory Civ V uses in Steam. Replace the example below with the existing directory containing the active `pfx`. Page 17 shows how to check the mapping. [Protontricks custom-prefix instructions](https://github.com/Matoking/protontricks)

```fish
set installer "$HOME/Downloads/Vox.Populi.5.4.8.exe"
set compat_dir "$HOME/Games/civ5-compatdata"
env STEAM_COMPAT_DATA_PATH="$compat_dir" protontricks-launch --appid 8930 "$installer"
```

**Optional Steam game drive.** If you enable the option below under **Properties → General → Launch Options**, use page 17 to inspect where `S:` points. Match the complete wizard path with **Installed Files → Browse**. A verified `Z:` path also works. [Valve runtime options](https://github.com/ValveSoftware/Proton#runtime-config-options)

```text
PROTON_SET_GAME_DRIVE=1 %command%
```

## Installer download checksums

**[high]** The audit measured these four upstream downloads and matched their sizes and SHA-256 values against the release records. Match the exact filename and release before running an installer. [Stable assets](https://api.github.com/repos/VoxPopuliTeam/Vox-Populi/releases/tags/Release-5.4.8) · [Beta assets](https://api.github.com/repos/VoxPopuliTeam/Vox-Populi/releases/tags/Release-5.5) · [Community launcher v1.1.0 assets](https://api.github.com/repos/Alpakinator/civ5vp-installer/releases/tags/v1.1.0)

| Asset | Bytes | SHA-256 |
|---|---:|---|
| `Vox.Populi.5.4.8.exe` | 110,434,971 | `af311eaf212e6c37f27d20b16e9d3fdc9f1ce73b3e7717bee1906635fbce183a` |
| `Vox.Populi.5.5.0.exe` | 109,826,403 | `ef13c55649ade074480da66a2da7d21a8dc742085e2ebc9fea8420eec6fa5e6e` |
| `civ5vp-installer-linux-x86_64` | 31,447,840 | `de9b4e63cdd23300e9b4e9688e50b11789c1bf2bc1a95858d0db23f854e41dcf` |
| `civ5vp-installer-linux-x86_64.tar.gz` | 14,499,103 | `88a6c4e6b410b1d575e4f7747e83ead3ce1471f275af4eb72b59ad9908477238` |

## Verify the PDF

From the extracted ZIP, run the following in fish. The first command checks the exact PDF bytes. The second uses Poppler and ripgrep to display the page count, page size and tagging status.

```fish
printf '%s  %s\n' 'de4ada66416541c0c8f983e4c00b585577d14be6b9490a51e0d28566f6b02928' 'vox-populi-cachyos.pdf' | sha256sum --check
pdfinfo vox-populi-cachyos.pdf | rg '^(Tagged|Pages|Page size):'
```

Expected output follows. Spacing varies by Poppler version.

```text
vox-populi-cachyos.pdf: OK
Tagged: yes
Pages: 18
Page size: 612 x 792 pts (letter)
```

## What was tested

**[high]** All 18 pages were rendered with Poppler and MuPDF. All 16 contents entries and 30 bookmarks resolve. Each of the ten vector figures has alternative text. The thirteen tagged tables have 84 uniquely indexed headers, and all nine font subsets are embedded. The PDF passed all 106 applicable rules in veraPDF 1.30.4’s automated PDF/UA-1 check. All 83 distinct external links in the PDF and rendered Markdown resolved during the December 6, 2026 review.

The printed fish examples were checked for syntax. The read-only diagnostic ran on 15 simulated Steam layouts, including linked mod folders, missing files or DLC, a secondary library, a custom prefix, redirected Documents and misplaced game files. Live installation, gameplay, multiplayer and screen-reader use remain untested. For local verification, use the single-player reload on page 9 or the short shared session on page 12.

## Font notices

<details>
<summary>Poppins, Carlito and Noto Sans — SIL Open Font License 1.1</summary>

- Copyright 2020 The Poppins Project Authors (https://github.com/itfoundry/Poppins)
- Copyright 2013 The Carlito Project Authors (https://github.com/googlefonts/carlito), with Reserved Font Name "Carlito"
- Noto Sans. Copyright 2015 Google LLC. All Rights Reserved.

```text
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

</details>

<details>
<summary>DejaVu Sans and DejaVu Sans Mono — Bitstream Vera and Arev notices</summary>

```text
Fonts are (c) Bitstream (see below). DejaVu changes are in public domain.
Glyphs imported from Arev fonts are (c) Tavmjong Bah (see below)


Bitstream Vera Fonts Copyright
------------------------------

Copyright (c) 2003 by Bitstream, Inc. All Rights Reserved. Bitstream Vera is
a trademark of Bitstream, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of the fonts accompanying this license ("Fonts") and associated
documentation files (the "Font Software"), to reproduce and distribute the
Font Software, including without limitation the rights to use, copy, merge,
publish, distribute, and/or sell copies of the Font Software, and to permit
persons to whom the Font Software is furnished to do so, subject to the
following conditions:

The above copyright and trademark notices and this permission notice shall
be included in all copies of one or more of the Font Software typefaces.

The Font Software may be modified, altered, or added to, and in particular
the designs of glyphs or characters in the Fonts may be modified and
additional glyphs or characters may be added to the Fonts, only if the fonts
are renamed to names not containing either the words "Bitstream" or the word
"Vera".

This License becomes null and void to the extent applicable to Fonts or Font
Software that has been modified and is distributed under the "Bitstream
Vera" names.

The Font Software may be sold as part of a larger software package but no
copy of one or more of the Font Software typefaces may be sold by itself.

THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF COPYRIGHT, PATENT,
TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL BITSTREAM OR THE GNOME
FOUNDATION BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING
ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF
THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM OTHER DEALINGS IN THE
FONT SOFTWARE.

Except as contained in this notice, the names of Gnome, the Gnome
Foundation, and Bitstream Inc., shall not be used in advertising or
otherwise to promote the sale, use or other dealings in this Font Software
without prior written authorization from the Gnome Foundation or Bitstream
Inc., respectively. For further information, contact: fonts at gnome dot
org.

Arev Fonts Copyright
------------------------------

Copyright (c) 2006 by Tavmjong Bah. All Rights Reserved.

Permission is hereby granted, free of charge, to any person obtaining
a copy of the fonts accompanying this license ("Fonts") and
associated documentation files (the "Font Software"), to reproduce
and distribute the modifications to the Bitstream Vera Font Software,
including without limitation the rights to use, copy, merge, publish,
distribute, and/or sell copies of the Font Software, and to permit
persons to whom the Font Software is furnished to do so, subject to
the following conditions:

The above copyright and trademark notices and this permission notice
shall be included in all copies of one or more of the Font Software
typefaces.

The Font Software may be modified, altered, or added to, and in
particular the designs of glyphs or characters in the Fonts may be
modified and additional glyphs or characters may be added to the
Fonts, only if the fonts are renamed to names not containing either
the words "Tavmjong Bah" or the word "Arev".

This License becomes null and void to the extent applicable to Fonts
or Font Software that has been modified and is distributed under the
"Tavmjong Bah Arev" names.

The Font Software may be sold as part of a larger software package but
no copy of one or more of the Font Software typefaces may be sold by
itself.

THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL
TAVMJONG BAH BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.

Except as contained in this notice, the name of Tavmjong Bah shall not
be used in advertising or otherwise to promote the sale, use or other
dealings in this Font Software without prior written authorization
from Tavmjong Bah. For further information, contact: tavmjong @ free
. fr.
```

</details>
