# Edition comparison for 12 December 2026

See [the 26-page edition map](audit/Revision-12.3.0.csv), [the four-page review](audit/Review.pdf), [page crosswalk](audit/Edition-crosswalk.csv) and [47-file inventory](audit/Historical-PDFs.csv). The available history contains 46 distinct earlier files plus the supplied illustrated guide. All 44 original file records matched their digests, lengths in pages and numbered figure counts.

The remainder of this document is the comparison from 6 December. Its “Illustrated” page numbers refer to the supplied 18-page PDF. Use the crosswalk for the new edition.

---

# How the illustrated edition compares

The 18-page edition brings back the navy-and-gold cover, Poppins headings and Carlito body text from Ryan Musante’s illustrated guide. The directory tree, setup choices, loading routes and package-version plot have been redrawn with text explanations. On page 12 the two loading routes show both where the files belong and which menu starts the game.

The comparison covered 36 distinct PDFs in the author’s public history, from revision 8.0 through 12.3.0, plus the separately archived 12.0–12.2, Compact and Essential editions. The 17-page 11.11.0 used six figures. The 26-page 12.3.0 used nine workflow panels. Compact and Essential were separate condensations of 12.3.0. The 12-page Compact edition kept the checks and tables and became the basis for this illustrated edition. The five-page Essential guide, revision 13.0.0, devoted its first three pages to installation and its last two to maintenance and diagnostics. [Public PDF history at revision 12.3.0](https://github.com/ryanmusante/vox-populi-linux-guide/commits/230dcd5bbde11d6e4ee90b6f2bf665cda00ea124/vox-populi-cachyos.pdf)

The audit identified 44 distinct PDF files by SHA-256. The original 12.0 HTML supplied the cover’s hex artwork. The changelog records the changes in both condensed editions. [Release notes](CHANGELOG.md) · [Audited PDF files](#audited-pdf-files)

## Where to find a procedure

Numbers are PDF pages. Figure numbers identify the originals in revision 11.11.0.

| Task | Earlier print editions | Compact | Essential 13.0.0 | Illustrated |
|---|---|---:|---:|---:|
| Choose a release, protect saves and prepare Steam | 10.9.3 p. 3, 11.11.0 fig. 1 p. 3, 12.3.0 pp. 4, 7–9 | 1–3 | 1–2 | 2–4 |
| Find the active profile and real game folder | 8.0 p. 2, 11.11.0 fig. 2 p. 4, 12.3.0 pp. 4–6 | 3–4 | 1–2 | 5, 7 |
| Check distribution packaging | 9.0.6 pp. 3–4, 11.11.0 fig. 3 p. 5, 12.3.0 pp. 6–7 | 3, 9 | 1, 5 | 6 |
| Select components, verify placement and reload a save | 8.0 p. 5, 10.9.3 p. 7, 11.11.0 fig. 4 p. 8, 12.3.0 pp. 9–11 | 4–5 | 2–3 | 7–9 |
| Adjust settings, add a mod or edit Community Patch options | 8.0 p. 6, 9.0.6 p. 10, 10.9.3 pp. 9–12, 12.3.0 pp. 12–16 | 6 | 3–4 | 10–11 |
| Start multiplayer or return to menu-based play | 9.0.6 p. 11, 11.11.0 fig. 6 p. 13, 12.3.0 pp. 17–18 | 7 | 4 | 12 |
| Update, remove or recover a campaign | 10.9.3 p. 15, 11.11.0 p. 15, 12.3.0 pp. 18–20 | 8 | 4 | 13 |
| Diagnose a failure and capture a report | 9.0.6 pp. 12–14, 11.11.0 fig. 5 p. 10, 12.3.0 pp. 20–23 | 9–10 | 5 | 14–16 |
| Check paths in fish and record the working setup | 8.0 pp. 11–12, 10.9.3 p. 19, 12.3.0 pp. 23–26 | 11–12 | 5 | 17–18 |

## Reading the figures

**Package versions, page 6 [high].** The original chart first appears in the public history at 11.2.5, page 4. The redraw uses the four version labels from 11.11.0, page 5, including Fedora 44 at 1.14.0. The original Debian and Steam Deck rows recorded installation routes without version numbers. The 1.12.0 reference marks a Steam database-format fix from 2024. The later 1.15.1 and 1.15.2 release notes document fixes for Steam’s V42 database in November 2026. Check the version your package manager offers when installing. [Original plotted series](https://raw.githubusercontent.com/ryanmusante/vox-populi-linux-guide/58fe7ea51d996448b2c9b389d4126a8f0fbc54f7/vox-populi-cachyos.pdf#page=5) · [Maintainer’s explanation](https://github.com/Matoking/protontricks/issues/351) · [November changelog](https://github.com/Matoking/protontricks/blob/d55f5570fb9a6465a1e8e1d5dd1a6220cbacf976/CHANGELOG.md)

**Address space and crash evidence, pages 10 and 15–16.** Revision 11.11.0 sorted crashes into four stages. The new triage figure asks what happened and what evidence can still be collected, including a startup log, a save before a repeatable failure or files from the players in a desync. The memory comparison is a new graphic based on a single turn-282 community case described in that edition’s prose. The new bars show free virtual address space in that one save. The original tester ran Proton 11.0 on an AMD/NVIDIA laptop. The result was not independently reproduced for this edition. The reporting instructions use the project’s documented logging settings and distinguish the game’s own logs from a Proton launch log. [Original tester’s report](https://forums.civfanatics.com/threads/preventing-civ-5-crashes-on-linux-via-steam-launch-options.705335/) · [Earlier crash discussion](https://raw.githubusercontent.com/ryanmusante/vox-populi-linux-guide/58fe7ea51d996448b2c9b389d4126a8f0fbc54f7/vox-populi-cachyos.pdf#page=10) · [Project logging instructions](https://github.com/VoxPopuliTeam/Vox-Populi/blob/b0bce8c2f23c865cf5b0779986654366c88cef62/DEVELOPMENT.md#to-enable-logging-for-bug-reports) · [Valve’s Proton FAQ](https://github.com/ValveSoftware/Proton/wiki/Proton-FAQ)

The historical guide and its figures are by Ryan Musante, copyright 2026. The original MIT license accompanies this edition. [Revision 8.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/4187bba78393f2c01c66f205013ea43dc4847f3b/vox-populi-cachyos.pdf) · [9.0.6](https://github.com/ryanmusante/vox-populi-linux-guide/blob/b493d57258fb3773295aea12ec67b3389f98cb72/vox-populi-cachyos.pdf) · [10.9.3](https://github.com/ryanmusante/vox-populi-linux-guide/blob/66992447b3190a53bb2116f2a6f46e8888ecfbac/vox-populi-cachyos.pdf) · [12.3.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/230dcd5bbde11d6e4ee90b6f2bf665cda00ea124/vox-populi-cachyos.pdf) · [Original MIT license](https://github.com/ryanmusante/vox-populi-linux-guide/blob/230dcd5bbde11d6e4ee90b6f2bf665cda00ea124/LICENSE)

## Audited PDF files

The table counts numbered figures as they appear in each original PDF. Each linked edition opens its recorded public revision. Each distinct archived export has its own row.

<details>
<summary>Show all 44 PDFs and their SHA-256 checksums</summary>

| Edition or export | Pages | Numbered figures | PDF SHA-256 |
|---|---:|---:|---|
| [12.3.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/230dcd5bbde11d6e4ee90b6f2bf665cda00ea124/vox-populi-cachyos.pdf) | 26 | 9 | `d618463c7ce9897a109cb97de9ccecf3d4cd24ae7f5fa2e841a68f33c1889164` |
| [11.11.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/58fe7ea51d996448b2c9b389d4126a8f0fbc54f7/vox-populi-cachyos.pdf) | 17 | 6 | `a2f326d516a117a03430b564afa6db4f7e28cb818aa87e7de4490d36854998ff` |
| [11.10.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/966b298b24f5f04c1a4194d9c9cd1a9db9f730a7/vox-populi-cachyos.pdf) | 14 | 6 | `fb7b566b3522ebd79b2b98ed00ba8c093092e8f02a1f36064a636259f5a779ad` |
| [11.9.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/d2b1a88f099271dce7befae20ca7be9834e796ab/vox-populi-cachyos.pdf) | 14 | 6 | `153db8af793ed87c55d722cdbb4d40e7460182eb8c9669c20dd366a0ba456259` |
| [11.8.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/c839fd822209b0c37a6062954ab2974b80a3ae29/vox-populi-cachyos.pdf) | 14 | 6 | `19da2979980078234be69cb29749bfc562470181fdfdd41dc4f0b396f4296bda` |
| [11.8.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/3e77cd74eecac15bbd8f220ebe886537ac2f26cd/vox-populi-cachyos.pdf) | 14 | 6 | `fc865644da14b09babfda48c4d0c2edd5253eea9eae068165a759a8ec95991d7` |
| [11.7.2](https://github.com/ryanmusante/vox-populi-linux-guide/blob/a7adba0d131d1e1f55190f71a42eb7bc409f37bf/vox-populi-cachyos.pdf) | 14 | 6 | `3975089478b0d3f9f52b1f783f62f4679d25df0ffbb0a399260041a13acd1200` |
| [11.7.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/65fe32e332e32605ced9f3e1930c86318b4d980c/vox-populi-cachyos.pdf) | 14 | 6 | `8da4fd73c7b2e76a8aca5bc7ee1aaec7c94f93665df357b5c48d5eabeb6c955a` |
| [11.6.2](https://github.com/ryanmusante/vox-populi-linux-guide/blob/e4d4462fc7afedb56f918658593ed4e696a50630/vox-populi-cachyos.pdf) | 14 | 6 | `2219415d3f67bfc01c8c28fe8204cc2ff4a7cc8c2b638aba628bc6e71239204f` |
| [11.6.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/9dcaacc71cb40884979faf6bc1fcf2c785db4515/vox-populi-cachyos.pdf) | 14 | 6 | `bf4f0f3c022fde1b14e6455457447a20c99e09cc2b82b6185909a6a10567fd7f` |
| [11.4.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/0a9fc0aa05f080670d7ef2b2840bacb303c32299/vox-populi-cachyos.pdf) | 13 | 5 | `51a3941224a81623b925e2d4ecb9eb5826bcdbf4208f033edca0846398f9b168` |
| [11.3.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/7984917687575afb63238c75af18bc41fe31247e/vox-populi-cachyos.pdf) | 14 | 5 | `4cb038cfa13bccc65d06ae4034fa5f70e43e2b78b2cc18b9a90bb70ec6ef1836` |
| [11.2.5](https://github.com/ryanmusante/vox-populi-linux-guide/blob/5ae65478aba57b88ab9cff0e2dad1319ab08a8c8/vox-populi-cachyos.pdf) | 15 | 5 | `bc79d1529e5a699f91ea4d53f3a242895b3a7132ddce21ac053ef69a0d6b95fd` |
| [11.0.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/d4adc52308d59acb74ca9c851e5c85afe4404208/vox-populi-cachyos.pdf) | 17 | 0 | `75ddae5e904545c1f942121dc80a4fc1dd5a3db1c2b15b78acb828984ffd14cd` |
| [10.9.3](https://github.com/ryanmusante/vox-populi-linux-guide/blob/66992447b3190a53bb2116f2a6f46e8888ecfbac/vox-populi-cachyos.pdf) | 22 | 0 | `43651d1cf53da887e27c7597b55abd565092b0ff95b5c6af9b6c6f2cca2bedca` |
| [10.9.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/bc35699cf61631bac3dbd5723ad00a6963d426a5/vox-populi-cachyos.pdf) | 20 | 0 | `27264bace43d59e2fdf4f651012fb9d1f22f325288fdfe2744b819f1de996ffc` |
| [10.8.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/e785d7dc07e7b1c1198e30440a7cf8ec23cd9255/vox-populi-cachyos.pdf) | 20 | 0 | `a37b403930a1d208b6dd33867ba14efba32d4c2556542fab272b26042452df58` |
| [10.7.2](https://github.com/ryanmusante/vox-populi-linux-guide/blob/11e6a962e5147ce6538045d0fc0bb7b01565eff2/vox-populi-cachyos.pdf) | 20 | 0 | `74c157e2f36290339b710cdf545bdc28bbf9719371d71f2f3eb4eba20ab9df00` |
| [10.7.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/3c22a7c63426e12d022a64f9cb680f034861f3c0/vox-populi-cachyos.pdf) | 20 | 0 | `0fd921245e416054443c716dd057791126fa120ac4a56d7814388eb26ac16378` |
| [10.7.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/7f0c7671a03d286494aa3596c10c1fc494614e5f/vox-populi-cachyos.pdf) | 19 | 0 | `e9bd05282a4d4a54de277c9afcf790a12ea21aecf3f113b4db8dd037f28b4141` |
| [10.6.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/ae15312eea5b1a2b7a2978d4fee4abf641755e40/vox-populi-cachyos.pdf) | 19 | 0 | `6d078059a13d6f2cb6b96437034ca473c9f8ba1a65830bf2684d149e9315c200` |
| [10.5.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/a0f27559cc4530f0615e68f0f4090e80d80283aa/vox-populi-cachyos.pdf) | 17 | 0 | `67cc87684d21d37a40b0d209c56f091baa11beee9a2753b68e90986afd2fa155` |
| [10.5.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/eb7d978db7185638acc5298944c416b17bfcdf6c/vox-populi-cachyos.pdf) | 17 | 0 | `5325446e50057fe702e703cf8c4027d4e3d46f875a459571f9bbde3f8a8b3e09` |
| [10.4.2](https://github.com/ryanmusante/vox-populi-linux-guide/blob/376e67e57a221405cb54fc336fa6978febaa0774/vox-populi-cachyos.pdf) | 16 | 0 | `34225e793d3d9aff439363e7be1df702d04d61c8991f3109ce5eba011739cbf3` |
| [10.4.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/9529ab5c9482fe922b11def6fa076c2cb62fbf5b/vox-populi-cachyos.pdf) | 16 | 0 | `2ab0a0345d7ba33a042225e8202c21f6d6a3fbb54501816f0787b54d14af9e84` |
| [10.4.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/1d79531de6b387d2995636345c190cd661f6c0b1/vox-populi-cachyos.pdf) | 16 | 0 | `25b0c2d733cc3a12c94df7fd4535c182555254d52508366e275d226c221862ca` |
| [10.3.3](https://github.com/ryanmusante/vox-populi-linux-guide/blob/d54b888a455160baf0a47a4865f554480898f136/vox-populi-cachyos.pdf) | 16 | 0 | `53df685a8ada92f57125080b02c90f5264e81562f0b4f3ca8c38f8e43c97de76` |
| [10.3.2](https://github.com/ryanmusante/vox-populi-linux-guide/blob/75c80052dac4344b3b69cb896f76a000a608d0a6/vox-populi-cachyos.pdf) | 16 | 0 | `95599b77dc3f052d19fbbd392e77d5bcb4ee2a3953779c1ad5b06e7559290c49` |
| [10.3.1](https://github.com/ryanmusante/vox-populi-linux-guide/blob/ae238a3adeb1c155c4999c7dd0684876a44b5660/vox-populi-cachyos.pdf) | 16 | 0 | `31cfa489a4bed4fa71abb7bb57f11a884d070d053daf49aa0b1b9c0343b90079` |
| [10.2.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/327c80cfd0cafa6bac0e7e38fd63266779cac663/vox-populi-cachyos.pdf) | 15 | 0 | `2d6155736ffb69c7f6ab3a0dd68935953e83cb858e97de5f35780f0be270dea9` |
| [10.0.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/5a80fd3a095cf11273ceaf4138096a4db3c1610d/vox-populi-cachyos.pdf) | 14 | 0 | `3205f4244be380cc8e2b043e9c2bf2535590d7d2219326fbf932d5e5cf170bdd` |
| [9.0.6](https://github.com/ryanmusante/vox-populi-linux-guide/blob/b493d57258fb3773295aea12ec67b3389f98cb72/vox-populi-cachyos.pdf) | 17 | 0 | `bf05a837eb2980dff77a819db052635727021e974a8ae9af59d2c9489ac7bf8d` |
| [9.0.5](https://github.com/ryanmusante/vox-populi-linux-guide/blob/95d15a568d571eb3d489cc9dae458299a24d92cf/vox-populi-cachyos.pdf) | 17 | 0 | `56994b0f560d42f268d8c3bb41da4070dd695802f875d84653b78918b59ef6c9` |
| [9.0.3](https://github.com/ryanmusante/vox-populi-linux-guide/blob/479bf89ad2fcaf3a641e9db82f5547dcd0a9ab40/vox-populi-cachyos.pdf) | 18 | 0 | `b8331e935a4f28f4b6771d56bb00141d3715bc92d67af3a3b4b79e231d17698c` |
| [9.0.2](https://github.com/ryanmusante/vox-populi-linux-guide/blob/1aeec1131be215a3c17c5b8341232806de45f8d2/vox-populi-cachyos.pdf) | 17 | 0 | `ac0d86808976d5ec5d5a33d028471bca01cb8a73472c23c40039d3b9cf301c36` |
| [8.0](https://github.com/ryanmusante/vox-populi-linux-guide/blob/4187bba78393f2c01c66f205013ea43dc4847f3b/vox-populi-cachyos.pdf) | 14 | 0 | `afa2bd8e0660875e6af3c34a96ecefd7bba3137df19f1d2ef9d1ded5c5247c79` |
| 12.0.0 · standalone PDF | 24 | 9 | `22d740a52738f918826488d40416f96a7f1940f845a7f1647962b05ae2630133` |
| 12.1.0 · standalone PDF | 25 | 9 | `5f2dd601605fc4f8f777eef16fd6797b501778046e34c7bc63dace7672b252fd` |
| 12.2.0 · standalone PDF | 26 | 9 | `5d403d4e394695e4e8707735f9d737ba4ee751a5ef34d588753948ae763fd52b` |
| 13.0.0 Essential · PDF and ZIP | 5 | 0 | `04fd8b483665c4a7a193598df6d3422f136a4d010c5ec297ca55943fb37478b6` |
| 12.0.0 · ZIP export | 24 | 9 | `8f2ba1810adb009cf5138dd66ce52368462ea0e57773873c81b9a9ff6b7f9b7c` |
| 12.1.0 · ZIP export | 25 | 9 | `37e1b8da17c839a9bd5a912b429ac94b44d02a6167a7234769609834fdaa5503` |
| 12.2.0 · ZIP export | 26 | 9 | `890a0f77b9fe7fd1ffbbba6e7b6c8fe153daaeed935e02e1d91173e244f55adf` |
| Compact · ZIP export | 12 | 0 | `871e6e445b9763f4f0fded04b1bdf6c9e915e5586bc1bdfcde82f61d25080ce4` |

</details>
