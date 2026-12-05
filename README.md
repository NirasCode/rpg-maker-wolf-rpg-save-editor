# NirasCode RPG Maker & Wolf RPG Save Editor (v1.4)

Free, **100% client-side** Save Editor for **RPG Maker MZ (`.rmmzsave`)**, **RPG Maker MV (`.rpgsave`)**, **Wolf RPG Editor (`.sav`, extensionless `Save/game` & Pro `Mode 0xFF` ChaCha20)**, and uncompressed JSON save files — with **zero server uploads**.

- 🌐 **Launch Free Online Editor:** [https://nirascode.online/](https://nirascode.online/)
- 🐺 **Open Wolf RPG Mode Directly:** [https://nirascode.online/?engine=wolf](https://nirascode.online/?engine=wolf)
- 💻 **Portable Windows Desktop App (v1.4):** [Download on itch.io](https://nirascode.itch.io/nirascode-rpg-maker-mzmv-save-editor) · [Download on Patreon](https://www.patreon.com/NirasCode)
- 💛 **Updates & Creator Support:** [Patreon](https://www.patreon.com/NirasCode)

---

## Interface Previews

### RPG Maker MZ & MV Studio (`.rmmzsave` / `.rpgsave`)
![NirasCode RPG Maker MZ and MV Save Editor Online Preview](./assets/rmmz-editor-preview.webp)

### Wolf RPG Editor Studio (`.sav`, `Save/game` & Pro ChaCha20)
![NirasCode Wolf RPG Save Editor Online Preview](./assets/wolf-editor-preview.webp)

---

## Guides & Specialized Save Editor Pages

| Page | What It Covers |
| --- | --- |
| **[Online Save Editor](https://nirascode.online/)** | Live dual-engine browser studio for RPG Maker MZ/MV & Wolf RPG |
| **[RMMZSave Editor (`.rmmzsave`)](https://nirascode.online/rmmzsave-editor)** | RPG Maker MZ zlib/pako guide, `/data` metadata & VisuStella MZ support |
| **[RPGSave Editor (`.rpgsave`)](https://nirascode.online/rpgsave-editor)** | RPG Maker MV LZString Base64 guide, `www/save` & Yanfly (YEP) support |
| **[Wolf RPG Save Editor (`.sav` & Pro)](https://nirascode.online/wolf-rpg-save-editor)** | Wolf RPG v2.x–v3.5 (`Modes 0x00/0x02/0x03`), Pro `Mode 0xFF` ChaCha20 + LZ4, `.project` DBs & Smart Scanner |
| **[RPG Save Editor Guide](https://nirascode.online/rpg-save-editor)** | Format compatibility matrix, RPGMaker / RPGM tips & softlock fixes |
| **[Save File Location Guide](https://nirascode.online/rpg-maker-save-file-location)** | Exact save paths on Windows, Steam, AppData, macOS & Linux / Steam Deck |
| **[FAQ & Troubleshooting](https://nirascode.online/faq)** | Folder permissions, `global.*` slots, `BasicData.wolf`, plugin caps & backups |

---

## Key Features

### ⚔️ RPG Maker MZ & MV (`RPGMaker` / `RPGM`)
- Automatic detection & round-trip writing for **zlib/pako (`.rmmzsave`)**, **LZString Base64 (`.rpgsave`)**, mangled streams, and raw JSON.
- Open the full **Game Folder** locally to resolve real names from `Items.json`, `Weapons.json`, `Armors.json`, `Skills.json`, `Classes.json`, `Actors.json`, `MapInfos.json`, `System.json`, and `js/plugins.js`.
- Edit Gold, Character Levels (with automatic EXP & curve sync), HP/MP/TP, stat bonuses, Job Points (`JP`), Searchable Equipment & Map pickers, Item Catalog, typed Variables & Switches filters, Self-Switches, Softlock / Walk-Through-Walls, and Raw JSON.
- Automatic **VisuStella MZ** & **Yanfly Engine Plugins (YEP)** compatibility detection.

### 🐺 Wolf RPG Editor (`WolfRPG`)
- Supports **Wolf RPG v2.x through v3.5+** (`Modes 0x00`, `0x02`, `0x03`) as well as encrypted **Pro `Mode 0xFF` (ChaCha20 + LZ4)** across both `.sav` files and extensionless `Save/game` slots (Shift-JIS & UTF-8).
- 9 dedicated views: Overview, Characters, Inventory, Item Catalog, Variables & Flags (including Common Event Self-Variables), Database Explorer, Location, Smart Scanner, and Raw Data.
- Reads loose `.project` databases (`CDataBase`, `DataBase`, `SysDatabase`) with English translations for common Japanese labels, plus automatic **Save-Embedded DB** fallback for packed `BasicData.wolf` games.

### 🎯 Smart Value Scanner & Privacy
- **Smart Value Scanner:** Cheat-Engine-style multi-step scan & narrow to find unknown Gold, EXP, HP, or variable values in both RPG Maker and Wolf RPG saves.
- **100% Local & Private:** Everything runs strictly inside your browser's RAM — zero file uploads, no account required, and no tracking cookies.

---

## Online Browser Editor vs. Windows Desktop App

| Feature | [Web Editor (`nirascode.online`)](https://nirascode.online/) | Windows Desktop App ([itch.io](https://nirascode.itch.io/nirascode-rpg-maker-mzmv-save-editor) & [Patreon](https://www.patreon.com/NirasCode)) |
| --- | :---: | :---: |
| RPG Maker MZ (`.rmmzsave`) & MV (`.rpgsave`) | ✅ | ✅ |
| Wolf RPG v2.x–v3.5 & Pro `Mode 0xFF` ChaCha20 | ✅ | ✅ |
| Smart Value Scanner & Folder Drag-and-Drop | ✅ | ✅ |
| Works on Windows, macOS & Linux (no install) | ✅ | Windows portable `.exe` |
| Automatic `.bak` backup before every save | Manual / `Save As…` | ✅ Automatic |
| Automatic `BasicData.wolf` archive extraction | Save-Embedded DB fallback | ✅ Automatic |

---

## Bug Reports & Feature Requests

Found a bug, a save file that fails to load, or a game whose database layout isn't auto-detected?

- Open a **[GitHub Issue](https://github.com/NirasCode/rpg-maker-wolf-rpg-save-editor/issues)** right here on this repository, or
- Email **`nira@nirascode.com`** (or message on [Patreon](https://www.patreon.com/NirasCode)).

Please include:
1. Whether you used the **Web Editor** or the **Windows Desktop App**
2. The **engine & file type** (`.rmmzsave`, `.rpgsave`, `.sav`, `Save/game`, Pro ChaCha20, etc.)
3. Your **browser / OS** and a brief description of what happened (plus the game title, if possible)
