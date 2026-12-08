# Vesperist — Releases

![Vesperist — Glass Vespers](assets/glass-vespers.png)

Take a bell keeper through a flooded Gothic parish in this isometric 2.5D horde-survival roguelike. Choose a starting relic, gather silver filings to draft weapons and buffs, ring the bridge bell or work the flood valves under rising pressure, and defeat the stage warden to open the next ward.

Download the latest **Windows (`x86_64`)** and **Linux / SteamOS (`x86_64`)** builds from the **[Releases](https://github.com/arrrtii/vesperist-releases/releases/latest)** page.

---

## Quick Start

### Windows (`x86_64`)
1. Download `vesperist-v0.2.0a-windows-x86_64.zip` from [Releases](https://github.com/arrrtii/vesperist-releases/releases/latest).
2. Extract the archive and launch `Vesperist.exe`.

### Linux & SteamOS (`x86_64`)
1. Download `vesperist-v0.2.0a-linux-x86_64.tar.gz` from [Releases](https://github.com/arrrtii/vesperist-releases/releases/latest).
2. Extract and run:
   ```sh
   tar -xzf vesperist-v0.2.0a-linux-x86_64.tar.gz
   cd vesperist-v0.2.0a-linux-x86_64
   ./Vesperist.x86_64
   ```
   *(Executable permissions are pre-set in the archive; if your extractor strips them, run `chmod +x Vesperist.x86_64`.)*
3. **Steam Deck:** Add `Vesperist.x86_64` to Steam as a non-Steam game in Gaming Mode.

### Verify Downloads (SHA-256)
Every release includes a `SHA256SUMS.txt` file:
- **Linux / macOS:** `sha256sum -c SHA256SUMS.txt`
- **Windows (PowerShell):** `Get-FileHash vesperist-v0.2.0a-windows-x86_64.zip -Algorithm SHA256`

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

- **Two Full Long Route Stages:** *The Drowned Market* (6 tight crossings with Answering Bells, 7 free-draft Relic Caches, an alternate ferry route, and the Abbey Warden) and *The Floodworks* (6 braided twin-conduit bays, dual-flank pressure valves, 8 Relic Caches, and the Floodworks Warden).
- **Four Starting Relics & Nine-Weapon Arsenal:** Start with **Handbell** or **Processional Censer**, unlock **Gate Cleaver** and **Votive Satellites**, and build across 9 weapons with Level 3/6/9 milestones, Level 10 Transfigurations, and Level-1 Relic Resonances.
- **Rare Battlefield Drops:** Collect **Sanctuary Vials** for instant healing, **Lodestone Reliquaries** to pull every silver filing on the map, and **Dawn Carillon** for a 20-second sunburst super-attack.
- **Bell Foundry Meta-Progression:** Permanently upgrade Damage, Max Health, Weapon Slots, and Buff Slots using miniboss and boss bounties.
- **Icon-First UI & Accessibility:** Clean icon-based menus, independent Music & Effects sliders, **Reduced Flash** mode, shape-and-motion cues, and full gamepad navigation.
- **Safe Local Saves:** Stored automatically in `%APPDATA%\Godot\app_userdata\Vesperist` (Windows) or `~/.local/share/godot/app_userdata/Vesperist` (Linux).

## System Requirements

- **OS:** 64-bit Windows 10/11 or 64-bit Linux / SteamOS (`x86_64`)
- **Graphics:** OpenGL 3.3 / GLES3-capable GPU
- **Target Hardware:** Original LCD Steam Deck (1280 × 800) through desktop 1080p+ displays

## Feedback & Bug Reports

Found a bug or have gameplay feedback? Please open an issue using the **[Issue Tracker](https://github.com/arrrtii/vesperist-releases/issues)** and include your game version (shown on the title screen), OS/device, and steps to reproduce.

## License & Credits

- **Vesperist** is licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
- **Godot Engine 4.7.2** and third-party notices are included in [GAME_LICENSES.txt](GAME_LICENSES.txt) and [CREDITS.md](CREDITS.md).
- Release history is tracked in [CHANGELOG.md](CHANGELOG.md).

*(This repository distributes compiled release binaries, release notes, and public issue tracking.)*
