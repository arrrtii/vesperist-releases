# Vesperist — Releases

![Vesperist — Glass Vespers](assets/glass-vespers.png)

Take a bell keeper through a flooded Gothic parish in this isometric 2.5D horde-survival roguelike. Choose a starting relic, gather silver filings to draft weapons and buffs, ring the bridge bell or work the flood valves under rising pressure, and defeat the stage warden to open the next ward.

Download the latest **Windows (`x86_64`)** and **Linux / SteamOS (`x86_64`)** builds from the **[Releases](https://github.com/arrrtii/vesperist-releases/releases/latest)** page.

---

## Quick Start

### Windows (`x86_64`)
1. Download `vesperist-v0.1.0-windows-x86_64.zip` from [Releases](https://github.com/arrrtii/vesperist-releases/releases/latest).
2. Extract the archive and launch `Vesperist.exe`.

### Linux & SteamOS (`x86_64`)
1. Download `vesperist-v0.1.0-linux-x86_64.tar.gz` from [Releases](https://github.com/arrrtii/vesperist-releases/releases/latest).
2. Extract and run:
   ```sh
   tar -xzf vesperist-v0.1.0-linux-x86_64.tar.gz
   cd vesperist-v0.1.0-linux-x86_64
   ./Vesperist.x86_64
   ```
   *(Executable permissions are pre-set in the archive; if your extractor strips them, run `chmod +x Vesperist.x86_64`.)*
3. **Steam Deck:** Add `Vesperist.x86_64` to Steam as a non-Steam game in Gaming Mode.

### Verify Downloads (SHA-256)
Every release includes a `SHA256SUMS.txt` file:
- **Linux / macOS:** `sha256sum -c SHA256SUMS.txt`
- **Windows (PowerShell):** `Get-FileHash vesperist-v0.1.0-windows-x86_64.zip -Algorithm SHA256`

---

## Controls

| Action | Keyboard | Controller |
|---|---|---|
| Move | WASD or Arrow Keys | Left Stick |
| Interact (Bells & Valves) | E | A |
| Menu Navigation & Select | Arrows, Enter / Space | D-Pad, A |
| Back / Cancel | Escape | B |
| Pause | Escape | Start |
| Performance Overlay | F3 | Click Right Stick (R3) |

---

## Features & Accessibility

- **Two Full Campaign Stages:** *The Drowned Market* (full long route with auction wharf, dye courts, lock decks, alternate ferry path, and Abbey Warden) and *The Floodworks* (twin canal sluices, dual-flank pressure valves, and Floodworks Warden).
- **Two Starting Relics & Nine-Weapon Arsenal:** Handbell or Processional Censer starters with innate modifiers, plus 9 distinct automatic weapons and 6 buffs scaling Levels 1–10.
- **Bell Foundry Meta-Progression:** Permanently upgrade Damage, Max Health, Weapon Slots, and Buff Slots using stage-scaled miniboss and boss bounties.
- **Accessibility:** Independent Music & Effects volume sliders, **Reduced Flash** mode (softens flashes, reduces particles, and stills canal water), shape/text-backed cues, and full gamepad navigation.
- **Safe Local Saves:** Atomic locked saves with automatic backup recovery stored in `%APPDATA%\Godot\app_userdata\Vesperist` (Windows) or `~/.local/share/godot/app_userdata/Vesperist` (Linux).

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
