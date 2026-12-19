# Flipside

A fast, tactile one-tap gravity-flipping arcade runner built as a single zero-dependency HTML file (`index.html`). Flip gravity between floor and ceiling to thread oncoming blocks, chain close calls into flow multipliers, collect shards, unlock cosmetics, and push your high score across phones, tablets, and desktops.

**[Play live on GitHub Pages →](https://tec-ritam.github.io/flipside/)**

## Preview

<p align="center">
  <img src="./flipside-preview.gif" alt="Flipside gameplay preview" width="360">
</p>

### Full Trailers (with audio)

| Format | Resolution | Duration | File |
| :--- | :---: | :---: | :--- |
| **2:3 Portrait** | `1080 × 1620` | `16s` | [flipside-trailer-2x3.mp4](./flipside-trailer-2x3.mp4) |
| **9:16 Mobile (Reels / Shorts)** | `1080 × 1920` | `16s` | [flipside-trailer-mobile.mp4](./flipside-trailer-mobile.mp4) |
| **16:9 Desktop** | `1280 × 720` | `16s` | [flipside-trailer.mp4](./flipside-trailer.mp4) |

## Features

- **Adaptive Multi-Device UI**
  - **Phones (portrait):** Compact top status bar, DPR-scaled arena, safe-area inset handling (`100dvh`), and bottom `Up` / `Down` touch triggers.
  - **Phones (landscape):** Split 3-column thumb deck with tall side triggers flanking the wide playfield and compact top HUD inside the rail zone.
  - **Tablets (portrait):** Spacious playfield with widened bottom triggers.
  - **Tablets (landscape), laptops & desktops (`≥1024px`):** 3-column command layout displaying **Run telemetry**, **Active missions**, **Daily streak**, and **Keyboard controls** side rails.
- **Core Arcade Feel**
  - Flow multiplier (`x1` → `x5`) fueled by **close calls** and shard streaks.
  - Micro hit-stop, screen shake, particle bursts, floating callouts, procedural **Web Audio API** sound effects (with persistent mute toggle), and mobile haptics (`navigator.vibrate`).
  - Dynamic obstacles: static blocks, oscillating blocks (Level 3+), and staggered gates (Level 4+).
  - Power-ups: **Shield** (absorbs one hit), **Magnet** (pulls nearby shards), and **Chrono** (temporary slow-mo).
- **Retention & Reward System** (persisted in `localStorage`)
  - **7-day daily login streak** with escalating shards (25 → 200) and bonus Shield tokens.
  - **3 rotating active missions** with live progress bars and shard/XP rewards.
  - **Mystery Supply Drop** (80 shards) awarding random skins, trails, Shield tokens, or jackpot shards.
  - **Locker:** 6 runner skins, 5 trail styles, and 5 arena themes (unlocked with shards or level milestones).
  - **Player XP ranks** (`Rookie` → `Legend`) and **8 milestone badges**.
  - **One-time Save / Revive** per run using a Shield token or 35 shards.

## Controls

| Action | Keyboard | Touch / Mouse |
| :--- | :--- | :--- |
| Flip gravity (toggle) | `Space` | Tap / click playfield |
| Gravity up (ceiling) | `↑` or `W` | **Up** button |
| Gravity down (floor) | `↓` or `S` | **Down** button |
| Pause / close drawer | `P` or `Esc` | Pause icon button |
| Toggle sound | `M` | Sound icon button |
| Quick restart (paused / game over) | `R` | **Play again** / **Restart** |

## Run Locally

Open [index.html](./index.html) directly in any modern browser, or serve it locally:

```bash
python -m http.server 4173 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4173/`.

## Testing Coverage

Verified in headless Microsoft Edge (CDP) across **14 viewports** with zero horizontal/vertical overflow, zero overlapping/clipped controls, and zero runtime errors:

- **Phones (portrait):** `320×568`, `360×640`, `390×844`, `412×915`, `430×932`
- **Phones (landscape):** `568×320`, `844×390`, `915×412`
- **Tablets:** `768×1024`, `820×1180`, `1024×768`
- **Laptop / Desktop / Ultrawide:** `1280×720`, `1440×900`, `1920×1080`
- Multi-touch simultaneous press/cancel handling, all topbar/modal/pad buttons, keyboard shortcuts with repeat suppression, auto-pause/resume on modal open & tab switch, collision/Game Over flow, and `localStorage` persistence across reloads.

## License

Built as a single-file web game project. Customize and share freely.
