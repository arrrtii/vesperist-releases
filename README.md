# Vesperist

**Ring the bell. Cross the canal. Try to outrun what heard you.**

[Download for Windows or Linux](https://github.com/arrrtii/vesperist-releases/releases) · [Screenshots](#five-stages-of-the-flood) · [Controls](#controls) · [Release notes](CHANGELOG.md)

![Silver-blue XP shards light the way past a crowd of mourners beside the Drowned Market bridge.](docs/screenshots/drowned-market.jpg)

You keep the bells of a flooded Gothic parish. Tonight, the dead are following the sound.

Vesperist is an isometric survival roguelike. Your relics attack automatically. You decide where to stand, when to double back for silver filings, and when to pull the bell rope. The great bell opens the bridge and draws the procession to the spot where you rang it.

## Your first crossing

- **Fight with your feet.** The Handbell strikes the nearest enemy on each beat. Step toward a dangerous target to pick it out of the crowd, then slip through the gap. A red lane with teeth marks an incoming charge.
- **Follow the silver.** Collect filings to level up and choose a relic or a buff. Try pairing a ring of orbiting votives with a chain that reaches across the quay. Break a glinting chest for a heal, a magnet, or a few seconds of extra firepower.
- **Keep moving.** Double chevrons mark the way forward. Single chevrons lead to detours. The crowd keeps growing while you linger, and enemies farther along the route yield more experience for the fight.
- **Bring the bounty home.** Defeat the stage warden to open the next map. Even if you fall, you keep the coins earned from minibosses. Spend them at the Bell Foundry to improve your next attempt.

<details>
<summary><strong>See a level-up choice</strong> · More reach, a trail of incense, or a harder hit?</summary>

![The draft offers Resonant Reach, Processional Censer and Tempered Strike at level two.](docs/screenshots/relic-draft.jpg)

</details>

## Five stages of the flood

The Drowned Market is the first of five stages. Beyond the market, each crossing has its own rules.

| [The Floodworks](docs/screenshots/floodworks.jpg) | [The Funeral Exchange](docs/screenshots/funeral-exchange.jpg) |
|:---:|:---:|
| [![Teal water surrounds a pump house as the keeper approaches a valve.](docs/screenshots/floodworks.jpg)](docs/screenshots/floodworks.jpg) | [![A circular rose-glass attack spreads across the Exchange turntable.](docs/screenshots/funeral-exchange.jpg)](docs/screenshots/funeral-exchange.jpg) |
| Work the valves while the dead close in. | Watch the signal lanterns and dodge the warden’s glass rings. |
| **[The Drowned Carillon](docs/screenshots/carillon.jpg)** | **[The Annealer’s Kiln](docs/screenshots/kiln.jpg)** |
| [![Two ruby charge lanes cross between the keeper and the bells.](docs/screenshots/carillon.jpg)](docs/screenshots/carillon.jpg) | [![A golden attack cuts across the furnace-lit approach to a glass bridge.](docs/screenshots/kiln.jpg)](docs/screenshots/kiln.jpg) |
| Find a way out between crossing attacks. | Turn the mirrors in the heat of the foundry. |

*Captured in-engine at 1280 × 800. Encounters were staged for the gallery. The opening shot shows the gameplay HUD, with the HUD hidden in the four stage views. Click a scene for the full image.*

**A different run tomorrow.** Daily Vigil gives everyone the same stage, starting relic and vows for the day. Clear the fourth stage to unlock Long Night, an endless run through increasingly difficult wards.

## Play

Choose the archive for your system on the [releases page](https://github.com/arrrtii/vesperist-releases/releases). Both builds require a 64-bit x86 processor and OpenGL 3.3 graphics. Each release includes `SHA256SUMS.txt` for verifying downloads.

| Platform | Getting started |
|---|---|
| Windows 10 or 11 | Extract the Windows `.zip` and launch `Vesperist.exe`. |
| Linux | Extract the Linux `.tar.gz` and run `./Vesperist.x86_64`. If needed, run `chmod +x Vesperist.x86_64` first. |
| Steam Deck & Linux Handhelds | In Desktop Mode, extract the Linux archive and add `Vesperist.x86_64` to Steam as a non-Steam game. Verified on ROG Ally X (Bazzite); original LCD Steam Deck checks remain in progress. |

### Controls

| Action | Keyboard | Controller |
|---|---|---|
| Move | WASD or arrows | Left stick or D-pad |
| Slip-Step evade | Space or Shift | B or RB |
| Ring a bell, turn a valve or use a shrine | E | A |
| Navigate and select | Arrows, Enter or Space | Left stick or D-pad, A |
| Reroll / banish / pin a draft choice | R / B / L | X / Y / LB (or LT) |
| Switch Foundry tabs | Q / E | LB / RB |
| Go back | Esc | B |
| Pause | Esc | Start |
| Toggle performance overlay | F3 | Right stick click |

**Settings** include HUD scale, reduced flash, controller vibration and separate master, music and effects volumes.

<details>
<summary>Where are my saves?</summary>

- Windows — `%APPDATA%\Godot\app_userdata\Vesperist`
- Linux and SteamOS — `~/.local/share/godot/app_userdata/Vesperist`

Coins, Foundry purchases and unlocked stages carry over. Each attempt starts at level one with a fresh loadout.

</details>

## License & Credits

Created by **Artur (arrrtii)** with Godot. Copyright © 2026 Artur (arrrtii). All rights reserved — official releases are free to download and play for personal use under [LICENSE](LICENSE). See [credits](CREDITS.md) and [third-party notices](GAME_LICENSES.txt).
