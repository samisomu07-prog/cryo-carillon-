# Cryo Carillon

A single-file 2D survival-puzzle game built with **HTML5 Canvas**, **CSS**, and **vanilla JavaScript** — no external dependencies, build steps, or image/audio assets required.

## Play the Game

- **Local Play:** Open [`index.html`](./index.html) directly in any modern browser (Chrome, Edge, Firefox, Safari).
- **Live Link:** `https://<your-username>.github.io/<your-repo>/` *(replace with your hosted URL after enabling GitHub Pages)*

## Features

- **Responsive `960×600` Logical Canvas:** Scales cleanly to fit the viewport with `devicePixelRatio` support and a clamped delta-time animation loop (`MAX_DT = 0.05s`).
- **Procedural Cryogenic Vault:** Icy floor tiles, hairline ice cracks, glowing recessed wall lighting, hanging icicles, corner frost crystals, safe walkways, central hearth plaza, octagonal bell platforms, and animated acoustic gates.
- **Explorer Character & 4-Direction Animation:** Insulated winter parka, fur-trimmed hood, visible face, goggles, flowing amber scarf, backpack (when facing up), side profile, breathing idle, and bell-striker mallet.
- **Carillon Bell System & Tuning:** 6 color-coded tuned bells (`C`, `D`, `E`, `G`, `A`, `C'`) with unique `#noteId` badges, independent tuning states, vibration/echo animations, and procedural Web Audio chimes.
- **Harmonic Chord System:** Match the target 3-note chord sequence shown on the HUD to trigger emerald resonance waves, bonus warmth/score, and unlock the acoustic gates.
- **Acoustic Gates:** Locked gates block movement with vibrating amber sound waves until the required harmonic chord is completed, then part open with glowing emerald waves.
- **Strict Move Budget:** Every valid bell strike or tuning action consumes `1` move. Only an exact matching harmonic chord refunds `+6` moves. Reaching `0` moves triggers Game Over.
- **Cycling Frost Fractures:** Periodic `safe → warning → active` fracture zones with countdown badges (`2`, `1`), pulsing cracks, screen danger vignettes, and ice-crackle audio warnings.
- **3-Level Progression & Full UI:** Title screen, Pause, Level Complete (Level, Score, Moves Left, Chords, Gates), final **Victory!** screen after Level 3, Game Over, instant Restart, and clickable HUD controls (`Pause`, `Restart`, `Sound: On/Off`).

## Controls

| Input | Action |
|---|---|
| `WASD` / `Arrow Keys` | Move the explorer |
| `Q` / `T` (or `Tab`) | Tune the nearest bell down / up |
| `E` / `Space` / `Click` | Strike the nearest ready bell |
| `P` / `Esc` | Pause / Resume |
| `R` | Restart the game |
| `M` | Mute / Unmute audio |
| `Enter` / `Space` | Start game, advance level, or play again |

## Level Progression

| Level | Vault | Starting Moves | Target Chords | Frost Fractures |
|---|---|---|---|---|
| **1** | Frozen Training Vault | `18` | `2` | Disabled (Safe training) |
| **2** | Dual-Target Cryogenic Vault | `14` | `2` | Active (`1.35×` cycle speed) |
| **3** | Extreme Frost Vault | `12` | `3` | Active (`1.7×` cycle speed) |

## Project Structure

```text
cryo carillon/
├── index.html   # Complete game (HTML, CSS, Canvas renderer, Web Audio synth, game logic)
└── README.md    # Documentation, controls, features, and setup guide
```

### Internal Organization (`index.html`)

1. **Constants & Configuration** — Canvas dimensions, bell definitions (`BELL_DEFS`), chord progressions, move budget, and fracture zones.
2. **Utilities** — Math clamping, distance helper, time formatting, and `localStorage` best-score persistence.
3. **Audio Engine** — Procedural Web Audio synthesizer for bell chimes, chord success/fail, gate unlock, fracture warnings, embers, and shatters.
4. **Canvas & UI References** — `devicePixelRatio` resizing and overlay/button bindings.
5. **Game State & Factories** — Initial state, snowflakes, bell array, and per-bell tuning.
6. **Input Manager** — Keyboard (`WASD`, Arrows, `Q`, `T`, `E`, `Space`, `P`, `R`, `M`, `Enter`) and pointer handling.
7. **Gameplay Actions & Spawners** — Bell striking, tuning, chord matching, gate unlocking, enemy spawning, and level transitions.
8. **Simulation Update** — Delta-time movement, 4-direction animation, obstacle/gate/wall collisions, fracture cycling, and wave hits.
9. **Renderer** — Procedural vault environment, bells, player, waves, particles, danger vignettes, and HUD.
10. **Game Loop & Initialization** — `requestAnimationFrame` loop and event registration.

## Tech Stack

- HTML5 Canvas 2D
- CSS3
- Vanilla JavaScript (ES6+)
- Web Audio API
- `localStorage` (best score)
