# GRAVITY FLIP — Neon Endless Runner

A 2D auto-runner platformer built with **Python** and **Pygame**.  
The player character runs right automatically — your only control is flipping gravity to dodge spikes and lava for as long as possible.

---

## Screenshot

> Run the game and press PLAY to see the day → night theme transition in action.

---

## How to Play

| Input | Action |
|-------|--------|
| `SPACE` | Flip gravity (up ↔ down) |
| `Left Mouse Click` | Flip gravity |
| Mouse click on buttons | Navigate menus |

- The character **runs automatically** to the right — you never control movement speed.
- **Flip gravity** to land on the ceiling or the floor to avoid hazards.
- Falling off the top or bottom of the screen kills you instantly.
- Your distance in **metres** is your score.

---

## Features

### Gameplay
- **Infinite procedurally-generated world** — platforms, spikes, and lava are generated in chunks as you run, so the level never ends.
- **Gravity flip mechanic** — press SPACE or click to instantly reverse gravity direction.
- **Three hazard types:**
  - **Spikes** — instant death on contact.
  - **Lava** — instant death on contact.
  - **Void** — fall off screen = death.
- **Persistent best score** — tracked across runs within the same session.

### Speed Selector
Four difficulty presets selectable from the home screen before each run:

| Option | Speed (px/frame) |
|--------|-----------------|
| SLOW   | 2               |
| NORMAL | 4               |
| FAST   | 6               |
| INSANE | 9               |

### Dynamic Day / Night Theme System
The visual theme transitions smoothly as you progress:

| Distance | Theme |
|----------|-------|
| 0 – 350 m | **Light** — bright sky blue, green platforms, grey spikes |
| 350 m → | Crossfades to **Dark** — deep navy sky, neon teal platforms, glowing violet spikes, animated lava |
| Every 200 m after | Alternates back and forth between Light and Dark |

Each crossfade takes ~1.5 seconds and interpolates **every colour** in the palette simultaneously.

### Visual Details
- **Animated starfield** — parallax stars visible in the dark theme.
- **Cloud layer** — soft blue-grey clouds restricted to top and bottom strips; fade out as night falls.
- **Neon platforms** — plain green slabs in day mode; dark indigo slabs with teal circuit-strip edge decoration in night mode.
- **Animated lava** — flat orange rectangle in day; multi-layer gradient with animated wave surface, rising bubbles, and dripping lava in night.
- **Glowing crystal spikes** — plain grey triangles in day; lavender crystals with violet glow halo in night.
- **Wave-animated title** — each letter of "GRAVITY FLIP" bobs independently with colour cycling on the home screen.
- **Particle death burst** — coloured particles explode from the player on death (colour matches the hazard that killed you).
- **Scanlines overlay** — subtle CRT-style horizontal scanlines appear in the dark theme.

### Screens
| Screen | Description |
|--------|-------------|
| **Home / Menu** | Animated title, speed selector, PLAY / EXIT buttons, best score badge |
| **Playing** | HUD shows live distance (top-left) and best score (top-right) |
| **Game Over** | Shows cause of death, final score, NEW BEST indicator, RESTART / HOME / EXIT buttons |

---

## Project Structure

```
python project/
├── gravity_flip_platformer.py   # entire game — single file
└── README.md
```

---

## Requirements

- Python **3.10+**
- pygame **2.x**

Install dependencies:
```bash
pip install pygame
```

Run the game:
```bash
python gravity_flip_platformer.py
```

---

## Code Architecture

The entire game lives in one file (`gravity_flip_platformer.py`, ~1120 lines) structured as follows:

### Constants & Palette (`lines 1–130`)
- Screen size (`SW=900, SH=550`), FPS (60), game states (`MENU`, `PLAYING`, `GAME_OVER`).
- Two full colour palettes: `THEME_LIGHT` and `THEME_DARK` (19 named colours each).
- `SPEEDS` list of (label, px/frame) tuples.
- `apply_theme(t)` — interpolates all global palette variables between light (t=0) and dark (t=1) every frame during a crossfade.

### Classes

| Class | Purpose |
|-------|---------|
| `StarField` | Manages ~120 stars with random sizes, speeds, and alpha; wraps around when off-screen. Drawn only in dark theme. |
| `CloudLayer` | 8 soft blue-grey clouds drawn in 3 alpha layers (outer haze → mid → bright core). Restricted to top (y 30–110) and bottom (y 430–505) strips. Fades out as night falls. |
| `Platform` | Rectangle slab. `generate_chunk(cx)` spawns 5 platforms per chunk with random widths/positions. `draw_world()` branches on theme — plain green day vs neon circuit night. |
| `Spike` | Triangle hazard placed on top of platforms. `draw_world()` — plain grey triangle day vs glowing crystal night. |
| `Lava` | Wide rectangle hazard, floor/ceiling aligned. `draw_world()` — flat orange day vs animated gradient + wave + bubbles + drips night. |
| `Player` | White rectangle with black eyes. Handles gravity physics, jump-flip input, platform collision, and off-screen detection. |
| `ParticleSystem` | Manages burst particles for death effects. Each particle has velocity, gravity, fade, and a colour inherited from the hazard. |
| `ScoreTracker` | Converts the player's world X position to metres (1 m = 60 px). Tracks current score and all-time best. |
| `Button` | Rounded rectangle button with hover highlight. `is_clicked(event)` returns True on `MOUSEBUTTONDOWN`. |
| `Game` | Main game controller. Owns all objects, drives the game loop, handles all state transitions. |

### Key Methods (`Game` class)

| Method | What it does |
|--------|-------------|
| `_new_game()` | Resets all state, applies speed from selector, generates first 5 world chunks, spawns player. |
| `_gen_chunk(cx)` | Generates one chunk of platforms and hazards at world X position `cx`. First 2 chunks are hazard-free. |
| `_spawn_hazards(cx, platforms)` | Places up to 3 spike groups and 1 lava strip on randomly selected platforms within a chunk. |
| `_cull()` | Removes platforms and hazards more than 2 screen-widths behind the camera to keep memory usage flat. |
| `_update()` | Advances camera and player, updates score, drives theme crossfade, checks hazard collisions, triggers chunk generation. |
| `_die()` | Plays death sound, bursts particles, transitions to `GAME_OVER`. |
| `_go_home()` | Resets theme to light, clears game state flags, transitions to `MENU`. |
| `_draw_menu()` | Draws the home screen: accent bars, white card, animated title, speed selector row, PLAY/EXIT buttons. |
| `_draw_playing()` | Draws world objects offset by camera, then HUD (distance + best score + gravity indicator). |
| `_draw_gameover()` | Draws death cause, score, NEW BEST flash, RESTART / HOME / EXIT buttons. |

### Sound
Generated entirely in Python at startup using `array.array("h")` (16-bit signed PCM) — **no audio files required**.
- `make_sound(freq, duration_ms, volume, sample_rate)` synthesises a pure sine-wave tone.
- Flip sound: 520 Hz, 100 ms.
- Death sound: 220 Hz, 80 ms.

### Theme Crossfade
`apply_theme(t)` modifies module-level globals so every class that references `PLAT_BODY`, `SPIKE_GLOW_C`, `BG_DARK`, etc. automatically picks up the interpolated value on the next draw call — no per-object theme tracking needed.

---

## Configuration (easy tweaks)

| Variable | Location | Effect |
|----------|----------|--------|
| `SPEEDS` | line ~54 | Change speed preset values |
| `self._next_theme_flip = 350` | `_new_game()` | Distance of first day→night flip |
| `PLATFORMS_PER_CHUNK = 5` | line ~127 | Platform density |
| `SPIKES_PER_CHUNK = 3` | line ~129 | Max spike groups per chunk |
| `LAVA_PER_CHUNK = 1` | line ~130 | Max lava strips per chunk |
| `GRAVITY_STRENGTH = 0.52` | line ~122 | How fast gravity pulls |

---

## Technologies Used

| Technology | Version | Usage |
|------------|---------|-------|
| Python | 3.10+ | Core language |
| pygame | 2.x | Window, rendering, input, mixer |
| math | stdlib | Sin waves for animations and sound |
| random | stdlib | Procedural world generation |
| array | stdlib | Raw PCM audio buffer for sound synthesis |
| sys | stdlib | Clean exit |

---

## License

MIT — free to use, modify, and distribute.
