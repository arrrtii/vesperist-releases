# Changelog

All notable changes to **Vesperist** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0a] - 2026-12-08 — Hotfix

### Fixed
- **Rare Drops Stopping Mid-Run:** Fixed an issue where Sanctuary Vials, Lodestone Reliquaries, and Dawn Carillons stopped dropping once several uncollected drops were left behind earlier in a run.
- **Late-Run Frame Drops From XP Shards:** Nearby silver filings now merge into brighter cyan and gold crystal clusters (preserving all XP) and render smoothly even when hundreds of enemies fall in one area.

## [0.2.0] - 2026-12-08 — "The Tactile Parish"

A major update bringing punchier combat, deeper buildcraft, rare battlefield drops, a reinvented Stage 1, a full Long Route for Stage 2, and a cleaner icon-first interface. Existing saves carry over automatically.

### New Content
- **Reinvented Stage 1 (*The Drowned Market*):** Tighter, faster-paced 6-crossing route with two canal-spanning Answering Bells to lure packs and 7 Relic Caches that each reward a free 3-choice upgrade draft and full heal.
- **Full Stage 2 Long Route (*The Floodworks*):** Six braided twin-conduit bays linking Intake Sluice, Turbine Gallery, Surge Basin, and Pump Hall, featuring Answering Bells, 8 Relic Caches, shifting route forks, and the Great Pressure Organ.
- **Two Unlockable Starting Relics:** Unlock **Gate Cleaver** (clear Stage 1) and **Votive Satellites** (clear Stage 2 or defeat 5 Chain Sextons) to start runs with new weapons alongside Handbell and Processional Censer.
- **Rare Monster Drops & Dawn Carillon:** Defeated enemies can now drop three rare pickups:
  - **Sanctuary Vial:** Restores a large chunk of health.
  - **Lodestone Reliquary:** Pulls every silver filing across the entire map straight to you.
  - **Dawn Carillon:** Triggers a 20-second sunburst super-attack that fires piercing lances and rose-ring shockwaves, tracked by a live countdown on the HUD.
- **Weapon Milestones & Level 10 Transfigurations:** Every weapon unlocks distinct upgrades at Levels 3, 6, and 9, culminating in a powerful Level 10 Transfiguration (*Grand Carillon*, *Sanctum Thurible*, *Twin Anchor Whirl*, *Siege Rail*, *Belfry Barrage*, *Rose Halo*, *Great Resonance*, *Tempest Spire*, and *Portcullis Cleave*).
- **Relic Resonances:** Pair matching weapons and buffs for immediate bonus effects from Level 1 — **Antiphon** (*Handbell* + *Resonant Reach*) and **The Returning Wake** (*Processional Censer* + *Vesper Stride*) — previewed directly on draft cards.
- **Interactive Landmarks & Miniboss Reliquaries:** Activate major district landmarks (*Auction Catch*, *Indigo Press*, *Bell Salvage*, *Great Pressure Organ*) once per run for tactical bursts. Defeated Chain Sextons now drop **Brass Reliquaries** for a guaranteed free draft and full heal.
- **Playable Victory Ceremony:** Defeating a stage Warden clears the threat immediately and lets you pull the **Dawn Peal Rope** (Stage 1) or **Master Sluice Lever** (Stage 2) for a sunrise finale — or skip straight to Results at any time.

### Improvements
- **Icon-First Menus & Cleaner HUD:** Redesigned the Title, Draft, Pause, Foundry, Settings, and Results screens around clear icons and far less text, ensuring comfortable fit at 1280 × 800.
- **Faster Retries & Run Flow:** Added one-click **Retry**, **Restart**, and **Advance** actions, quick starter swapping and a per-weapon damage breakdown on Results, a build summary on Pause, affordability badges on the Bell Foundry, and auto-pause when the game loses focus.
- **Punchier Combat & Audio:** Added enemy knockback and hit impact, mourner head-turns when bells toll, subtle screen shake (disabled in Reduced Flash), boss stagger and extra damage after breaking their final Seal or Valve, **Scalding Steam Geysers** in Stage 2, expanded weapon and kill sound effects, melodic pickup chimes, muffled music while drafting or paused, and smooth district lighting transitions.
- **Stronger Buffs & Smarter Weapons:** In-run buffs now scale cleanly with permanent Bell Foundry ranks and gain bonus perks at Levels 5 and 10. Close-range weapons wait for an enemy to enter range instead of swinging at empty air, and early Bell Foundry upgrades cost fewer coins.

### Fixes
- Toggling **Reduced Flash** mid-run now updates visuals immediately.
- Chain Sexton arrival banners now stay visible during active boss fights.
- Draft cards now reliably display level progression, milestone, and resonance previews without clipping.

## [0.1.0] - 2026-12-08

Initial public release of **Vesperist** (Long Route campaign edition) for Windows (`x86_64`) and Linux / SteamOS (`x86_64`).

### Added
- **Two Playable Campaign Stages:**
  - **Stage 1 — The Drowned Market (Full Long Route):** Traverse Fish Market, Dye Quay, North Lock, and Abbey Close across open auction floors, alternating dye courts, narrow lock service decks, optional cache branches, a raised drawbridge bell, and an alternate ferry path leading to the **Abbey Warden**.
  - **Stage 2 — The Floodworks:** Navigate Intake Sluice, Turbine Gallery, Surge Basin, and Pump Hall with dual-flank pressure valves and the **Floodworks Warden**.
- **Two Starting Relics with Innate Modifiers:**
  - **Handbell** (`+15%` targeting radius) and **Processional Censer** (`+25%` incense duration), selectable before every departure and retry.
- **Nine-Weapon Arsenal & Six Buffs:** Full Level 1–10 progression across distinct automatic targeting patterns (nearest strike, ground clouds, bullets, orbiting satellites, periodic area pulse, random range strikes, directional cleave, chain lightning, and drum waves).
- **Bell Foundry Meta-Progression:** Spend stage-scaled miniboss and boss bounties on permanent Damage, Max Health, Weapon Slot, and Buff Slot upgrades. Clearing Stage 1 permanently unlocks Stage 2.
- **Glass Vespers Visuals & Synthesized Audio:** Stained-glass Gothic-cyberpunk presentation, articulated sprite rigs, canal reflections, dynamic stained-glass window lighting, death shard bursts, and original synthesized bell/ambient audio.
- **Accessibility & Comfort Controls:** Separate Music and Effects volume sliders, **Reduced Flash** mode (softens combat flashes, reduces particle bursts, and stills canal water), colorblind-safe shape/text cues, and full keyboard + gamepad navigation with automatic focus recovery.
- **Hardened Local Persistence:** Cross-process locked atomic JSON saves with prior-revision backup retention, corruption recovery, schema validation, and retryable pending-save safeguards.
- **Optional Performance Overlay & Benchmarking:** Toggleable in-game frame-time telemetry (`F3` / right-stick click or Settings) supporting 120 FPS (Steam Deck) and 180 FPS (ROG Ally X) frame-budget targets.

### Known Limitations
- Physical LCD Steam Deck and ROG Ally X on-device performance, built-in controller ergonomics, and suspend/resume testing remain in progress (native Linux x86_64 build is verified under Linux/WSL2 and desktop Windows benchmarks pass 120/180 FPS budgets with zero deadline misses).
- Stage 3 and subsequent wards are planned for future updates.
