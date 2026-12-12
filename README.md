# Vox Populi on CachyOS

**[Open the 25-page guide](vox-populi-linux.pdf)** · [Find a procedure](#reading-guide) · [Verify the package](#verify-the-package)

Ryan Musante · 12 December 2026 · Civilization V with Vox Populi 5.5.1

## Archive contents

The guide archive contains exactly five files, all in the same folder.

| File | Contents |
|---|---|
| [vox-populi-linux.pdf](vox-populi-linux.pdf) | Illustrated setup, troubleshooting and recovery guide. Page 24 contains the read-only fish diagnostic. |
| [README.md](README.md) | This file, including checksums, component rules and typeface notices. |
| [CHANGELOG.md](CHANGELOG.md) | Changes in this release and earlier editions. |
| [EDITION-COMPARISON.md](EDITION-COMPARISON.md) | Page maps for earlier editions and a historical PDF inventory. |
| [LICENSE](LICENSE) | MIT license for the guide. |

The game, VP installer, Linux launcher and add-ons are separate downloads. Use the release links in the PDF and check the digest for the exact file you download.

## Reading guide

For a new single-player campaign, follow pages 3 through 11 and finish by reloading a test save. The worked example uses [Vox Populi 5.5.1](https://github.com/VoxPopuliTeam/Vox-Populi/releases/tag/Release-5.5.1) on Steam’s Windows build of Civilization V through Proton. For an existing save, check [the project’s version notes](https://forums.civfanatics.com/threads/new-stable-version-%E2%80%93-5-5-1-december-8-2026.705505/) before changing the installation.

| Task | Pages |
|---|---|
| Check the Windows installer and prepare Steam on your distribution | 3–4 |
| Back up, check DLC, find both paths and configure Protontricks | 5–8 |
| Install, inspect both destinations and reload a test save | 9–11 |
| Adjust settings and recover an off-screen window | 12–13 |
| Review [component IDs and conflicts](#component-rules) and add-on releases | 14–16 |
| Install a shared pack or switch back to solo play | 17 |
| Update, roll back or remove the installation | 18–19 |
| Diagnose a crash, collect logs or use the alternative launcher | 20–23 |
| Inspect local paths, use a custom prefix and look up terms | 24–25 |

## Verify the package

Open fish in the folder containing these five files. This command uses the SHA-256 values in this README to check the other four files. It reads the files without changing them.

~~~fish
printf '%s\n' \
    '19c3c6da77cb4704518f83994963e3e8935343836db2aafeb8cab520fccbfb43  vox-populi-linux.pdf' \
    '5d8e44a20e1c252d7cd4d27c8a43f2e00101e0c2e997b07ccff4ac31909dcea9  CHANGELOG.md' \
    '1b80d1d5894381ebf8ac4f13df5c756afb15761f792ae2c6ec365eeb0538a262  EDITION-COMPARISON.md' \
    '2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64  LICENSE' | sha256sum --check -
~~~

Expected output for an unchanged copy

~~~text
vox-populi-linux.pdf: OK
CHANGELOG.md: OK
EDITION-COMPARISON.md: OK
LICENSE: OK
~~~

If a check fails, confirm the filename, capitalization and edition. A text editor or Git checkout can change line endings and therefore the checksum. Compare with a fresh extraction before replacing any local edits.

## Component rules

Page 15 summarizes the 23 block entries in the six VP 5.5.1 descriptors. Open a component below to compare its dependencies, blocks and references with an installed `.modinfo` file. The version beside each component is its internal version. Check the identifier and the version range together.

<details>
<summary>(1) Community Patch · version 152</summary>

[Tagged descriptor](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%281%29%20Community%20Patch/%281%29%20Community%20Patch%20%28v%20152%29.modinfo) · Component ID `d1b6328c-ff44-4b0d-aad7-c657f83610cd`

| Rule | Target | Target ID | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Dependencies | Civilization V | Game build | 1.0.3.124 | 1.0.3.999 |
| Dependencies | DLC identifier | `7459BA32-5764-44ae-8E95-01AD0E0EFD48` | 0 | 999 |
| Dependencies | DLC identifier | `293C1EE3-1176-44f6-AC1F-59663826DE74` | 0 | 999 |
| Dependencies | DLC identifier | `B685D5DE-7CCA-4e75-81B4-2F60754E6330` | 0 | 999 |
| Dependencies | DLC identifier | `ECF7C605-BA11-4CAC-8D80-D71306AAC471` | 0 | 999 |
| Dependencies | DLC identifier | `B3030D39-C0D8-4bc7-91B1-7AD1CAF585AB` | 0 | 999 |
| Dependencies | DLC identifier | `112C22B2-5308-42b6-B734-171CCAB3037B` | 0 | 999 |
| Dependencies | DLC identifier | `BBB0D085-A0B1-4475-B007-3E549CF3ADC3` | 0 | 999 |
| Dependencies | DLC identifier | `EA67AED5-5859-4875-BF3A-360FE9E55D1B` | 0 | 999 |
| Dependencies | DLC identifier | `0E3751A1-F840-4e1b-9706-519BF484E59D` | 0 | 999 |
| Dependencies | DLC identifier | `6DA07636-4123-4018-B643-6575B4EC336B` | 0 | 999 |
| Blocks | Artificial Unintelligence | `a4a8d2bb-cffd-4d8e-8893-d773f25b6fe1` | 0 | 999 |
| Blocks | Civilization IV Diplomatic Features - Standalone | `275db698-0c69-401e-89a8-7eab501b6bcf` | 0 | 999 |
| Blocks | (1a) Civ IV Diplomatic Features - CP | `781d81cf-49e1-4acb-ae5f-b9e3713f98d3` | 0 | 999 |
| Blocks | Bridges and Canals | `857405dd-7394-471e-8910-a875db36374f` | 0 | 999 |
| Blocks | Squads for VP | `59c70c09-d8ec-4856-b012-33b43b4f98fc` | 0 | 999 |

</details>

<details>
<summary>(2) Vox Populi · version 17</summary>

[Tagged descriptor](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%282%29%20Vox%20Populi/%282%29%20Vox%20Populi%20%28v%2017%29.modinfo) · Component ID `8411a7a8-dad3-4622-a18e-fcc18324c799`

| Rule | Target | Target ID | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Dependencies | (1) Community Patch | `d1b6328c-ff44-4b0d-aad7-c657f83610cd` | 152 | 999 |
| Blocks | (3) CSD for VP | `eead0050-1e3f-4178-a91f-26cf1881ac39` | 0 | 999 |
| Blocks | (4) Civ IV Diplomatic Features | `c7bf7064-d1b1-4708-9e93-7a1560868582` | 0 | 999 |
| Blocks | (5) More Luxuries | `be2d13ee-d18d-410e-8f04-7cd19cd99a98` | 0 | 999 |
| Blocks | (6b) Vox Populi - Compatibility Files (No-EUI) | `828b5b4b-7c62-4afb-a43f-034b596ef5e4` | 0 | 999 |
| Blocks | Promotion Icons for VP | `0f1eab20-b84e-4277-a3cc-f772b952be54` | 0 | 999 |
| Blocks | DLC identifier | `3F49DF54-68B6-44d1-A930-A168628FAA59` | 0 | 999 |
| Blocks | (UI) Religion Spread (Vox Populi) | `ba4d7977-e47e-4145-8577-bd562b0173a3` | 0 | 999 |
| Blocks | (UI) Filters in Trade Route Overview (Vox Populi) | `f30c5651-8fce-44c8-abe6-4bc9bd582098` | 0 | 999 |
| Blocks | Archaeology Aesthetic Adjustments | `10732c4a-9be6-4d41-8ca0-9ffea0dcb19c` | 0 | 999 |
| Blocks | UI - Show XP in Military Overview | `5e4c5a89-f4e0-44f1-9590-da744d7950d5` | 0 | 999 |
| Blocks | Enhanced Naval Warfare for Vox Populi | `675ba5ec-dc5a-400f-9864-8170568d04e5` | 0 | 999 |
| Blocks | (over) More Unique Components for VP | `259c3593-34dd-4fdd-bd7d-8ed67cc0797c` | 0 | 999 |

</details>

<details>
<summary>(3a) VP - EUI Compatibility Files · version 1</summary>

[Tagged descriptor](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%283a%29%20VP%20-%20EUI%20Compatibility%20Files/%283a%29%20VP%20-%20EUI%20Compatibility%20Files%20%28v%201%29.modinfo) · Component ID `24923240-e4fb-4bf6-8f0e-6e5b6cf4d3c2`

| Rule | Target | Target ID | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Dependencies | (1) Community Patch | `d1b6328c-ff44-4b0d-aad7-c657f83610cd` | 152 | 999 |
| Dependencies | (2) Vox Populi | `8411a7a8-dad3-4622-a18e-fcc18324c799` | 17 | 999 |
| Blocks | (UI) Promotion Flags EUI (for VP) | `17498aae-f116-4961-83cf-2fc270dc56dc` | 0 | 999 |
| Blocks | (UI) Improved TechTree Screen for VP/EUI | `e5cc542a-1580-4ca1-b44f-c29c985cf990` | 0 | 999 |

</details>

<details>
<summary>(3b) 43 Civs Community Patch · version 1</summary>

[Tagged descriptor](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%283b%29%2043%20Civs%20Community%20Patch/%283b%29%2043%20Civs%20Community%20Patch%20%28v%201%29.modinfo) · Component ID `6521c02b-1c78-4826-a5b0-faed86235e98`

| Rule | Target | Target ID | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Dependencies | (1) Community Patch | `d1b6328c-ff44-4b0d-aad7-c657f83610cd` | 152 | 999 |

</details>

<details>
<summary>(4a) Squads for VP · version 1</summary>

[Tagged descriptor](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%284a%29%20Squads%20for%20VP/%284a%29%20Squads%20for%20VP%20%28v%201%29.modinfo) · Component ID `3645dbca-bdfb-4d86-bdc5-46cb5a426cc2`

| Rule | Target | Target ID | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Dependencies | (1) Community Patch | `d1b6328c-ff44-4b0d-aad7-c657f83610cd` | 152 | 999 |
| Blocks | Linked and Group Unit Movement for VP-noEUI | `24923240-e4fb-4bf6-link-6e5b6cf4d3c2` | 0 | 999 |
| Blocks | Linked and Group Unit Movement for VP-EUI | `24923240-e4fb-4bf6-link-6e5b6cf4d3c2` | 0 | 999 |
| Blocks | Squads for VP | `59c70c09-d8ec-4856-b012-33b43b4f98fc` | 0 | 999 |
| References | (2) Vox Populi | `8411a7a8-dad3-4622-a18e-fcc18324c799` | 17 | 999 |

</details>

<details>
<summary>(5) Modpack Maker for VP · version 1</summary>

[Tagged descriptor](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%285%29%20Modpack%20Maker%20for%20VP/%285%29%20Modpack%20Maker%20for%20VP%20%28v%201%29.modinfo) · Component ID `eb8f6ed3-109d-4f2f-a81d-516c8d2f91c1`

| Rule | Target | Target ID | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Dependencies | (1) Community Patch | `d1b6328c-ff44-4b0d-aad7-c657f83610cd` | 152 | 999 |
| Blocks | Multiplayer Mods Workaround | `c70dee73-8179-4a19-a3e5-1d931908ff43` | 0 | 999 |

</details>

## Credits and typeface notices

Ryan Musante’s guide is distributed under the [MIT license](LICENSE). This independent guide has no official affiliation with the games, projects or tools it describes.

The PDF embeds subsets of Poppins, Carlito and DejaVu Sans Mono. The notices below also cover fonts used in earlier editions.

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
