<p align="center">
  <img src="https://raw.githubusercontent.com/r4j1kk/ricochet/main/cover.png" alt="RICOCHET: Blood &amp; Silver" width="100%" />
</p>

<div align="center">

# RICOCHET: Blood &amp; Silver

**A gothic 2D ricochet survival game where every banked shot grows deadlier — including when it comes back for you.**

*Zero external sprite or audio files — every hunter, monster, estate texture, UI medallion, sound effect, and dynamic D-harmonic-minor soundtrack is generated procedurally in a single self-contained HTML5 Canvas + Web Audio file.*

**Play live:** [https://r4j1kk.github.io/ricochet/](https://r4j1kk.github.io/ricochet/)

</div>

---

## Gameplay Preview

| Title Screen | Boss Duel (`LORD RAVENSCROFT`) | Tarot Boon Draft |
|---|---|---|
| ![Title Screen](./screenshot_title.png) | ![Boss Duel Gameplay](./screenshot_gameplay.png) | ![Tarot Boon Draft](./screenshot_draft.png) |

---

## Features

- **High-Risk Ricochet Combat:** Bank silver projectiles off stone pillars and walls to stack bounce multipliers and pierce — while keeping your own bounced shots lethal unless you dodge, parry, or temper your armor (*Blessed Brass*).
- **4 Playable Hunters:**
  - **Sir Valen** (*Vanguard Knight*) — `+15%` weapon DMG & `+20` Max HP. Starts with *Sable VII*.
  - **Sister Mara** (*Sanctified Cleric*) — `+18%` aura & area size. Starts with *Garlic Sanctuary*.
  - **Ignis Vane** (*Pyro Inquisitor*) — `+20%` Crit chance & `+1` Solar. Starts with *Brimstone Wand*.
  - **Rook Ashford** (*Iron Sentinel*) — `+2` Armor & `+1` shield charge. Starts with *Crimson Laurel*.
- **4 Swappable Ricochet Weapons (`1–4` / `Q`):**
  - **Sable VII** — Silver revolver (`+45%` DMG per bounce, lethal self-danger).
  - **Vesper Saw** — Spinning piercing chakram (6 bounces, parry it back!).
  - **Sanctum Scatter** — 3-pellet blessed blunderbuss (stacks up to 4 pellets max).
  - **Aether Lance** — High-velocity piercing rail-crossbow (6 pierce, 5 bounces).
- **5 Haunted Estates (Procedural `256×256` Tileable Textures):** *Ravenscroft Manor*, *Forbidden Library*, *Catacombs Crypt*, *Bloodmoon Conservatory*, and *Bell Tower Spire* (with deflective bronze bell).
- **26 Upgrades, Ricochet Alchemy & 7 Chest Evolutions:**
  - Active auto-weapons: *Garlic Sanctuary*, *Unholy Bible*, *Silver Cross* (ornate Gothic Latin Cross boomerang), *Storm Ring*, *Clock Lancet*, *Crimson Laurel*, and *Brimstone Wand*.
  - Ricochet Alchemy: *Angle Geometry*, *Silvered Walls*, *Garlic-Cured Mortar*, *Solar-Etched Stone*, and *Blessed Brass*.
  - Evolutions: **Soul Eater**, **Unholy Vespers**, **Infinite Corridor**, **Crimson Shroud**, **Holy Wand**, **Bloody Tear**, and **Silver Tempest**.
  - Inline **animated SVG visualizers** on every drafted Tarot card and Codex entry.
- **20 Bestiary Monsters & 2 Boss Duels:**
  - **Lord Ravenscroft** (`3,500` base HP) — Descends at `02:00` after a 12-second silence omen with capped tough escorts and crimson crescent volleys.
  - **Seraphim Malakor** (`7,600` base HP) — Spawns `60s` after Ravenscroft falls (wiping all other mobs) for a **3-phase duel** with brief invulnerability transitions at `66.5%` / `33.5%` HP, telegraphed **Eclipse Sky Pillars**, and escalating solar-crimson volleys.
  - **Endless Vigil** — Press **Continue** after defeating Malakor to keep surviving with a gradual spawn ramp (3s breather, then smooth 75s wave escalation up to 125 live mobs).
- **Modes, Modifiers & Meta Progression:**
  - 3 difficulties: **Pilgrim** (`0.85×` HP), **Cursed** (`1.25×` HP), **Penitent** (`1.72×` HP).
  - 5 run modifiers: **Hurry 2×**, **Hyper**, **Glass Cannon**, **Blood Moon**, **Endless**.
  - 6 permanent Power-Ups (*Might, Vitality, Swiftness, Iron Plate, Soul Magnet, Gilded Greed*), 7 Quests, Bestiary Grimoire (with weathered leather clasps & 3-layer parchment page-flip SFX), and automatic `localStorage` saves (`ricochet_bs_v6`).
- **Procedural Gothic Web Audio:** Synthesized foley for every weapon, metallic ricochet zing, monster hit/death, boss fanfare, and sky-pillar crash — paired with a dynamic **D Harmonic Minor** soundtrack switching smoothly across Menu, Pause/Draft, Combat, and Boss themes.
- **Desktop & Mobile Ready:** Built-in touch joystick and action buttons automatically enable on coarse-pointer mobile devices.

---

## Controls

| Action | Input |
|---|---|
| Move | `W` `A` `S` `D` |
| Aim & Fire | `Mouse` / `Left Click` |
| Toggle Auto-Fire | `V` |
| Dodge / Dash | `Space` or `Shift` |
| Sword Sweep / Parry | `F` or `Right Click` |
| Sunlight Grenade | `G` |
| Reload Weapon | `R` |
| Swap Weapon | `1–4` or `Q` |
| Pick Tarot Boon (Draft) | `1` `2` `3` |
| Loadout / Stats | `Tab` or `I` |
| Full Estate Map | `M` or click Radar |
| Pause Menu | `Esc` |

*All core bindings are rebindable in-game via **Controls**.*

---

## Run Locally

No build step or dependencies required — just open `index.html` in a modern browser, or serve locally:

```powershell
git clone https://github.com/r4j1kk/ricochet.git
cd ricochet
start index.html
```

---

## Repository Structure

```text
ricochet/
  index.html                 # Complete single-file game (9,438 lines) — GitHub Pages entry
  ricochet.html              # Mirror copy of index.html
  cover.png                  # Stylized 2D indie cover art (1260×1000)
  screenshot_title.png       # Live Title Screen capture
  screenshot_gameplay.png    # Lord Ravenscroft boss duel capture
  screenshot_draft.png       # Hand-fanned Tarot Boon draft capture
  README.md
```

### Single-File Architecture (`index.html`)

| Lines | Module |
|---|---|
| `11–1341` | Organic gothic CSS (palettes, arched tarot cards, brass lockets, blood vial HUD, Grimoire tome) |
| `1755–1903` | Core math, circle-AABB sliding collisions, and slab ray intersection |
| `1904–2111` | Data tables (controls, survivors, `CAPS`, weapons, difficulties, mods, estates, bestiary, upgrades, quests, inline SVG visualizers) |
| `2115–2595` | `SFX` — Procedural Web Audio foley engine (weapons, ricochets, monsters, bosses, 3-layer page flip) |
| `2599–2734` | `MusicEngine` — Dynamic D Harmonic Minor soundtrack (menu / calm / combat / boss) |
| `2735–3753` | Painterly procedural character & monster renderers (`paintHunterFigure`, `paintMonster`) |
| `3755–4009` | Pre-baked `256×256` estate textures (`bakeEstateTextures`) & architectural map builders |
| `4014–9427` | `RicochetGame` — Game loop, AI, ricochet physics, boss phases, radar/map, HUD, dialogues & saves |
