# Vesperist â€” Releases

![Vesperist â€” Glass Vespers](assets/glass-vespers.png)

Take a bell keeper through a flooded Gothic parish in this isometric 2.5D horde-survival roguelike. Choose a starting relic, gather silver filings to draft weapons and buffs, ring the bridge bell or work the flood valves under rising pressure, and defeat the stage warden to open the next ward.

Download the latest **Windows (`x86_64`)** and **Linux / SteamOS (`x86_64`)** builds from the **[Releases](https://github.com/arrrtii/vesperist-releases/releases/latest)** page.

---

## Quick Start

### Windows (`x86_64`)
1. Download `vesperist-v0.4.0-windows-x86_64.zip` from [Releases](https://github.com/arrrtii/vesperist-releases/releases/latest).
2. Extract the archive and launch `Vesperist.exe`.

### Linux & SteamOS (`x86_64`)
1. Download `vesperist-v0.4.0-linux-x86_64.tar.gz` from [Releases](https://github.com/arrrtii/vesperist-releases/releases/latest).
2. Extract and run:
   ```sh
   tar -xzf vesperist-v0.4.0-linux-x86_64.tar.gz
   cd vesperist-v0.4.0-linux-x86_64
   ./Vesperist.x86_64
   ```
   *(Executable permissions are pre-set in the archive; if your extractor strips them, run `chmod +x Vesperist.x86_64`.)*
3. **Steam Deck:** Add `Vesperist.x86_64` to Steam as a non-Steam game in Gaming Mode.

### Verify Downloads (SHA-256)
Every release includes a `SHA256SUMS.txt` file:
- **Linux / macOS:** `sha256sum -c SHA256SUMS.txt`
- **Windows (PowerShell):** `Get-FileHash vesperist-v0.4.0-windows-x86_64.zip -Algorithm SHA256`

---

## Controls

| Action | Keyboard | Controller |
|---|---|---|
| Move | WASD or Arrow Keys | Left Stick or D-Pad |
| Interact (Bells, Valves & Landmarks) | E | A |
| Menu Navigation & Select | Arrows, Enter / Space | Left Stick or D-Pad, A |
| Back / Cancel | Escape | B |
| Pause | Escape | Start |
| Performance Overlay | F3 | Click Right Stick (R3) |

---

## Features & Accessibility

- **Three Full Long Route Stages:** *The Drowned Market*, *The Floodworks*, and *The Funeral Exchange*, each with Answering Bells, Relic Caches, interactive landmarks, shrines, and multi-phase stage Wardens.
- **Five Starting Relics, Twelve Weapons & Relic Evolution:** Unlock **Gate Cleaver**, **Votive Satellites**, and **Vesper Lantern**, pair **16 Level-1 Relic Resonances**, and fuse any two Level 10 weapons into **12 Signature Evolved Relics** (freeing a weapon slot).
- **Rare Battlefield Drops:** Collect **Sanctuary Vials** for instant healing, **Lodestone Reliquaries** to pull every silver filing on the map, and **Dawn Carillon** for a 20-second sunburst super-attack.
- **Bell Foundry, Parish Deeds & Vigil Tiers I–VI:** Permanently upgrade 14 Foundry stats (up to Ranks 6–8), complete Parish Deeds, and toggle up to 6 modular **Vigil Vows** for +20% bonus coins per Vow.
- **Icon-First UI & Accessibility:** Clean icon-based menus, independent Music & Effects sliders, **Reduced Flash** mode, shape-and-motion cues, and full gamepad navigation.
- **Safe Local Saves:** Stored automatically in `%APPDATA%\Godot\app_userdata\Vesperist` (Windows) or `~/.local/share/godot/app_userdata/Vesperist` (Linux).

## System Requirements

- **OS:** 64-bit Windows 10/11 or 64-bit Linux / SteamOS (`x86_64`)
- **Graphics:** OpenGL 3.3 / GLES3-capable GPU
- **Target Hardware:** Original LCD Steam Deck (1280 Ã— 800) through desktop 1080p+ displays

## Feedback & Bug Reports

Found a bug or have gameplay feedback? Please open an issue using the **[Issue Tracker](https://github.com/arrrtii/vesperist-releases/issues)** and include your game version (shown on the title screen), OS/device, and steps to reproduce.

## License & Credits

- **Vesperist** is licensed under the **GNU General Public License v3.0** â€” see [LICENSE](LICENSE).
- **Godot Engine 4.7.2** and third-party notices are included in [GAME_LICENSES.txt](GAME_LICENSES.txt) and [CREDITS.md](CREDITS.md).
- Release history is tracked in [CHANGELOG.md](CHANGELOG.md).

*(This repository distributes compiled release binaries, release notes, and public issue tracking.)*
