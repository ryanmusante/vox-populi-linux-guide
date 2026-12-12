# Vox Populi on CachyOS

[Open the guide](Vox-Populi-on-CachyOS.pdf) · [Read the audit](audit/Review.pdf) · [Compare editions](EDITION-COMPARISON.md) · [Changes](CHANGELOG.md)

**Ryan Musante · 12 December 2026 · 25 US Letter pages**  

For a new single-player campaign, follow pages 3 through 11 and finish by reloading a test save. The worked example uses [Vox Populi 5.5.1](https://github.com/VoxPopuliTeam/Vox-Populi/releases/tag/Release-5.5.1) on Steam’s Windows build of Civilization V through Proton. For an existing save, check [the project’s version notes](https://forums.civfanatics.com/threads/new-stable-version-%E2%80%93-5-5-1-december-8-2026.705505/) before changing the installation.

| Task | Pages |
|---|---|
| Check the Windows installer and prepare Steam on your distribution | 3–4 |
| Back up, check DLC, find both paths and configure Protontricks | 5–8 |
| Install, inspect both destinations and reload a test save | 9–11 |
| Adjust settings and recover an off-screen window | 12–13 |
| Review [component IDs and conflicts](audit/Component-rules.csv) and add-on releases | 14–16 |
| Install a shared pack or switch back to solo play | 17 |
| Update, roll back or remove the installation | 18–19 |
| Diagnose a crash, collect logs or use the alternative launcher | 20–23 |
| Inspect local paths, use a custom prefix and look up terms | 24–25 |

## Verify the package

From the extracted package root, run the command below in fish. The manifest covers every other file. Each line should end with OK.

~~~fish
sha256sum --check SHA256SUMS
~~~

The packaged PDF has SHA-256 `da645ae711bb773561a3465e1184691464ef1f12401f7a77e3581355910c75a1`.

## Optional working files

- [Revision 12.3.0 comparison](audit/Revision-12.3.0.csv) maps all 26 earlier pages by subject and explains each change.
- [Read-only check](inspect-civ5.fish) contains the exact diagnostic printed on page 24. Review the paths before use. Edit a working copy if you need to change its settings.
- [Editorial and technical review](audit/Review.pdf) describes the comparison, editorial decisions and test boundaries.
- [Audit file index](audit/INDEX.md) explains the evidence tables.
- [Editable HTML](source/guide.html) contains print styling and all vector art. [Build instructions](source/README.md) describe the PDF export.

## Credits

The [MIT license](LICENSE) covers Ryan Musante’s guide. The [typeface notices](FONT-NOTICES.md) cover the embedded fonts. Names of games, projects and tools identify their owners. This independent guide does not imply endorsement.
