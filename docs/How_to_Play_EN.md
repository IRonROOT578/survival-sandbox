# How to Play — Survival Sandbox

Press **F1** in-game for a concise quick-reference card. This guide covers the full core loop.

---

## 1. Quick Start & Status Bars
Double-click `Survival_Sandbox.exe`, choose your **Race** (`Human` or `Robot`), and click **New World**.
- **Language**: Starts in English; switch any time via Main Menu or the top-right **Language** button (`English` / `繁體中文` / `한국어`).
- **Day Length**: 16 minutes per day (11 min daylight, 5 min night).

Top-left status bars:
| Bar | Meaning |
| --- | --- |
| **Torso (Red)** | Health. Reaching 0 kills you. |
| **Vitality / Power (Yellow)** | Hunger for Humans (empties in ~2.5 days; <15 slows you and drains health). Battery power for Robots. |
| **Stamina (Blue)** | Used by sprinting, melee swings, and mining; recovers fastest while standing still. |
| **Weight** | Default carry limit is 30 kg (backpacks raise it up to 34–50+ kg). Overweight slows you and disables sprinting; >150% prevents picking up items. |

---

## 2. Controls
| Key | Action |
| --- | --- |
| `W A S D` / Arrow Keys | Move (`Shift` to sprint) |
| `E` (hold) | Gather, mine, open chests/vending terminals, butcher corpses (with blade/axe), repair/recall drones |
| `Left Click` / `Space` | Attack / Shoot / Use held tool |
| `R` | Reload weapon / Toggle torch |
| `F` | Eat food (Human) / Consume fuel or charged battery (Robot) |
| `Tab` | Craft & Upgrade panel |
| `I` | Inventory, Cybernetics/Mods, Gene Injectors, Weapon Attachments, Automation toggles |
| `B` | Build mode (place walls, floors, stations, power grid, turrets) |
| `U` | Follower Drone Orders panel (anchor, patrol/hauling route A↔B, target lock, named presets) |
| `G` | Quick loot / Transfer |
| `Y` (hold) | Upgrade a crafting station in place |
| `F1` | In-game quick guide |
| `F5` / `F9` | Quick save / Quick load |
| `F10` | Multiplayer Room panel (Host / Join / Lobby) |
| `Esc` | Close active panel or open Main Menu |

---

## 3. Races: Human vs. Robot
Choose before starting a new world:
- **Human**: Eats food (perishable; cooked food grants +4 °C warmth for 30 s, sugar boosts stamina regen ×1.3 for 30 s). Comfortable temperature 10–30 °C; needs clothes and fire in winter. Supports 2 arm cybernetic slots (surgery requires Medkit ×2) and **Gene Injectors** across 3 axes (Temperature, Body, Senses; Tiers 1–3). Needs a **Command Terminal** to deploy follower drones (40/60 bandwidth).
- **Robot**: Cannot eat food; consumes coal (+25), wood (+5), oil (+40), or charged batteries (**Dry Cell** +20, **Lead-Acid Battery** +60, **Hyper Cell** +400). Stands next to a powered **Battery Bank** to auto-recharge (+15/s) and recharge empty batteries in inventory. Comfortable −30 to 40 °C (generates internal heat from movement/combat/sprinting). Takes half radiation, crafts 20% slower, repairs with **Mechanical Parts** (+60). Native **60 drone bandwidth** and **5 mod slots** (Head, Torso, Left Arm, Right Arm, Legs).

---

## 4. Progression: Crafting, Upgrades & Underground Layers
- **Weapon & Tool Upgrades (`Tab` → Upgrade tab)**: Upgrade spears, hammers, swords, axes, picks, bows (`Wooden Bow → Laminated Recurve → Compound Bow`), and crossbows (`Basic Crossbow → Reinforced Steel Crossbow`) directly along material tiers. Costs the new material + old item, refunds half the old materials, and takes half the crafting time.
- **Station Upgrades (hold `Y` on station)**: Workbench → Saw Table, Stone Furnace → Blast Furnace, Electric Furnace → Arc Induction Furnace, Anvil → Water Hammer (near water) → Hydraulic Press, Welding Bench → Precision Bench, Mortar → Chem Lab → Distillation Tower, Sewing Bench → Loom, Millstone → Water Mill (near water), Hand Lathe → Electric Lathe.
- **Weapon Attachments**: Craft **Muzzle Brake**, **Suppressor**, **Optical Scope**, **Foregrip**, **Quick Mag**, **Stabilizer**, **Compound Limbs**, and **Crank Winch**; attach/detach in Inventory near a Workbench or Lathe.
- **Underground Mining**: Descend through cave layers (`-1` shallow caves down to `-3` deep abyss) for rarer ores, cave fauna, and endgame **Abyssal Crystal** / **Hyper Core** materials.

---

## 5. Power Grid, Geomagnetic Storms & Follower Drones
- **Power & Signals**: Powered bases generate signal radius; higher electrical footprint attracts mechanical raids.
- **Geomagnetic Storms**: Occasional aurora warning (60 s) followed by a storm affecting the surface and `-1` caves (indoor structures do not block it). Unprotected grids suffer ×2 line loss and offline turrets/auto-doors; active mechanical raids abort and retreat. Build a **Storm Relay** (Precision Bench, 5 W standby) to shield your microgrid.
- **Follower Drones (`U`)**: Craft and deploy **Pack Mule** (cargo), **Sentry** (ranged combat), **Worker** (hauls items & mines ≤ hardness 3), and **Heavy Mech** (frontline melee). Assign anchors, **A↔B hauling/patrol routes**, target locks, and up to 12 saved command presets.

---

## 6. Multiplayer Rooms (LAN / ZeroTier)
- Open from **Main Menu → Multiplayer (Host / Join)** or press **`F10`** in-game.
- **Host**: Configure Room Name, optional Password, Max Players (`2–8`), PvP toggle, and World Seed. Click **Host Room** (default UDP port `7788`) and use **Copy Address** to share your `IP:Port`.
- **Join**: Enter the host's `IP:Port` (or select a room discovered automatically in **Nearby LAN Rooms** on UDP port `7789`) and click **Join**.
- **Lobby**: Host can adjust PvP/Max Players/Seed live or kick members; each player chooses their Race and Ready status before the Host clicks **Start Multiplayer World**.
- **Playing over the Internet**: Install **ZeroTier**, join the same ZeroTier network, and connect using the host's ZeroTier IPv4 address.
- *Note*: Current release includes room hosting, LAN/ZeroTier discovery, handshake validation, and lobby synchronization; real-time in-world entity synchronization is planned for a future update.

---

## 7. Vampire Module (Optional)
Enable **Vampire Mod (new world)** in the Main Menu before starting a New World (off by default).
- **Infection & Robot Immunity**: Wild Vampires hunt on the surface at night and inflict `+20` infection on bite (Robots are immune). Infection decays below `60`; at `60+` you become **Infected** (normal appearance, night vision `+4 m`, night speed `×1.10`, sunlight capped at 50% Torso HP, ignored by Wild Vampires). Cure with **Garlic Decoction** (`-30`) or **Silver-Salt Syringe** (`-55`).
- **Two-Stage Transformation**: Near-death while Infected has an `8%` (`60–99`) or `20%` (`100`) chance to trigger **Stage 1 (Weakened)** — consume 3 blood (Blood Bags or large organic kills) within 2 days to become a permanent **Full Vampire** (unreduced night vision, `+0.35` arm strength, `+15%` carry cap, `+0.6/s` regen, blood-only; weak to Sunlight `-1.2/s`, Fire `×2.5`, Silver weapons `×2.0`, and Garlic within 5 m).

---

## 8. License
Created by **IRonROOT578 (GitHub)** and licensed under **CC BY-NC-SA 4.0** (non-commercial, modifications allowed, share alike, credit the author).
