# NirasCode RPG Maker & Wolf RPG Save Editor (v1.6.1)

Free, **100% client-side** Save Editor for **RPG Maker MZ (`.rmmzsave`)**, **RPG Maker MV (`.rpgsave`)**, **RPG Maker VX Ace (`.rvdata2`), VX (`.rvdata`) & XP (`.rxdata`)**, **Wolf RPG Editor (`.sav`, extensionless `Save/game` & Pro `Mode 0xFF` ChaCha20)**, and uncompressed JSON save files — with **zero server uploads**.

- 🌐 **Launch Free Online Editor:** [https://nirascode.online/](https://nirascode.online/) ([Deutsch](https://nirascode.online/de) · [日本語](https://nirascode.online/jp) · [한국어](https://nirascode.online/kr))
- 🟣 **Open RPG Maker VX Ace / VX / XP Mode Directly:** [https://nirascode.online/?engine=rgss](https://nirascode.online/?engine=rgss)
- 🐺 **Open Wolf RPG Mode Directly:** [https://nirascode.online/?engine=wolf](https://nirascode.online/?engine=wolf)
- 💻 **Portable Windows Desktop App (v1.6.1):** [Download on itch.io](https://nirascode.itch.io/nirascode-rpg-maker-mzmv-save-editor) · [Download on Patreon](https://www.patreon.com/NirasCode)
- 💛 **Updates & Creator Support:** [Patreon](https://www.patreon.com/NirasCode)

---

## Interface Previews

### RPG Maker MZ & MV Studio (`.rmmzsave` / `.rpgsave`)
![NirasCode RPG Maker MZ and MV Save Editor Online Preview](./assets/rmmz-editor-preview.webp)

### RPG Maker VX Ace, VX & XP Studio (`.rvdata2`, `.rvdata` & `.rxdata` — Ruby Marshal 4.8)
![NirasCode RPG Maker VX Ace VX XP Save Editor Online Preview](./assets/rgss-editor-preview.png)

### Wolf RPG Editor Studio (`.sav`, `Save/game` & Pro ChaCha20)
![NirasCode Wolf RPG Save Editor Online Preview](./assets/wolf-editor-preview.webp)

---

## Guides & Specialized Save Editor Pages

Available in **English**, **[Deutsch](https://nirascode.online/de)**, **[日本語](https://nirascode.online/jp)**, and **[한국어](https://nirascode.online/kr)**:

| Page | What It Covers |
| --- | --- |
| **[Online Save Editor](https://nirascode.online/)** | Live 3-engine browser studio for RPG Maker MZ/MV, VX Ace/VX/XP & Wolf RPG |
| **[RMMZSave Editor (`.rmmzsave`)](https://nirascode.online/rmmzsave-editor)** | RPG Maker MZ zlib/pako guide, `/data` metadata & VisuStella MZ support |
| **[RPGSave Editor (`.rpgsave`)](https://nirascode.online/rpgsave-editor)** | RPG Maker MV LZString Base64 guide, `www/save` & Yanfly (YEP) support |
| **[RVDATA2 & RXDATA Save Editor (`VX Ace / VX / XP`)](https://nirascode.online/rvdata2-save-editor)** | Lossless Ruby Marshal 4.8 guide for `.rvdata2`, `.rvdata` & `.rxdata`, loose `Data/` DBs & Desktop `Game.rgss3a`/`.rgss2a`/`.rgssad` unpacking |
| **[Wolf RPG Save Editor (`.sav` & Pro)](https://nirascode.online/wolf-rpg-save-editor)** | Wolf RPG v2.x–v3.5 (`Modes 0x00/0x02/0x03`), Pro `Mode 0xFF` ChaCha20 + LZ4, `.project` DBs & Smart Scanner |
| **[RPG Save Editor Guide](https://nirascode.online/rpg-save-editor)** | Format compatibility matrix, RPGMaker / RPGM tips & softlock fixes |
| **[Save File Location Guide](https://nirascode.online/rpg-maker-save-file-location)** | Exact save paths on Windows, Steam, AppData, macOS & Linux / Steam Deck |
| **[FAQ & Troubleshooting](https://nirascode.online/faq)** | Folder permissions, `global.*` slots, `BasicData.wolf`, `Game.rgss3a`, plugin caps & backups |

---

## Key Features

### ⚔️ RPG Maker MZ & MV (`RPGMaker` / `RPGM`)
- Automatic detection & round-trip writing for **zlib/pako (`.rmmzsave`)**, **LZString Base64 (`.rpgsave`)**, mangled streams, and raw JSON.
- Open the full **Game Folder** locally to resolve real names from `Items.json`, `Weapons.json`, `Armors.json`, `Skills.json`, `Classes.json`, `Actors.json`, `MapInfos.json`, `System.json`, and `js/plugins.js`.
- Edit Gold, Active Party Manager, Full Heal Party, Character Levels (with automatic EXP & curve sync), HP/MP/TP, stat bonuses, Job Points (`JP`), Searchable Skill/Equipment/Map pickers, Item Catalog, pinned Variables & Switches, Self-Switches, Softlock / Walk-Through-Walls, Compare 2 Saves, and Raw JSON Export/Import.
- Automatic **VisuStella MZ** & **Yanfly Engine Plugins (YEP)** compatibility detection.

### 🟣 RPG Maker VX Ace, VX & XP (`.rvdata2`, `.rvdata` & `.rxdata`)
- Pure-JS **lossless Ruby Marshal 4.8** codec supporting **RPG Maker VX Ace (`.rvdata2`)**, **RPG Maker VX (`.rvdata`)**, and **RPG Maker XP (`.rxdata`)** — preserving custom Ruby classes, circular object graphs, `Table`/`Color`/`Tone` structs, and modded script objects byte-for-byte.
- Full 11-view editing suite: Overview & Party Manager, Characters (Level, EXP, HP/MP/SP, Equipment, Skills, `param_plus`), Inventory, Item Catalog, Variables, Switches, Self Switches, Location, Smart Value Scanner, Compare 2 Saves, and Raw Data JSON Export.
- Automatically resolves real item, weapon, armor, skill, map, variable, and switch names from loose `Data/*.rvdata2` / `.rvdata` / `.rxdata` files in both Web & Desktop, while the **Desktop App** also extracts labels straight from encrypted **`Game.rgss3a` / `Game.rgss2a` / `Game.rgssad`** archives and external **`Text/` & `Data/Effects/`** localization files (e.g. *LonaRPG*).

### 🐺 Wolf RPG Editor (`WolfRPG`)
- Supports **Wolf RPG v2.x through v3.5+** (`Modes 0x00`, `0x02`, `0x03`) as well as encrypted **Pro `Mode 0xFF` (ChaCha20 + LZ4)** across both `.sav` files and extensionless `Save/game` slots (Shift-JIS & UTF-8).
- 10 dedicated views: Overview, Characters, Inventory, Item Catalog, Variables & Flags (including Common Event Self-Variables), Database Explorer, Location, Smart Scanner, Compare 2 Saves, and Raw Data.
- Reads loose `.project` databases (`CDataBase`, `DataBase`, `SysDatabase`) with English translations for common Japanese labels, plus automatic **Save-Embedded DB** fallback for packed `BasicData.wolf` games.

### 🛡️ Workflow, Safety, Smart Scanner & Privacy
- **Undo / Redo & Change Review:** Full Undo/Redo history (`Ctrl+Z` / `Ctrl+Y`), pre-save Change Review diff modal, one-click **Original `.orig.bak` backup**, and instant **Revert**.
- **Compare 2 Saves:** Diff any two save slots side by side across RPG Maker MZ/MV, VX Ace/VX/XP, and Wolf RPG with one-click `← Copy B`.
- **Smart Value Scanner:** Cheat-Engine-style multi-step scan & narrow to find unknown Gold, EXP, HP, or custom modded stats across all supported engines.
- **Multilingual UI (`EN / DE / 日本語 / 한국어`):** Full interface and documentation available in English, German, Japanese, and Korean.
- **100% Local & Private:** Everything runs strictly inside your browser's RAM — zero file uploads, no account required, and no tracking cookies.

---

## Online Browser Editor vs. Windows Desktop App (v1.6.1)

| Feature | [Web Editor (`nirascode.online`)](https://nirascode.online/) | Windows Desktop App ([itch.io](https://nirascode.itch.io/nirascode-rpg-maker-mzmv-save-editor) & [Patreon](https://www.patreon.com/NirasCode)) |
| --- | :---: | :---: |
| RPG Maker MZ (`.rmmzsave`) & MV (`.rpgsave`) | ✅ | ✅ |
| RPG Maker VX Ace (`.rvdata2`), VX (`.rvdata`) & XP (`.rxdata`) | ✅ | ✅ |
| Wolf RPG v2.x–v3.5 & Pro `Mode 0xFF` ChaCha20 | ✅ | ✅ |
| Undo/Redo, Change Review, Compare 2 Saves & Smart Scanner | ✅ | ✅ |
| Works on Windows, macOS & Linux (no install) | ✅ | Windows portable `.exe` |
| Atomic saves, protected `.orig.bak` & rolling pre-save `.bak` snapshots | One-click `Original .bak` | ✅ Automatic |
| Automatic `BasicData.wolf` archive extraction | Save-Embedded DB fallback | ✅ Automatic |
| Automatic `Game.rgss3a`/`.rgss2a`/`.rgssad` & external `Text/` mod localization | Loose `Data/` + `#IDs` & Scanner | ✅ Automatic |

---

## Bug Reports & Feature Requests

Found a bug, a save file that fails to load, or a game whose database layout isn't auto-detected?

- Open a **[GitHub Issue](https://github.com/NirasCode/rpg-maker-wolf-rpg-save-editor/issues)** right here on this repository, or
- Email **`nira@nirascode.com`** (or message on [Patreon](https://www.patreon.com/NirasCode)).

Please include:
1. Whether you used the **Web Editor** or the **Windows Desktop App**
2. The **engine & file type** (`.rmmzsave`, `.rpgsave`, `.rvdata2`, `.rvdata`, `.rxdata`, `.sav`, `Save/game`, Pro ChaCha20, etc.)
3. Your **browser / OS** and a brief description of what happened (plus the game title, if possible)
