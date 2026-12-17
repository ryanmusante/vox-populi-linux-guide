# Vox Populi on CachyOS

**[Open the 25-page guide](vox-populi-linux.pdf)** · [Find a procedure](#reading-guide) · [Check downloads](#download-records) · [Verify the files](#verify-the-guide-files) · [Changelog](CHANGELOG.md)

Ryan Musante · Civilization V with Vox Populi 5.5.1 · 16 December 2026

## Choose your route

| Goal | Start here | Pass condition |
|---|---|---|
| First single-player game | Pages 3–11. Use the Windows game through Proton. | Enable the intended components through MODS → NEXT. Save, quit, reload and advance one turn. |
| Existing campaign | Pages 3, 5 and 18. Keep the original version and a backup. | A copy loads through the same menu with its original mods. Keep the original save untouched. |
| Shared game | Pages 5 and 17. Choose one pack method for the group. | Each PC loads the same pack from the main menu and can rejoin a saved game. |
| Failed launch or crash | Pages 19–23. Preserve the prior turn and logs before retrying. | A repeatable test separates the base game, VP setup and any extras. |

**Save compatibility.** Stay on your original 5.4.x setup to finish that campaign. Start a fresh game for the 5.5 series. The project expects a 5.5.0 save to load in 5.5.1, although some fixes affect only new games. If **Arson in the Dockyards** has already expired, its effect can remain active after the update. Test a copy before continuing. [Maintainer’s release notes](https://forums.civfanatics.com/threads/new-stable-version-%E2%80%93-5-5-1-december-8-2026.705505/)

[Prepare the wizard](#before-running-the-windows-wizard) · [Inspect the installation](#inspect-a-regular-installation) · [Pack notes](#pack-notes) · [Campaign record](#campaign-record) · [Component rules](#component-rules)

## Guide folder contents

The guide comprises five files in the same folder. Keep them together when copying or replacing the guide.

| File | Contents |
|---|---|
| [vox-populi-linux.pdf](vox-populi-linux.pdf) | Illustrated setup, troubleshooting and recovery guide. Page 24 contains the read-only fish diagnostic. |
| [README.md](README.md) | This file, including checksums, component rules and typeface notices. |
| [CHANGELOG.md](CHANGELOG.md) | Changes in this release and earlier editions. |
| [EDITION-COMPARISON.md](EDITION-COMPARISON.md) | Page maps for earlier editions and a historical PDF inventory. |
| [LICENSE](LICENSE) | MIT license for the guide. |

The game, VP installer, Linux launcher and add-ons are separate downloads. Use the release links in the PDF and check the digest for the exact file you download.

## Reading guide

The guide uses Steam App ID `8930`. The game folder ends in the Roman numeral **V** and the profile folder ends in the digit **5**. The game contains `Assets/DLC`. The profile holds `MODS`, saves and `config.ini`. Bookmark both before opening the wizard.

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

## Download records

Use one installation method at a time. The first route runs a Windows installer through Protontricks in App ID `8930`. The second runs a community installer on Linux. Both use the Windows build of Civilization V through Proton.

| Route | Release | File | Bytes |
|---|---|---|---:|
| Windows wizard | [VP 5.5.1](https://github.com/VoxPopuliTeam/Vox-Populi/releases/tag/Release-5.5.1) | `Vox.Populi.5.5.1.exe` | 109,910,159 |
| Linux launcher | [v2.1.7](https://github.com/Alpakinator/civ5vp-installer/releases/tag/v2.1.7) | `civ5vp-installer-linux-x86_64.tar.gz` | 15,250,891 |
| Archived Linux launcher | [v2.1.3](https://github.com/Alpakinator/civ5vp-installer/releases/tag/v2.1.3) | `civ5vp-installer-linux-x86_64.tar.gz` | 15,299,802 |

Both Linux launcher archives use the same filename. The listed byte counts and digests were checked against the release records and the downloaded files on 16 December 2026. In your download folder, run **only the check for the release you chose**. Compare its byte count and SHA-256 with the corresponding GitHub asset record below. Stop on a mismatch. A matching digest establishes file identity only.

<details>
<summary>Verify the Windows installer and both launcher editions</summary>

[VP 5.5.1 asset record](https://api.github.com/repos/VoxPopuliTeam/Vox-Populi/releases/tags/Release-5.5.1)

~~~fish
stat --format='%s bytes' -- Vox.Populi.5.5.1.exe
and printf '%s\n' '2155a983f93e9d66f67f94df5cbecaf5263f6925d40500f7ab17a9f289dd04f4  Vox.Populi.5.5.1.exe' | sha256sum --check -
~~~

[Linux launcher v2.1.7 asset record](https://api.github.com/repos/Alpakinator/civ5vp-installer/releases/tags/v2.1.7)

~~~fish
stat --format='%s bytes' -- civ5vp-installer-linux-x86_64.tar.gz
and printf '%s\n' '78265bf2240f7125b7fb1f9c2647cb749a9cd9f3a6348dbb23a499d07e29f955  civ5vp-installer-linux-x86_64.tar.gz' | sha256sum --check -
~~~

[Linux launcher v2.1.3 asset record](https://api.github.com/repos/Alpakinator/civ5vp-installer/releases/tags/v2.1.3) for a retained older archive only

~~~fish
stat --format='%s bytes' -- civ5vp-installer-linux-x86_64.tar.gz
and printf '%s\n' '16cda96ac19aede5d9df4a5346123094ea2aace5ff4eb9937cb4b1c1bcb95446  civ5vp-installer-linux-x86_64.tar.gz' | sha256sum --check -
~~~

</details>

**Linux launcher.** Version 2.1.7 addresses the Debian 13 startup error involving `GLIBC_2.43`. The archive check identifies the launcher. Its [release selector](https://github.com/Alpakinator/civ5vp-installer/blob/v2.1.7/README.md) initially offers the newest VP release. Check the selection before pressing **Install**. Choose official VP 5.5.1 for this walkthrough or the original release for a continuing campaign. Preserve existing game-folder customizations first.

**Engine choice.** The [release workflow](https://github.com/Alpakinator/civ5vp-installer/blob/v2.1.7/.github/workflows/release.yml) bundles [LuaJIT](https://github.com/Alpakinator/civ5vp-installer/blob/v2.1.7/crates/toolchain/src/luajit/released.rs). Keep the 32-bit game selected and leave the optional 64-bit patch and Proton changes off for the initial test. After a launcher update, compare the [LuaJIT identifier beside the pack code](https://github.com/Alpakinator/civ5vp-installer/blob/v2.1.7/CHANGELOG.md#L80-L85) on each PC before resuming a shared game.

## Before running the Windows wizard

**Existing campaign.** Before switching from the native game or changing Proton, close Civ V and exit Steam. Follow the [page 5 backup procedure](vox-populi-linux.pdf#page=5) for the working installation. Include linked data and verify a known save in the copy. For the native Aspyr port, check `~/.local/share/Aspyr/`. Keep this backup separate from the Windows profile created below.

1. **Start the Windows build.** Let Steam finish the [November hotfix](https://store.steampowered.com/news/app/8930/view/670634371777036871), then launch Civilization V through Proton once and quit. The [VP maintainer](https://forums.civfanatics.com/threads/new-stable-version-%E2%80%93-5-5-1-december-8-2026.705505/) ties the late-game crash fixes to that update.
2. **Back up the profile.** Find the game and profile on [page 6](vox-populi-linux.pdf#page=6). Exit Steam, then copy the whole active profile to a dated backup. Under `Assets/DLC`, preserve any custom `VPUI` and `UI_bc1` folders. If you edited Brave New World, also save `Expansion2/Expansion2.Civ5Pkg` and `Expansion2/Sounds/XML/MinorCivSounds_VoxPopuli.xml` if present. The [wizard writes both audio-related files](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/VPSetupData.iss#L59-L65).
3. **Check custom destinations.** If you install to another profile, also back up `Documents/My Games/Sid Meier's Civilization 5` in the same prefix. The [5.5.1 wizard](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/VPSetupData.iss#L85-L116) clears its cache, tips XML and named mod folders even when the selected installation path differs.
4. **Check the helper.** Reopen Steam. Run the **Native Protontricks** or **Flathub Protontricks** commands below, depending on your installation. Look for **8930** in the search results before continuing on [page 9](vox-populi-linux.pdf#page=9).

**Ubuntu 24.04 and 26.04.** The [page 4](vox-populi-linux.pdf#page=4) installer needs matching versions of `steam-libs` and `steam-libs-i386`. Ubuntu publishes the installer and Protontricks in **multiverse**, and the Steam libraries in **universe**. These are the Ubuntu archive versions checked on 16 December 2026.

| Ubuntu | steam-installer · amd64 | steam-libs-i386 · i386 | protontricks |
|---|---|---|---|
| 24.04 LTS · Noble | [1:1.0.0.79~ds-2](https://launchpad.net/ubuntu/noble/+package/steam-installer) | [1:1.0.0.79~ds-2](https://launchpad.net/ubuntu/noble/+package/steam-libs-i386) | [1.10.5-1](https://launchpad.net/ubuntu/noble/+package/protontricks) |
| 26.04 LTS · Resolute | [1:1.0.0.85~ds-2build1](https://launchpad.net/ubuntu/resolute/+package/steam-installer) | [1:1.0.0.85~ds-2build1](https://launchpad.net/ubuntu/resolute/+package/steam-libs-i386) | [1.13.1+ds-1](https://launchpad.net/ubuntu/resolute/+package/protontricks) |

Both listed Protontricks versions predate the upstream V42 fixes. If the native build cannot read the Steam library, check the Flathub version below. To check what your PC can install, use current APT indexes.

~~~fish
dpkg --print-foreign-architectures
apt-cache policy steam-installer steam-libs:amd64 steam-libs-i386:i386 protontricks
~~~

On amd64, look for `i386` in the first result. Check that all three Steam packages have the same candidate version. Compare the installed and candidate versions in the [APT policy output](https://manpages.debian.org/trixie/apt/apt-cache.8.en.html). An absent entry or a candidate of `(none)` means the local indexes offer no installable version under the current policy. Check the distribution release, architecture and enabled repositories before changing the installation. If you use Flathub, check its helper separately.

**Native Protontricks**

The [page 7 check](vox-populi-linux.pdf#page=7) uses fish’s `command` to bypass a function or alias. If your usual shortcut starts the Flatpak, run the Flathub check below as well. Each result describes the executable you invoked.

~~~fish
command protontricks --version
command protontricks --search "Civilization V"
~~~

**Flathub Protontricks**

~~~fish
command flatpak run com.github.Matoking.protontricks --version
command flatpak run com.github.Matoking.protontricks --search "Civilization V"
~~~

If the search fails with **Invalid file magic number**, compare the running version with the [V42 parser fixes](https://github.com/Matoking/protontricks/blob/1.15.2/CHANGELOG.md#L7-L14). Version 1.15.1 added the first fix. Version 1.15.2 corrected variable-length fields. On 16 December 2026, [Arch Extra](https://archlinux.org/packages/extra/any/protontricks/) listed 1.14.1-1 and the [Flathub manifest](https://github.com/flathub/com.github.Matoking.protontricks/blob/e153f9eab489db53c36a69d3dd61a151442101ed/com.github.Matoking.protontricks.yml) specified 1.15.2. The [page 7 chart](vox-populi-linux.pdf#page=7) records earlier versions. Use a maintained build with both fixes.

If the search runs but omits the game, confirm that you launched the Windows build through Proton. The [standard search](https://github.com/Matoking/protontricks/blob/1.15.2/src/protontricks/cli/main.py#L275-L287) filters for Windows apps. In the library with the active prefix, look for the [two items Protontricks 1.15.2 checks](https://github.com/Matoking/protontricks/blob/1.15.2/src/protontricks/steam.py#L110-L123) inside `steamapps/compatdata/8930`. The `pfx` directory and `pfx.lock` file sit side by side. If either is missing, revisit [page 20](vox-populi-linux.pdf#page=20). For Flatpak, review [access to a second library](https://github.com/flathub/com.github.Matoking.protontricks#configuration) before reinstalling anything.

**Find the right prefix.** If the game is missing from the normal search, use the [broader search](https://github.com/Matoking/protontricks/blob/1.15.2/src/protontricks/cli/main.py#L83-L98) in Protontricks 1.14.0 or later. Choose the command for your installation.

~~~fish
command protontricks --search-all "Civilization V"
~~~

~~~fish
command flatpak run com.github.Matoking.protontricks --search-all "Civilization V"
~~~

This [search still filters for Windows apps](https://github.com/Matoking/protontricks/blob/1.15.2/src/protontricks/cli/main.py#L306-L338). If only this search finds 8930, check which Steam installation owns that prefix. Confirm that its Browse window opens the game directory you intend to modify. For the page 25 example, use the compatibility directory from that same installation. The command stops if the directory lacks `pfx`.

## Inspect a regular installation

Use a fresh fish session with GNU findutils and coreutils. Set the library, prefix and profile paths to the actual locations on pages 6 and 25. On a case-sensitive filesystem, compare the spelling of every folder. A different capitalization can explain a missing result.

<details>
<summary>Copy the read-only diagnostic from page 24</summary>

~~~fish
set library "$HOME/.local/share/Steam"
set apps "$library/steamapps"
set game "$apps/common/Sid Meier's Civilization V"
set pfx "$apps/compatdata/8930/pfx"
set userdocs "$pfx/drive_c/users/steamuser/Documents"
set profile "$userdocs/My Games/Sid Meier's Civilization 5"
set dlc "$game/Assets/DLC"; set tips "$profile/Text/VPUI_tips_en_us.xml"
for item in "$game/CivilizationV_DX11.exe" "$profile/config.ini"
    if test -f "$item" -a -s "$item" -a -r "$item"
        echo "Found $item"
    else
        echo "Check $item"
    end
end
set numbered DLC_01 DLC_02 DLC_03 DLC_04 DLC_05 DLC_06 DLC_07
for folder in $numbered DLC_Deluxe Expansion Expansion2
    test -d "$dlc/$folder"; or echo "Missing $folder"
end
for drive in s: z:
    printf '%s ' "$drive"
    readlink -e "$pfx/dosdevices/$drive"; or echo unmapped
end
if test -d "$profile/MODS"
    find -L "$profile/MODS" -mindepth 2 -maxdepth 2 -type f -readable \
        -iname '*.modinfo' -not -empty -print; or echo 'Scan incomplete'
else
    echo "Check $profile/MODS"
end
for ui in VPUI UI_bc1
    test -d "$dlc/$ui"; and echo "Present $ui"; or echo "Absent $ui"
end
set xml "$dlc/Expansion2/Sounds/XML/MinorCivSounds_VoxPopuli.xml"
test -f "$xml" -a -s "$xml" -a -r "$xml"; and echo "Audio XML"; or echo "Check XML"
test -f "$tips" -a -s "$tips" -a -r "$tips"; and echo "Tips"; or echo "Check tips"
set core "$profile/MODS/(1) Community Patch/CvGameCore_Expansion2.dll"
test -f "$core" -a -s "$core" -a -r "$core"; and echo "CP DLL"; or echo "Check DLL"
~~~

</details>

- **Before setup** expect the Windows executable and the active profile’s `config.ini`. Verify all ten DLC directories. A missing MODS folder or DLL is normal at this stage.
- **After regular setup** check the numbered descriptors and `CP DLL`. Both standard and 43-civilization installations place the core in `(1) Community Patch`. The executable, profile configuration, DLL, descriptors and XML files must be readable, nonempty regular files. An empty list can mean there are no matching descriptors. If you see `Scan incomplete`, inspect the preceding error before interpreting any results. An empty tips or audio XML counts as missing. A broken link also fails. A link to a valid file works. A positive result does not establish file integrity or prove which binary Steam loads.
- **Full VP** should have VPUI and the tips file. Check for UI_bc1 only with EUI. Community Patch alone needs neither UI directory.
- **Windows wizard** uses one filename for two [different audio files](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/VPSetupData.iss#L62-L65). The file alone cannot distinguish Community Patch from full VP. A clean Linux launcher installation skips it. In modpack mode, inspect the pack instead.
- **If a drive is unmapped**, compare the actual path with Steam’s Browse window. An unused drive mapping is optional. Retest the save on page 11 after correcting any paths.

| Result after setup | How to interpret it |
|---|---|
| Audio XML or Check XML | Expect a readable audio file after wizard setup. Check XML is normal on a clean launcher install. |
| Tips or Check tips | Full VP needs a readable tips file. Community Patch alone does not. |
| Present or Absent | This reports directory presence only. Compare both UI names with page 10 and inspect their contents. |
| Check DLL | Inspect the core in the numbered Community Patch folder. Confirm the actual profile before reinstalling. |

## Pack notes

| Method | Before you share or join |
|---|---|
| Prebuilt archive | Hash the archive and compare the result with the host’s digest. Use one pack plus its matching UI. Compare the installed scripts in `Assets/Maps` on every PC. |
| Wizard and Modpack Maker | Back up the old `Assets/DLC/VP_MODPACK` before pressing Ctrl+Shift+M. Wait for completion, exit and compare `VP_MODPACK/Mods` with every activated mod except (5). |
| Launcher recipe | Open the recipe in the launcher and build locally. Compare the displayed pack code **and** LuaJIT build. Pick a map every player has. A recipe cannot be installed as a ready-made DLC folder. |

**Pack-specific add-ons.** The maintainer lists a 5.5.1 pack that includes Even More Resources and Supersettler. This establishes the combination in that pack only. Check the exact standalone release against [page 16](vox-populi-linux.pdf#page=16) before using it in a separate campaign.

If Maker missed a mod, preserve `Lua.log`, `ModpackMaker.log` and the incomplete output. Rebuild from the matching versions. The maintainer describes copying missing selections manually. Work in a separate staging copy. Keep the original backup intact and move the verified set together. Historical instructions mention several locations for `InGame.lua`. Avoid removing a same-named file from the base game, a source mod or an unrelated pack. If the paths differ, stop and confirm the recipe with the pack maintainer.

[Pack and map instructions](https://forums.civfanatics.com/threads/voxpopuli-modpacks-can-be-used-to-play-multiplayer-games-last-update-5-5-1.685164/) · [Maker source](https://github.com/VoxPopuliTeam/Vox-Populi/blob/Release-5.5.1/%285%29%20Modpack%20Maker%20for%20VP/ModpackMaker.lua) · [Engine matching](https://github.com/Alpakinator/civ5vp-installer/releases/tag/v2.1.4) · [Map-pack handling](https://github.com/Alpakinator/civ5vp-installer/releases/tag/v2.1.6)

**Proton log location.** With logging enabled on [page 22](vox-populi-linux.pdf#page=22), [Valve’s Proton script](https://github.com/ValveSoftware/Proton/blob/proton_11.0/proton#L1676-L1685) uses the directory named by `PROTON_LOG_DIR` if set. Otherwise it uses the game process’s home directory. A Steam sandbox can have a different home directory from your terminal. Save the log before the next launch and review it for personal data.

## Campaign record

Keep the following details with your backup. Remove account names, private paths and personal information before sharing files.

| Task | Evidence to keep | What it tells you |
| --- | --- | --- |
| Identify a save | Campaign, date, turn, manual save, game build, DLC, language and map | Which game and map to load when testing the backup |
| Reopen the correct profile | Steam package, library, Proton version, launch options, compatibility directory and active profile | Where Steam reads the saves and settings |
| Reproduce the installation | Installer name, version, SHA-256, VP components, civilization limit, interface, add-ons and local edits | Which files and options to restore before testing a copy |
| Rejoin a multiplayer game | Menu route, pack code, archive digest and Lua build | Which differences to resolve with the host before joining |
| Confirm recovery | Backup location and the last save that loaded after a restart | Which copy you can use for a rollback |
| Investigate a failure | Exact steps, expected and actual results, prior-turn save, logs and crash files | How to reproduce the first failure and compare a retest |

## Verify the guide files

Open fish in the [guide folder](#guide-folder-contents) containing these five files. This command uses the SHA-256 values in this README to check the other four files. It reads the files without changing them.

~~~fish
printf '%s\n' \
    '0034ef84780634685cfd8bfc7b3d46f2ff77c2d754dc159468a3d7b4e762d990  vox-populi-linux.pdf' \
    '240e3a70c21c5c02fbf6a4465adba45ad01dc6888c3ac9bb7b61f6694ba869ce  CHANGELOG.md' \
    'f3cdd1edbc3b69cd879750aebde9f03cd5b0a3859eb6c9f1a412fdc1aff555a8  EDITION-COMPARISON.md' \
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

The six VP 5.5.1 descriptors contain 17 dependencies, 23 block entries and one reference. [Page 15](vox-populi-linux.pdf#page=15) summarizes the blocks. Open a component below to compare its dependencies, blocks and references with an installed `.modinfo` file. The version beside each component is its internal version. Check the identifier and the version range together. The 23 entries include repeated IDs. In (4a), both movement variants use the same literal ID containing `link` upstream. Keep both rows. A dependency is required. A reference can affect load order when its target is present.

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
