# What's New — Survival Sandbox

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
