<div align="center">

English | [فارسی](README.FA.md)

[![single file](https://img.shields.io/badge/build-single%20HTML-2dd4bf)](#play)
[![WebGL2](https://img.shields.io/badge/render-WebGL2%20%2B%20Canvas%202D-8a6320)](#how-it-works)
[![dependencies](https://img.shields.io/badge/runtime%20dependencies-0-2ea44f)](#play)
[![languages](https://img.shields.io/badge/languages-English%20%C2%B7%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-0b7d72)](#faq)
[![telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy)

<a href="#play"><img src="preview-start.png" alt="Umbra Ascendant — start screen" width="100%"></a>

**A cinematic black-hole odyssey — ray-traced live on your GPU, in one offline HTML file.**

</div>

---

Umbra Ascendant is a playable general-relativity toybox. Photon paths are integrated through the Schwarzschild metric per-pixel in a WebGL2 fragment shader, so the Einstein ring, the photon ring, the lensed far side of the accretion disk and the pitch-black shadow all emerge from the mathematics rather than being painted on. Around that singularity spins the real Solar System — every planet, five dwarfs and the Moon, with true masses and radii — ready to be devoured, or staged into binary dances, cluster implosions and horizon-kissing mergers. Everything — engine, physics, procedural audio, Vazirmatn typeface and the bilingual interface — ships inside a single 512 KB `index.html` with zero runtime dependencies and zero network requests.

"Umbra" is the darkest region of a shadow — the part where the light source is fully occluded — and it is exactly what a black hole casts on the sky. "Ascendant" is the climb through seven cosmic eras. The Persian name, **اوجِ سایه**, is the apex of shadow.

| Evolution — mid tidal combo | The sandbox — Solar System scenario |
| :---: | :---: |
| ![Evolution gameplay](preview-evolution.png) | ![Sandbox with the Solar System scenario](preview-sandbox.png) |

## Play

| How | Where |
| :--- | :--- |
| **In the browser** | [polaris-void.github.io/Umbra-Ascendant](https://polaris-void.github.io/Umbra-Ascendant/) — nothing to install |
| **Download & keep** | Grab `Umbra-Ascendant.html` from the [v5 release](../../releases) and double-click it — no server, no internet, it runs from the file itself |
| **From this repo** | The `index.html` at the root is the same artifact Pages serves — open it locally |

The interface opens in English by default; **فارسی** is one click away on every screen, fully mirrored right-to-left.

## Two ways to play

| | **Evolution** | **Sandbox** |
| :--- | :--- | :--- |
| The pitch | Pilot a starving singularity through seven cosmic eras — shred worlds, chain tidal combos, outgrow every rival. | A physics laboratory: drop the whole Solar System around the horizon, bend gravity and time, stage mergers. |
| Win condition | Ascend past the Ultramassive era and transcend | None — it is a toy |
| Lose condition | Evaporate to nothing, or be swallowed by a bigger rival | None |
| Systems | Score, combos ×2–×20, gravitational-wave surge, time dilation, rivals, magnetars | 10 launch tools, 7 staged scenarios, G / time / mass / spin sliders, pause & single-step |
| Camera | Follows the hole, eats get cinematic | Auto-fit or manual wheel-zoom, right-drag to move the hole |

## What is actually ray-traced

The backdrop is a per-pixel geodesic integrator, not a texture with filters:

- **Null geodesics in the Schwarzschild metric** (r_s = 1) are marched with adaptive steps — finer near the photon sphere — for every pixel close to the hole; far pixels use the weak-field deflection `2/b`, keeping the frame cheap.
- **The shadow edge is the analytic critical impact parameter** `b = 3√3/2 · r_s ≈ 2.598 r_s`, blended over ~1.5 px so the silhouette is stable — a per-pixel capture test alone would dot the rim with flipping specks.
- **The photon ring** emerges at `b ≈ 2.66 r_s`, widened with pixel footprint to preserve total energy — sub-pixel rings otherwise alias into flickering dashed rims.
- **The Einstein ring**: the nebula layer carries true magnification as stars sweep past conjunction; point stars are deflected but never extra-boosted — boosted dots read as noise.
- **Relativistic beaming and gravitational redshift**: the disk's orbital `β` boosts the approaching side (`∝ dop^2.6`) while `√(1 − 1/r)` reddens the inner edge — the disk is brighter and bluer on one side by the maths, not by a gradient.
- **A star-free rim**: lensing piles star images up against the shadow, which would read as speckle; the immediate annulus keeps the nebula and clears the starfield.
- **Baked sky with mip-chain LOD** — nebula and a 2048² star atlas are baked once (GPU fbm / canvas sprites) and sampled at the mip level the pixel footprint demands, so heavily lensed sky filters instead of aliasing into white specks.

And in the simulation layer: softened Newtonian N-body gravity with a symplectic integrator, per-body Roche-style tidal disruption, frame-drag and orbital decay inside the ISCO (3.2 r_s), gravitational-wave inspiral drag for rival holes, spin that evolves with the angular momentum of everything you swallow, and Hawking evaporation that punishes idling.

## Features

- **Two full modes** — the seven-era Evolution climb and the tool-driven Sandbox laboratory.
- **The real Solar System** — all eight planets, the Moon, Pluto, Ceres, Haumea, Makemake and Eris with true masses (NASA fact-sheet values), plus six stellar classes, neutron stars, magnetars, exotic matter and rival black holes — 33 kinds in the catalog.
- **7 staged scenarios** — Solar System, Solar Collapse, Stellar Swarm, Binary Stars, Stellar Cluster, Binary Dance, Black Hole Merger (with a GW150914-style chirp).
- **19 achievements** — from your first swallow to taming a magnetar and eating every planet in one run.
- **A HUD with real telemetry** — mass in solar masses, Schwarzschild radius in km/AU, disk temperature, spin a\*, tidal-drain rate — all live, all formatted in your locale's digits.
- **Procedural audio, zero files** — a four-oscillator sub drone that deepens with mass, filtered brown noise, consume chimes that climb a scale with your combo, and the merger chirp: two tones sweeping upward like the LIGO event.
- **English & فارسی, fully mirrored** — English by default; switching is instant and every screen, toast and popup follows, including the RTL layout and Persian digits, with the Vazirmatn typeface embedded.
- **Tuned for touch** — drag to steer, tap to drop, pinch-free one-thumb play; the interface collapses into phone-sized panels, taps never trigger zoom, and audio unlocks on the first touch.
- **Adaptive quality, everywhere** — the renderer watches the frame rate and scales its resolution, star count, disk passes and ray-march steps; touch devices start one notch down and the system reacts within seconds, recovering automatically on stronger hardware. A Canvas-2D fallback draws the hole if WebGL2 is unavailable.
- **Dark, light and system themes**, a photo button that saves a PNG composite of the WebGL and 2D layers, and fullscreen.
- **Battery-aware pauses** — a frozen scene only repaints occasionally; hidden tabs auto-pause and mute.

## Controls

| Evolution | | Sandbox | |
| :--- | :--- | :--- | :--- |
| `W A S D` / arrows / hold pointer | steer the hole | left-drag from a point | slingshot-launch a body (with live trajectory preview) |
| `Space` | gravitational-wave surge | `1`–`0` | pick the launch tool |
| `Shift` (hold) or the button | time dilation | wheel | zoom · right-drag | move the hole |
| `P` / `Esc` | pause | `L` | laboratory panel · `.` | single-step |
| `C` · `F` · `M` · `G` | photo · fullscreen · mute · grid | `Space` | pause the lab · `C` · `F` · `M` · `G` as above |

On touch: drag steers in Evolution; tap drops a body and drag-back slingshots in Sandbox.

## The seven eras

| Era | Mass threshold | What it feels like |
| :--- | :--- | :--- |
| **I — Quantum Micro** | 10⁻⁶ M☉ | A whisper of spacetime — fading unless fed. |
| **II — Stellar-Mass** | ≈ 3 M☉ | Born of a dying star. Hungry. |
| **III — Intermediate** | ≈ 300 M☉ | The missing link of the cosmos. |
| **IV — Supermassive** | ≈ 3×10⁵ M☉ | The heart of a galaxy. |
| **V — Quasar** | ≈ 2×10⁹ M☉ | The brightest engine in the universe. |
| **VI — Ultramassive** | ≈ 6×10¹⁰ M☉ | Rivaling the heaviest ever catalogued. |
| **VII — Transcendent** | ≥ 10¹² M☉ | Past every catalogued monster. Even light leans toward you. |

## How it works

The game is two cooperating renderers plus a simulation, all inside one file:

1. **The ray tracer** (`space-gl.js` in the source project). A WebGL2 fragment shader integrates geodesics only for pixels near the hole; the rest of the sky deflects analytically. Nebula and star atlas are baked once into mip-mapped textures and their LOD is chosen from `dFdx/dFdy` footprints, which is what keeps lensed sky from popping white specks.
2. **The Canvas 2D layer** (`renderer.js`). Bodies, debris ribbons, shockwaves, relativistic jets, the clamped spacetime grid (per-vertex pull is capped so lines can never fold), trails, velocity vectors and popups. Particles die at the shadow rim and jets root at it, so nothing floats over pure black.
3. **The simulation** (`physics.js`). Softened pairwise gravity, two symplectic half-steps per frame, ISCO frame-drag, GW inspiral drag, tidal disruption, a pooled particle system.
4. **The rules** (`app.js`). Spawner weights per era, combos, eras, achievements, camera, input, the 60 fps main loop with adaptive quality.
5. **The DOM** (`ui.js` + `i18n.js`). A React shell renders exactly once; from then on the engine drives the DOM directly, so a 60 fps simulation never triggers a React re-render. Telemetry is throttled to ~11 Hz.
6. **The audio** (`audio.js`). A Web Audio graph of oscillators, noise buffers and filters built procedurally on unlock; nothing is fetched.
7. **The build**: React 19, Vite 7 and Tailwind 4 exist only at build time; `vite-plugin-singlefile` inlines everything — engine, physics, audio, fonts and both languages — into the single `index.html` this repository carries.

## Privacy

No network requests of any kind — no analytics, no telemetry, no fonts or assets fetched. Records, achievements and settings live in `localStorage` under the `umbra.*` keys, and the achievements screen has a one-click "clear progress" with an arm switch.

## FAQ

**Is the black hole the one from Interstellar?**
It is the same physics — a thin accretion disk seen nearly edge-on around a Schwarzschild hole — computed live rather than rendered offline by a render farm. The top arc over the shadow is the lensed far side of the disk; the bright side is relativistic beaming.

**Is the physics real?**
The optics are genuinely general-relativistic (per-pixel geodesics in the Schwarzschild metric). The orbital dynamics are deliberately softened Newtonian plus phenomenological ISCO/GW terms — real post-Newtonian integration is outside one file's budget, and the game is better for it.

**Where are the sound files?**
There are none. Every drone, chime, crackle and chirp is synthesized from oscillators and noise buffers at runtime.

**Does it work offline / on a phone?**
Offline: completely. Phones: tuned for it — panels collapse to phone widths, drag-steering and slingshots are first-class controls, and the adaptive quality system starts conservative on touch devices and climbs back within seconds on capable hardware. A keyboard helps in Evolution mode.

**My laptop fans spin up.**
The ray tracer is capped at ~2.6 MP of internal resolution and auto-scales down if the frame rate drops — within about two seconds, not twenty; "Lite" quality mode in Settings halves it further.

## Credits

Made by [Polaris-Void](https://github.com/Polaris-Void) · UI in the [Rastyar](https://github.com/Polaris-Void/Rastyar) design language · Vazirmatn typeface (SIL OFL) · Solar System data from NASA fact sheets · single-file, zero dependencies.
