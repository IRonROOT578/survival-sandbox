# What's New — Survival Sandbox

## v2026.12.05 (2026-12-05-2)
- **Vampire Module (Optional, Off by Default in Main Menu → New World)**:
  - **Infection & Robot Immunity**: Wild Vampires (`wild_vampire`) hunt on the surface at night when the module is enabled, inflicting `+20` infection on bite (Robots are immune). Infection decays below `60`; at `60+` you become **Infected** (normal appearance, night vision `+4 m`, night speed `×1.10`, sunlight capped at 50% Torso HP, ignored by Wild Vampires).
  - **Two-Stage Transformation**: Near-death (`0` Torso HP) while Infected has an `8%` (`60–99`) or `20%` (`100`) chance to trigger **Stage 1 (Weakened)**: survive 2 days and consume 3 blood (Blood Bags or large organic kills) to complete **Stage 2 (Full Vampire, permanent)** — or revert to Infected (`80`) on timeout.
  - **Full Vampire & Weaknesses**: Unreduced night/cave vision, `+0.35` arm strength, `+15%` carry cap, `+0.6/s` torso regen, `-5 to 35 °C` comfort, blood-only sustenance; vulnerable to **Sunlight (`-1.2/s`)**, **Fire (`×2.5`)**, **Silver weapons (`×2.0`)**, and **Garlic within 5 m (`×0.85` melee, `-20` mood)**.
  - **Module Items & Recipes**: Blood Bag, Garlic Decoction (`-30` infection; burns full Vampires), Silver-Salt Syringe (`-55` infection), Silver-Inlaid Edge (`melee` attachment slot), and Silver Rounds.
- **UI & Controls**:
  - **Main Menu 720p Clipping Fix**: Compacted layout with paired button rows and scroll container so the entire Main Menu — including the bottom `Esc` hint — fits cleanly inside `1280 × 720` with zero clipped text.
  - **Controls & UI Overhaul (2026-12-05-1)**: Rebindable primary/secondary keys (keyboard + mouse), UI profile JSON export/import, draggable panel scaling (`80–150%`), HUD Detail presets (`Full / Compact / Minimal / Custom`), and Death Bag minimap & HUD markers.
- **Save Compatibility**: Fully compatible with existing `SSAVE1` saves.

## v2026.12.03 (2026-12-03-2)
- **Reliability & UI Polish**:
  - **Crash-safe Atomic Saves + `.bak` Auto-Recovery**: Manual saves (`F5`), daily autosaves, and user preferences (`prefs.json`) now write to `.tmp` before replacing the target file and keep a `.bak` backup; if a primary save is ever corrupted, loading automatically falls back to `.bak`.
  - **QuickDock Right-Edge Fix**: Anchored the 7-button bottom-right QuickDock cleanly to the bottom-right corner so all buttons (`Bag`, `Craft`, `Build`, `Ally`, `Map`, `Room`, `Menu`) remain fully visible at `1280 × 720` and higher resolutions.
  - **World-Switch State Reset & Typography**: Cleared pending UI action queues when switching worlds; fixed English/Korean spacing in Main Menu race label.
- **Default Language & Portable Release**:
  - Game now launches in **English** by default and persists your chosen language (`English` / `繁體中文` / `한국어`) across sessions.
  - Published standalone Windows 64-bit portable package (`Survival_Sandbox_Windows_x64.zip`) under **CC BY-NC-SA 4.0** by **IRonROOT578**, with multilingual guides (`EN` / `繁體中文` / `한국어`).
- **Multiplayer Room Hosting, Joining & LAN Discovery (`F10`)**:
  - Added **Multiplayer (Host / Join)** to the Main Menu and **`F10`** room panel in-game (does not pause the world while a multiplayer session is active).
  - Host rooms over ENet UDP (default port `7788`) with Room Name, optional Password, Max Players (`2–8`), PvP toggle, World Seed, local/ZeroTier IPv4 display, and one-click **Copy Address**.
  - Automatic LAN / ZeroTier room discovery on UDP port `7789`.
  - Authoritative handshake validation (protocol version, password, room capacity), live host config sync, per-member Race & Ready toggles, host Kick, and synchronized world launch.
- **Included Recent Gameplay Features (since 2026-11-26)**:
  - **Follower Drone Upgrades (`U`)**: A↔B hauling/patrol routes (auto-load/unload between chests), target lock (25 m), up to 12 saved named command presets, and witness attribution.
  - **Bow & Crossbow Upgrade Chains + Ranged Attachments**: Wooden Bow → Laminated Recurve → Compound Bow; Basic Crossbow → Reinforced Steel Crossbow; Foregrip, Quick Mag, Stabilizer, Compound Limbs, Crank Winch, Optical Scope, Muzzle Brake, Suppressor, and Waist Pouch.
  - **Geomagnetic Storms & Storm Relay**: 60 s aurora warning, 240 s storm on surface & `-1` caves, unprotected grid ×2 loss / offline turrets & auto-doors, raiding mechs abort & retreat; Storm Relay shields its connected microgrid.
  - **Biotech Dissection & Livestock Genes**: Hold `E` with a blade/axe on organic corpses to harvest perishable gene samples; inject Body-axis genes into tamed/penned/injured animals.
  - **Station Upgrades & Mods**: Loom, Water Mill, Electric Lathe upgrades; Rangefinder, Comms Antenna, Stabilizer Feet, and Integrated Barrel mods.
- **Save Compatibility**: Fully compatible with existing `SSAVE1` saves.
