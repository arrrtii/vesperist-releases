# Changelog

All notable changes to **Vesperist** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
