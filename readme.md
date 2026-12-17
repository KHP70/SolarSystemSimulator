# Solar System Simulator — `solar-system.html`

A self-contained, single-file interactive simulation of our solar system. No external dependencies: pure HTML, CSS, and vanilla JavaScript using the Canvas 2D API. Open the file in any modern browser to run it.

---

## Overview

The page renders a real-time, pseudo-3D view of the Sun, the eight planets, five dwarf planets, and 22 moons orbiting within it, with correct relative orbital periods. It includes:

- Animated planetary, dwarf-planet, and moon orbits with accurate period ratios
- Click-to-inspect info panels with real astronomical facts for every object
- Camera centering/follow mode on any object
- A 400-object asteroid belt
- Saturn's rings, with correct front/back rendering
- Sun lighting (bodies are shaded based on their direction from the Sun)
- A free 3D camera: rotate, zoom, and pan with smooth easing
- A simulated date clock (`yyyy-mm-dd`) with a date picker, "Today" button, and elapsed-time readout
- An asymmetric speed slider (0.01× … 1000×, 1.0× at the middle position)
- A year scrubber slider (day 1–365)
- A procedural Milky Way background that rotates and parallaxes with the camera
- A top-right inset showing the Milky Way and the Sun's location within it — foldable, and its rotation is linked to the simulation date

---

## File Structure

```
solar-system.html
├── <head>
│   └── <style>            All UI styling (HUD, clock, date row, sliders, info panel)
├── <body>
│   ├── <canvas id="c">    The rendering surface (full window)
│   ├── <div id="hud">     Top-left panel (clock, date picker, speed, key hints)
│   ├── <div id="yearbar"> Bottom-center year scrubber (day 1–365)
│   ├── <div id="info">    Bottom-right object info panel (click an object)
│   └── <script>           Entire simulation (IIFE)
```

The script is wrapped in an IIFE with `'use strict'` so nothing leaks into the global scope.

---

## UI Elements

### HUD (top-left panel)
| Element | Purpose |
|---|---|
| `#clock` | Simulated date in `yyyy-mm-dd` format. Starts from the current real-world date and advances with simulation time. Amber monospace styling. |
| `#elapsed` | Elapsed simulated time in years (e.g. `elapsed: 3.42 years`). |
| `#dateRow` | `#dateInput` (native date picker) + `#dateNow` ("Today") button. Picking a date (or pressing Enter) jumps the whole simulation there; **Today** resets to the real-world date (`time = 0`). Uses mousedown + preventDefault so it applies before focus changes. A `dateHold` flag prevents the picker from snapping back while the user is working. |
| `#controls` | Speed slider (see Speed below). Readout `#speedVal` formats values as `1.00×`, `12.5k×`, `1.2M×`. |
| Key hints | `<kbd>`-styled list of all interactions. |

### Year bar (bottom-center)
- `#yearSlider`: range **1–365**, one full simulated year (day-of-year, 1-based)
- `#yearVal`: shows the current day (e.g. `day 127`)
- Auto-follows the simulation; drag it to scrub the planets to any day within the current year. Year count is preserved via `Math.floor(time)`; a `scrubbing` flag suspends time advance during drag and `dateHold` keeps the date picker in sync. `dayToSlider()` wraps day numbers correctly, including negative (past) dates.

### Info panel (bottom-right, `#info`)
Appears when an object is clicked. Contains:
- Object name, type (e.g. "Planet — Gas giant", "Moon of Neptune (retrograde)")
- Data table: diameter, distance, orbital period, day length, moon count, temperature
- A highlighted fun fact
- **Center** button — jumps the camera to the object and toggles follow mode (button label changes to "Following …"); while following, `centerOn()` is called every frame so the camera continuously tracks the moving object
- **Reset** button — restores everything to defaults (camera, time, speed, toggles, fold state, and fresh random orbital phases for all planets, moons, and asteroids)

Clicking is distinguished from camera drags (movement > 4 px cancels the click). Hit tests are rebuilt every frame from the draw functions (`hitTests`, `objPos`), with an 8 px minimum clickable radius, so clicks track moving planets correctly.

---

## Simulation Model

### Coordinate system
- Orbits lie in the **XZ plane**; **Y is up**
- Planets move on circular orbits: `x = cos(angle) * orbitR`, `z = sin(angle) * orbitR`
- Orbit angle: `phase + (time / period) * 2π`, where `time` is in simulated years
- Moons: angle uses `phase + dir * (days / period) * 2π` with real periods in days; `dir = -1` for retrograde moons (Triton). Moon orbits are drawn as tilted 48-segment polylines; moons only render above 0.8× zoom, labels above 3×.

### Planet & dwarf-planet data
Each body is defined with realistic values:
- `a` — semi-major axis in AU (Mercury 0.39 … Neptune 30.0; dwarf planets: Ceres 2.77, Pluto 39.5, Haumea 43.1, Makemake 45.4, Eris 67.8)
- `period` — orbital period in Earth years (Mercury 0.241 … Eris 558.0)
- `r`, `color` — display radius and base color
- `phase` — random starting orbital angle (set once at load; refreshed by Reset)
- `dwarf: true` — dwarf planets get dashed violet orbit lines and italic labels
- `moons: [...]` — stylized distances (`d`), real periods (days), sizes, colors; `retro: true` for Triton

Moons included: Moon; Phobos, Deimos; Io, Europa, Ganymede, Callisto; Mimas, Enceladus, Tethys, Dione, Rhea, Titan, Iapetus; Miranda, Ariel, Umbriel, Titania, Oberon; Triton, Nereid; Charon.

### Distance compression
Real distances would make inner planets invisible next to Eris. Screen radius is compressed:

```
orbitR = a^0.55 * 1.35 * 70px
```

This preserves ordering and relative feel while keeping everything on screen. Body display radii are also scaled sub-linearly with zoom (`sqrt(zoom)`) so they stay visible when zoomed out.

### Object information (`INFO`)
A lookup table keyed by object name provides `type`, `rows` (label/value pairs), and `fact` for the Sun, all 8 planets, all 5 dwarf planets, and all 22 moons — with real diameters, distances, periods, temperatures, and one distinctive fact each (e.g. Io's volcanoes, Titan's methane lakes, Haumea's 4-hour rotation).

### Time
- `time` advances by `dt * speed * 0.15` years per second (≈ 55 simulated days/sec at 1× speed)
- `dt` is capped at 0.05 s to avoid jumps after tab switches
- Clock: fixed epoch `startEpochMs` captured at page load; simulated date = `startEpochMs + time * msPerYear`, formatted `yyyy-mm-dd`
- Jumping to a date: `time = (targetMs - startEpochMs) / msPerYear` — planets, moons, and clock all follow automatically since positions are pure functions of `time`

### Speed control
Asymmetric mapping over a −1000…+1000 slider:
- **Middle (0)**: exactly **1.0×** — guaranteed on page load via an explicit `setSpeed(1)` call, which sets the state, slider position, and readout consistently
- **Right half (0…+1000)**: linear **1× → 1000×** (fine control for normal/fast speeds)
- **Left half (−1000…0)**: logarithmic **1× → 0.01×** (slow motion)
- `setSpeed()` clamps to 0.01…1,000,000×; `[`/`]` keys adjust by ±5% multiplicatively so increments remain meaningful at any speed

### Extras
- **Asteroid belt**: 400 particles between Mars and Jupiter, each with random radius, phase, slight speed variation, and small vertical offset; drawn as 0.5–1.3 px dots with culling off-screen
- **Saturn's rings**: two ellipse bands drawn with `ctx.scale(1, sin(pitch))` so they flatten correctly with camera tilt; split into a far half (drawn before the planet) and near half (after), giving proper occlusion
- **Lighting**: each body gets a radial gradient offset toward the Sun's screen position — bright facing side, dark far side (via the `shade()` color helper)

---

## Camera System

The `cam` object holds both current values (`yaw`, `pitch`, `zoom`, `panX`, `panY`) and smooth targets (`tYaw`, `tPitch`, …).

- **Projection** (`project(x,y,z)`): yaw rotation around Y, then pitch rotation around X, then orthographic projection (no perspective divide), plus zoom scale and pan offset. Returns screen coordinates plus a `depth` value.
- **Depth sorting**: bodies are sorted by `depth` each frame so nearer bodies draw over farther ones.
- **Smoothing**: every frame, current camera values ease toward targets with a frame-rate-independent factor `k = 1 - 0.0015^dt`, giving fluid motion instead of jerky direct updates.
- **Follow mode** (`centerOn(name)`): adds the offset needed to bring the object's projected position to screen center into the pan *target*, so the existing easing machinery tracks moving objects smoothly.
- **Limits**: pitch clamped to 0.05–π/2 (can't flip under the plane), zoom clamped to 0.15–25×.

### Input handling
| Input | Effect |
|---|---|
| Left-drag | Rotate (yaw/pitch) |
| Right-drag | Pan |
| Mouse wheel | Zoom (×1.12 per notch, eased) |
| Click object | Open info panel (click vs. drag: < 4 px movement) |
| Touch: 1 finger | Rotate |
| Touch: 2 fingers | Pinch zoom |
| `R` | Reset camera to default view |
| `Space` | Pause/resume simulation |
| `[` / `]` | Speed ×/÷ 1.05 |
| `O` | Toggle orbit lines |
| `L` | Toggle labels |
| `G` | Toggle galaxy inset |

Right-click context menu is suppressed on the canvas.

---

## Rendering Pipeline

Each `requestAnimationFrame` frame:

1. Rebuild `hitTests` and `objPos`
2. Advance time (unless paused or scrubbing); update clock, date picker, and year slider UI
3. If following an object, `centerOn()` it
4. Ease camera toward targets
5. Clear canvas to near-black `#02030a`
6. **`drawMilkyWay()`** — blit the pre-rendered galactic band with parallax offset **and rotation** derived from camera yaw/pitch (it ignores zoom/pan, behaving like an infinitely distant sky object)
7. **Orbits** (if enabled) — each orbit projected as a 90-segment polyline; dwarf planets drawn dashed
8. **Asteroids** — projected dots, culled off-screen
9. **Sun** (`drawSun`) — layered radial gradients: wide outer glow plus a bright body
10. **Planets & moons** — depth-sorted; planets with shading, rings, moons with trajectories, labels
11. **Galaxy inset** (if enabled) — drawn last, on top of everything

### Milky Way background
Built once into an offscreen 1024×512 canvas (`buildMilkyWay()`):
- Tilted band from 5 layered transparent gradients (soft cloud look)
- Bright core bulge radial gradient
- 12 dark dust-lane streaks cut out with `destination-out` compositing
- 700 sparse faint 1-px stars baked along the band

Per frame it is drawn with `ctx.rotate(rot)` around the screen center:
- `rot = -cam.yaw * 0.35 + (cam.pitch - 0.9) * 0.45` — the band rotates with camera yaw and tilts with pitch, like a turning sky sphere
- Scale uses the screen diagonal × 1.1 so corners are covered at any rotation
- Offset responds to camera rotation only (distant-object behavior)

The background is deliberately minimal/clean — no separate starfield layer.

### Galaxy inset (`drawGalaxyInset`)
Top-right panel (up to **300 px**, scales down on small screens):
- **Foldable**: the "Milky Way ▾/▸" header bar is always drawn and registered as a click target (`__galaxyToggle`); clicking collapses it to just the header
- Radial-gradient galactic disk glow
- Two logarithmic spiral arms (`r = 0.14R · e^(0.42θ)`)
- Bright core
- Pulsing blue marker for the Sun at ~8 kpc from the center, labeled "Sun (8 kpc, Orion Arm)" — the label **counter-rotates** so it stays readable
- **Date-linked rotation**: the entire view rotates by `galaxyRotationDeg() = time * GAL_ROT_PER_YEAR` (0.00036°/year — one turn per ~1,000,000 simulated years), so the galaxy precesses extremely slowly with the simulation date in both directions
- Uses the `roundRect()` helper for the rounded panel

---

## Key Functions Reference

| Function | Responsibility |
|---|---|
| `resize()` | Sync canvas size to window |
| `resetCamera()` | Restore default camera targets |
| `centerOn(name)` | Compute pan offset to center an object (used for follow mode) |
| `shade(hex, f)` | Lighten/darken a hex color for body shading |
| `project(x,y,z)` | 3D → 2D camera transform with depth |
| `buildMilkyWay()` | Pre-render background texture once |
| `drawMilkyWay()` | Blit background with parallax offset and rotation |
| `drawGalaxyInset()` | Draw the foldable Milky Way location map with date-linked rotation |
| `roundRect(x,y,w,h,r)` | Rounded-rectangle path helper |
| `registerHit(name,x,y,r)` | Record a clickable screen region (min 8 px radius) |
| `drawSun()` | Sun glow + body; returns screen position for lighting |
| `drawOrbit(radius, dwarf)` | Projected orbit polyline (solid or dashed for dwarfs) |
| `drawRings(p,r,lx,ly,behind)` | Saturn ring half (far or near) |
| `drawPlanet(pl,angle,sunP)` | Full planet render: shading, rings, moons + trajectories, labels; registers hit test and world position |
| `drawAsteroids()` | Asteroid belt dots with culling |
| `applyDateString(val)` | Jump simulation to a yyyy-mm-dd date |
| `applyDate()` | Apply the date picker's current value (Enter/change) |
| `syncDateInput(force)` | Reflect simulated date in the picker (unless held/edited) |
| `updateTimer()` | Refresh date + elapsed readouts |
| `updateYearUI()` | Sync year slider (1–365) with simulation day |
| `dayToSlider(day)` | Wrap day number into 1–365 slider range |
| `sliderToSpeed(s)` / `speedToSlider(v)` | Asymmetric speed mapping (log left, linear right) |
| `formatSpeed(v)` | Format speed as `1.00×` / `12.5k×` / `1.2M×` |
| `setSpeed(v)` | Clamp/set speed and update slider + readout |
| `showInfo(name)` | Fill and show the info panel for an object |
| `resetAll()` | Restore every default: camera, time, speed, toggles, phases |
| `galaxyRotationDeg()` | Date-linked galaxy rotation in degrees |
| `frame(now)` | Main loop: time, camera easing, render order |

---

## Design Notes & Trade-offs

- **Circular orbits** instead of elliptical/Kepler — simpler, and period accuracy matters more visually than eccentricity at this scale
- **Orthographic projection** — no perspective divide; depth is used only for draw-order sorting
- **Artistic scale** — sizes and distances are exaggerated/compressed for visibility, not to scale
- **Fixed epoch for dates** — `startEpochMs` is captured once at load so date math stays stable over long sessions; `time = 0` always equals the real-world load date ("Today")
- **Mousedown-before-blur pattern** — the Today button applies on `mousedown` with `preventDefault()`, sidestepping browser focus/blur ordering quirks that broke a click-based Go button
- **Level-of-detail rendering** — moons and their trajectories only appear above 0.8× zoom; labels above 3× — keeps the wide view clean
- **Pre-rendered background** — the Milky Way texture is built once so per-frame cost is a single `drawImage`
- **Frame-rate independence** — time step and camera smoothing both use `dt`, so behavior is consistent across displays
- **No dependencies** — everything (rendering, UI, input) is native browser API; works offline from `file://`

## Browser Compatibility

Requires a browser with Canvas 2D, `requestAnimationFrame`, pointer/mouse/touch events, and ES6 — any recent Chrome, Firefox, Edge, or Safari.