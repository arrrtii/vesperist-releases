# Changelog

All notable changes to **Vesperist** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.0] - 2026-12-13 — "The Tempered Crossing"

A major gameplay, performance, and buildcraft release (folding in all `v0.6` work and skipping a separate `0.6` public release). Introduces **Slip-Step Evade & Graze**, **Bell-Cadence Momentum & Grand Peal**, **Level 5 Foundry Temperings**, **Gilded/Prismatic Draft Rarities & Draft Pinning**, **Miniboss 1/3/5 Jackpot Reliquaries**, **Parish Writs**, **Vesper Favor**, **Starter Mastery**, an **expanded 6-Weapon-Slot Bell Foundry economy**, an **HP-focused difficulty rebalance**, **native C++ GDExtension acceleration**, and **handheld UI & power-draw polish**. Existing saves migrate automatically.

### Active Combat & Momentum Loop
- **Slip-Step Evade & Graze (`Space`/`Shift` or `B`/`RB`):** Crisp short-range evade with brief invulnerability frames. Slipping past hostile charge lanes, projectiles, or shatter rings triggers a **Graze**, shaving active weapon cooldowns, refunding Slip-Step cooldown, and feeding Momentum.
- **Bell-Cadence Momentum & Grand Peal Overdrive:** Sustained kills and grazes climb 4 Momentum tiers (boosting attack cadence and pickup radius) up to **Grand Peal Overdrive** (`+30%` cadence, extended on kills). Taking a hit drops only 1 tier rather than wiping the meter.
- **Level-1 Sweetspots & Overkill Shatter:** Expanded boss/miniboss back-arc crit windows and added depth-1 **Overkill Shatter** splash on lethal critical hits, alongside volatile elite chain-pop pressure.

### Buildcraft, Temperings, Draft Agency & Evolutions
- **Level 5 Foundry Temperings (All 15 Weapons):** Reaching Level 5 on any weapon opens a permanent run-long **Foundry Tempering** choice between 2 mutually exclusive behavioral mutations (30 total). Weapon upgrade cards dynamically preview tempered and starter-adjusted counts and milestone notes.
- **Smart Weighted Draft, Gilded/Prismatic Rarities & Pinning:** Drafts guarantee at least one owned-upgrade or resonance-completing card, can roll **Gilded (`+2 Lv`)** or **Prismatic (`+3 Lv`)** cards with pity protection, and let you **Pin (`L` / `LB` / `LT`)** any card without losing focus so it is guaranteed to return on your next level-up.
- **Level 10 + Level 10 Drafted Evolutions:** Weapon Evolution requires both partner weapons to reach Level 10, after which the resulting **Evolved Relic (`★`)** is offered as a guaranteed card on your next upgrade draft (or Miniboss Reliquary roll) rather than auto-fusing mid-upgrade.
- **Miniboss 1/3/5 Jackpot Reliquaries & Smart Wayside Chests:** Defeating minibosses drops a multi-roll Reliquary Roulette (`1`, `3`, or `5` blessings), and Wayside Chests avoid wasting heals when you are already near full health.

### Expanded Bell Foundry, Meta Goals & Rebalanced Difficulty
- **6 Weapon Slots & Deeper Bell Foundry:** Expanded maximum **Weapon Slots** from `4` to **`6`** (affordable early slot, steeply scaled endgame slots), deepened Core stats up to **Ranks 10–12**, and expanded Utility Rites (**Pickup Radius**, **XP Gain**, **Rare Drop Rate** up to Rank 8; **Draft Rerolls** up to 6; **Draft Banishes** up to 5; **Hit Recovery** up to 6; **Revives** up to 3).
- **Parish Writs, Vesper Favor & Starter Mastery:** Added 3 rotating mid-run **Parish Writ** coin bounties (banked immediately and kept on death), **Vesper Favor** bonus starter rotation, **Starter Mastery** tracking, early **Bell Charm** unlocks on first deeds, and near-miss Foundry affordance prompts on Results.
- **HP-Focused Difficulty Rebalance:** Raised ordinary enemy, miniboss, and Stage 1–5 Warden health pools while keeping fair movement speeds, damage, and telegraphs, alongside tuned rare drop rates for Lodestone Reliquaries and Dawn Carillons.

### Native C++ GDExtension Performance & Visual/Handheld Polish
- **Native C++ GDExtension (`libvesperist_native`):** Accelerated hot simulation, spatial hashing, crowd separation, navigation, filing clustering, projectile/hazard checks, and batched draw packing in compiled native C++ across Windows and Linux `x86_64` — verified well inside the **180 FPS (5.55 ms)** ROG Ally X frame budget across heavy bridge, boss, evolved, and 500-crystal stress benchmarks.
- **Idle Menu Power Savings:** Batched stained-glass mosaic rendering and enabled low-processor idle pacing on menus/overlays (restored to uncapped gameplay immediately on entering a run), cutting handheld menu power draw dramatically.
- **Visual & Controller Polish:** Full 16:9/16:10 expand-aspect rendering without side letterboxing, animated living fire on street braziers, platform-clipped wet canal reflections, bolder handheld level-up focus highlights, and context-accurate controller prompts (`A` only shown on the active focused item).

## [0.5.0] - 2026-12-10 — "The Drowned Carillon & Annealer's Kiln"

Delivers the **Stage 4 & Stage 5 campaign expansion** (*The Drowned Carillon* and *The Annealer's Kiln*), a **graduated Stage 1 → 5 core mechanics ladder**, **15 weapons / 7 starters / 8 buffs / 22 resonances / 15 signature evolutions**, **10 unlockable Bell Charms**, the Schema v3 endgame suite (**Parish Ledger**, **Daily Vigil & Shareable Seeds**, **The Long Night** 5-stage endless ward relay, **Vigil Tiers VII–X**, and **Prestige Cosmetics**), **38 bespoke painterly Glass Vespers art assets**, and **4 speed-blended Keeper movement gaits** (Walk, Jog, Run, Haste Sprint). Existing v1/v2 saves migrate automatically with a backup copy.

### New Stages — Stage 4 (*The Drowned Carillon*) & Stage 5 (*The Annealer's Kiln*)
- **Stage 4 — *The Drowned Carillon* (*Boss Bounty: 20 coins; Miniboss: 4 coins*):**
  - **4 Submerged Cathedral Districts:** Choose between **Twin Selectable Bell Bridges** in **Sunken Narthex**, time the **45-second Parish Tide Cycle** across flooding ferry causeways and dry stone cloisters in **Ossuary Choir**, weave past **Swaying Clockwork Censer Pendulums** in **Damping Galleries**, and ascend to **The Sovereign Belfry**.
  - **Miniboss — *The Mirror-Glass Verger*:** Faceted stained-glass diamond sentinel projecting 3 slow-rotating ruby prism beams (`120°` apart) alongside 1-hit **Glass Echo** decoys.
  - **Boss — *The Bell Founder (Arch-Vesperist)*:** Guarded in Phase 1 by **2 Iron Seals** and **2 Submerged Bell Winches**, followed by Phase 2 (*Raised Bell Floor Sweeps*, *Double Carillon Peal*, *Processional Cross* `+` → `×`, *Shattered Rose*, *Choir Procession*) and the playable **Sovereign Dawn Peal** finale.
- **Stage 5 — *The Annealer's Kiln* (*Boss Bounty: 28 coins; Miniboss: 5 coins*):**
  - **4 Subterranean Furnace Districts:** *Cullet Hoppers* (twin Slag-Sluice Drawbridges) → *The Annealing Ovens* (**35-second Kiln Draft Cycle** scorching open bays while shadowed **Cooling Alcoves** stay safe) → *The Crucible Gallery* (interactive **Molten Pour Trough** & **Foundry Bellows Valve** landmarks, pendulums, and Sealed Vesper Vault) → *The Master Furnace*.
  - **New Foes:** **Annealed Strider** (telegraphed short-lunge flanker) and **The Clockwork Verger** miniboss (rotating `+`/`×` escapement cross + 2 destructible **Chime Pylons** that stagger the Verger on shatter).
  - **Boss — *The Arch-Annealer*:** Protected in Phase 1 by **3 Dual-Path Annealing Mirrors** (shatter with any weapon OR focus via `Interact` to beam furnace fire onto its carapace), followed by Phase 2 (*Crucible Pour*, *Annealing Wave*, *Prism Focus*, *Slag-Golem Summon*) and the playable **Master Kiln Quench** finale.

### Graduated Stage 1 → 5 Core Mechanics Ladder
- **Stage 1 (*The Drowned Market*):** Foundation bell-routing and shrine fundamentals with **8 buffs competing for 6 slots** (*Harmonic Edge* & *Leaded Ward*) and the **15-weapon / 22-resonance / 15-signature-evolution** roster. Clearing Stage 1 unlocks Tier-1 **Bell Charms**.
- **Stage 2 (*The Floodworks*):** Adds directional **Hydraulic Surge Currents**, **Anointed Elites Tier I** (*Resonant* & *Gilded-Tithe*), and the **Glass-Eater's Chalice** Penance Altar.
- **Stage 3 (*The Funeral Exchange*):** Adds **Anointed Elites Tier II** (*Mirror-Shielded* `120°` frontal projectile guard & *Cinder-Wake*), **Mirror-Shard Pact**, **Toll-Master's Wager**, **Kiln Stoker** slag-strip enemies, and optional **Sealed Vesper Vaults** (22-second collapsing vault sprint).
- **Stage 4 (*The Drowned Carillon*):** Adds **Bell-Toll Resonance Surge** (6s `+20%` cadence & crit surge on any bell/winch pull), **Acolyte Chimer** vanguard enemies, and **The Censer Patriarch** miniboss.
- **Stage 5 (*The Annealer's Kiln*):** Combines all prior layers with the **35s Kiln Draft Cycle**, **Annealed Striders**, **The Clockwork Verger**, and **Dual-Path Annealing Mirrors**.

### Arsenal, Bell Charms, Art & Movement Polish
- **3 New Positioning-Driven Weapons & 2 New Starters:** **Cullet Blower** *(Starter #6)*, **Prism Anchor** *(Starter #7)*, and **Choir Organ**, completing a **15-Pane Rose Dial** with 3 new Signature Evolutions (**Annealed Wake**, **Kiln Pipe-Organ**, **Cathedral Loom**) and 6 new Level-1 Resonances.
- **10 Graduated Bell Charms (Pre-Run Keepsake Slot):** Unlockable across Stage 1–4 clears (*Cracked Clapper*, *Ferryman's Penny*, *Salt-Glass Monocle*, *Sexton's Shackle*, *Kiln-Slag Pendant*, *Dyer's Thimble*, *Founder's Tuning Fork*, *Weeper's Phial*, *Verger's Prism*, *Lead-Weighted Rope*), selectable on `StartScreen`.
- **Endgame Modes & Parish Ledger (`Schema v3`):** Three-tab **Parish Ledger** (Codex, Bestiary, Crossing History & Personal Bests), deterministic **Daily Vigil & 8-Char Shareable Seeds**, **The Long Night** 5-stage Endless Ward Relay with **Foundry Anvil** intermissions, **Vigil Tiers VII–X**, and **14 Prestige Cosmetics** (Cape Trims, Lantern Tints, Dawn-Peal Chimes, Foundry Banners).
- **Painterly Glass Vespers Art & 4-Gait Keeper Animation:** Replaced all new boss, miniboss, enemy, landmark, mirror, altar, vault, and UI icon assets with bespoke painterly transparent RGBA atlases (`bell_founder.png`, `arch_annealer.png`, `parish_figures_v06.png`, `v06_landmarks.png`, `icons_v06_a.png`, `icons_v06_b.png`), and added **4 phase-synced 16-frame Keeper movement variations** (**Walk**, **Jog**, **Run**, **Haste Sprint**) that smoothly blend by player speed (keyboard 100% runs; analog controller `< 75%` walks).

## [0.4.0] - 2026-12-09 — "The Funeral Exchange"

Introduces Stage 3 (*The Funeral Exchange*), expands the arsenal to 12 weapons and 5 starters with **Weapon Evolution (Relic Fusion)** and positioning-driven **Cadence Crits**, unlocks modular **Vigil Tiers I–VI** with deeper Bell Foundry ranks, and hardens late-game frame pacing. Existing saves carry over automatically.

### New Stage — Stage 3: *The Funeral Exchange*
- **4 New Transit Hall Districts:** Push across **Cullet Docks** (hearse unloading slips & slag-ramp bypasses), **Sorting Concourse** (parallel tram lanes & canal pits), **Signal Viaduct** (staggered stone piers, thermal draft grates & a counterweight swing-bridge shortcut), and **The Exchange Turntable**.
- **2 Interactive Set-Piece Landmarks:** Drop the **Hearse Unloading Gantry** to crush and slow crowds along the track, and throw the **Viaduct Signal Switchboard** to fire a clearing chime down the viaduct.
- **New Boss — The Exchange Warden:** Guarded by **3 rotating Signal Lanterns** (two vulnerable and one shielded at a time) and armed with three telegraphed specials (*Track Pour*, *In–Out Annealing Ring*, and *Twin Prism Sweep*) for a **15-coin** clear bounty.

### Arsenal Expansion, Weapon Evolution & Cadence Crits
- **3 New Weapons, Starter #5 & Archetype Reworks:**
  - **Vesper Lantern** *(Unlockable Starter #5 after clearing Stage 2)* — Projects a perpendicular honey-gold beam that illuminates foes so they take bonus damage from all your weapons.
  - **Belfry Pendulum** — Lobbed parabolic bronze bell-mortar targeting dense clusters with a skipping rebound crater, leaving **Gate Cleaver** as the sole directional melee cleave.
  - **Vigil Trip-Chimes** — Pitches proximity brass chime-stakes linked by glowing tripwires that detonate in escalating chain reactions.
  - **Ferry Chain** *(Reworked)* — Returning harbor anchor-reel boomerang that pierces outbound, snaps at apex, and winches back to the keeper's live moving position.
- **16 Relic Resonances (8 New):** Added *Prism Rail*, *Counterweight Arc*, *Carillon Detonation*, *Vesper Beacon*, *Luminous Orbit*, *Counterweight Cleave*, *Conductor Rounds*, and *Sympathetic Alarum*.
- **Weapon Evolution (Relic Fusion):** Whenever any two different weapons reach Level 10, they merge into a single gilded **Evolved Relic (`★`)** combining both Level 10 kits at amplified power, preserving all parent Resonances, and **freeing a weapon slot** so you can draft a fresh weapon.
  - **12 Signature Named Evolutions (2 Partners Per Weapon):** **Carillon Thurible**, **Stormglass Thurible**, **Harbor Broadside**, **Portcullis Lance**, **Sovereign Carillon Halo**, **Prism Rail**, **Belfry Maelstrom**, **Cathedral Carillon**, **Solar Monstrance**, **Belfry Guillotine**, **Voltaic Repeater**, and **Choir Alarum**, plus universal fusion for any other Level 10 pair.
  - **Live Draft Previews & Tier IV Presentation:** Level 9 → 10 draft cards preview the resulting evolution (`★ EVOLVES → ... (+1 Slot)`), and evolved attacks feature gilded Tier IV visuals, custom icons, HUD/Pause chips, and Results damage breakdown rows.
- **Positioning-Driven Cadence Crits (1.5×):** Land crisp golden critical hits by striking recovering elites or staggered Wardens (*Counter-Strike*), attacking behind a boss or miniboss (*Back-Arc*), or hitting weapon *Sweetspots*.

### Painterly Glass Vespers Art, UI & Water Overhaul
- **Full Painterly Art & Animated Projectiles:** Redrew keeper, enemies, bosses, props, landmarks, shrines, drops, floor tiles, and multi-frame animated projectile flipbooks in the cohesive painterly **Glass Vespers** style.
- **Gothic Leaded-Glass HUD, Menus & 65 Custom Icons:** Redesigned the HUD, Draft, Pause, Start, Foundry, Settings, and Results screens with leaded stained-glass framing, distinct weapon vs. buff color coding, and 65 painterly icons across 5 mipmapped atlases.
- **Animated Plum Canal Water & Shoreline Shaders:** Added rich deep-plum canal water and animated edge-lapping shoreline shaders framing every walkway and crossing.

### Vigil Tiers I–VI & Deeper Bell Foundry
- **Modular Vigil Vows (Unlocks After Clearing Stage 2):** Toggle up to 6 pre-run challenge Vows (**Quickening**, **Iron Shrouds**, **Double Knell**, **Silent Rope**, **Sparse Relics**, **Thin Vial**) to earn **+20% bonus Foundry Coins per active Vow on Stage Boss clears**.
- **Expanded Bell Foundry Ranks & Deeds:** Core upgrades now scale up to **Ranks 6–8** alongside 2 new Parish Deeds (*The Exchange Dispatched* and *Keeper of the Vigil*).

### Performance & Pre-Release Audit
- **Crowded-Combat Frame Pacing & Batching:** Replaced per-sprite VFX transforms with a multi-atlas quad batcher, batched falling corpses, cloth scraps, and `RenderingServer` particle arrays, enabled mipmaps and first-frame shader/font warmup, eliminated `RoseMinimap` triangulation errors, and optimized mortar targeting, filing pickups, navigation negative-caching, and deferred mid-run hint disk writes.
- **Pause & Results Evolution Polish:** Consumed Level 10 parent weapons display cleanly in the Results damage breakdown alongside custom evolved relic emblems across HUD, Pause, and Results.

## [0.3.0] - 2026-12-08 — "Voices of the Procession"

Triples enemy variety, brings every district to life with shrines and dynamic events, expands the Bell Foundry to 14 permanent upgrades with Parish Deeds and free rank toggles, and introduces adaptive music and evolving weapon visuals. Existing saves migrate automatically with a backup copy.

### New Enemies & Rotating Minibosses
- **4 New Ordinary Enemies:**
  - **Glass Weeper:** Fast rose-glass swarmer that drops a timed shatter ring on death, damaging both you and nearby monsters for chain-pop kiting.
  - **Choir Cantor:** Hooded ranged disruptor firing slow, sidesteppable resonance orbs.
  - **Sluice Dredger:** Floodworks copper brute venting glowing pressure puddles along walkways.
  - **Lantern Thurifer:** Procession anchor tethering nearby mourners for bonus speed and knockback resistance.
- **2 New Rotating Minibosses:** **The Precentor** (rallies nearby mourners into directed files) and **The Sluice-Valve Diver** (cross-vent steam lanes and leap slams) now rotate with the Chain Sexton on the 3-minute clock and spawn in wide crossing courts.
- **15-Minute Countdown & Empowered Overtime Foes:** A 15:00 countdown timer now sits at the top of the screen encouraging you to finish before time runs out. Past the 15-minute mark, newly arriving enemies and minibosses spawn larger, crimson-tinted, and empowered (15× health, 2× damage, same XP).
- **Smoother Opening Pacing:** Stage 1 now opens with smaller Mourner packs before gradually introducing Pallbearers and new enemy types as you push deeper into each stage.

### Living Crossings, Shrines & Hazards
- **Wayside Parish Shrines:** Discover optional-branch shrines for single-use blessings — **Votive Blood-Brazier** (trade 30% HP for a free draft), **Toll-Keeper's Scales** (advance swiftly in 35s for +1 coin), and **Sanctuary Font** (+50% HP and 8s haste).
- **Dynamic Crossing Events:** Encounter the drifting **Funeral Barge** along Dye Quay, intercept the gold-trimmed **Tithing Pallbearer** for an extra coin, pull the **Sluice Jam Shortcut Winch** to open a speedrun gangplank, watch for periodic **Floodworks Steam Vents**, and smash **Dye Barrels** and **Oil Drums** mid-fight.
- **Redesigned Stage 2 (*The Floodworks*):** Rebuilt into a longer, far more varied and challenging ascent across 9 distinct hydraulic sectors (from the Sluice Forebay and Flywheel Octagon through the Governor's Switchback, Cistern Causeway, Great Pressure Organ Promenade, and Surge Gauntlet) ending in a redesigned **3-valve Pump Hall** against a much tougher Floodworks Warden.

### Buildcraft, Bell Foundry & Deeds
- **8 Level-1 Relic Resonances:** Added 6 new build-defining pairs alongside *Antiphon* and *The Returning Wake* — **Toll & Thurible**, **Conductive Mist**, **Chain-Shot Broadside**, **Rail & Guillotine**, **Harmonic Orbit**, and **Magnetic Harvest** — all previewed on draft cards.
- **Expanded Tabbed Bell Foundry (14 Upgrades) & Rebalanced Costs:** Organized into **Core**, **Utility**, and **Deeds** tabs (`LB / RB` or `Q / E`) with clear stat labels (**Damage**, **Max Health**, **Attack Speed**, **Move Speed**, **Attack Reach**, **Weapon Slots**, **Buff Slots**, **Pickup Radius**, **XP Gain**, **Rare Drop Rate**, **Draft Rerolls**, **Draft Banishes**, **Hit Recovery**, and **Revive (1/Run)**), rebalanced costs, and free **Rank Toggles** to dial down any upgrade for challenge runs.
- **7 One-Time Parish Deeds:** Earn bonus coins across your first runs by ringing your first bell, reaching District 2, claiming a Relic Cache, felling a Miniboss, triggering a Resonance, clearing Stage 1 under 5 minutes, and clearing with a Level 10 weapon.

### Presentation, Audio & HUD
- **Evolving Weapon Visuals & Boss Polish:** All 9 weapons visually escalate across Tiers I, II, and III as they level up. Wardens now display entrance epitaphs, lock-in attack flashes, and a crimson Phase II aura.
- **Adaptive 4-Stem Music & Spatial Sound:** Music smoothly builds and recedes with crowd tension, district depth, miniboss arrivals, and boss Phase II, paired with directional combat sound panning.
- **HUD & Settings Polish:** Added edge-of-screen directional chevrons for bells, seals, valves, and minibosses, a secondary Miniboss health pill, draft Reroll (`R / X`) and Banish (`B / Y`) buttons, district arrival inscriptions, Run-1 hints, and **Master Volume**, **HUD Scale**, and **Haptics** settings.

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
