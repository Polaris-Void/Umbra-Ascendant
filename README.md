<div align="center">

English | [فارسی](README.FA.md)

**V6 · 2 modes · 7 eras · 27 body kinds · ≈501 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#play)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Play online](https://polaris-void.github.io/Umbra-Ascendant/#lang=en)** · **⬇ [Download Umbra-Ascendant.html (V6)](https://github.com/Polaris-Void/Umbra-Ascendant/releases/download/V6/Umbra-Ascendant.html)** · [Two ways to play](#two-ways-to-play) · [Controls](#controls) · [How it works](#how-it-works)

<a href="#play"><img src="PREVIEW.png" alt="Umbra Ascendant — start screen" width="100%"></a>

**A cinematic black-hole odyssey — ray-traced live on your GPU, in one offline HTML file.**

</div>

---

Umbra Ascendant is a playable general-relativity toybox. Photon paths are integrated through the Schwarzschild metric per-pixel in a WebGL2 fragment shader, so the lensed far side of the accretion disk and the shadow emerge from the mathematics; a few glow terms (the photon ring, halo and Einstein-ring brightening) are analytic additions painted on top, detailed honestly below. Around that singularity spins the real Solar System — every planet, five dwarfs and the Moon, with true masses and radii — ready to be devoured, or staged into binary dances, cluster implosions and horizon-kissing mergers. Everything — engine, physics, procedural audio, Vazirmatn typeface and the bilingual interface — ships inside a single 501 KiB `index.html` with zero runtime dependencies and zero network requests.

"Umbra" is the darkest region of a shadow — the part where the light source is fully occluded — and it is exactly what a black hole casts on the sky. "Ascendant" is the climb through seven cosmic eras. The Persian name, **اوجِ سایه**, is the apex of shadow.

<table width="100%">
<thead><tr><th align="left">Evolution — mid tidal combo</th><th align="left">The sandbox — Solar System scenario</th></tr></thead><tbody>
<tr><td align="left"><img src="PREVIEW-EVOLUTION.png" alt="Evolution gameplay" width="100%"></td><td align="left"><img src="PREVIEW-SANDBOX.png" alt="Sandbox with the Solar System scenario" width="100%"></td></tr>
</tbody></table>



## Dark & light

Both themes, side by side — your choice, remembered.

<p align="center"><img src="PREVIEW-THEMES.png" alt="Dark and light themes" width="100%"></p>

## Play

<table width="100%">
<thead><tr><th align="left">How</th><th align="left">Where</th></tr></thead><tbody>
<tr><td align="left"><strong>In the browser</strong></td><td align="left"><a href="https://polaris-void.github.io/Umbra-Ascendant/#lang=en">polaris-void.github.io/Umbra-Ascendant</a> — nothing to install</td></tr>
<tr><td align="left"><strong>Download &amp; keep</strong></td><td align="left">Grab <code>Umbra-Ascendant.html</code> from the <a href="https://github.com/Polaris-Void/Umbra-Ascendant/releases">V6 release</a> and double-click it — no server, no internet, it runs from the file itself</td></tr>
<tr><td align="left"><strong>From this repo</strong></td><td align="left">The <code>index.html</code> at the root is the same artifact Pages serves — open it locally</td></tr>
</tbody></table>


The interface opens in English by default; **فارسی** is one click away on every screen, fully mirrored right-to-left.

## Two ways to play

<table width="100%">
<thead><tr><th align="left"></th><th align="left"><strong>Evolution</strong></th><th align="left"><strong>Sandbox</strong></th></tr></thead><tbody>
<tr><td align="left">The pitch</td><td align="left">Pilot a starving singularity through seven cosmic eras — shred worlds, chain tidal combos, outgrow every rival.</td><td align="left">A physics laboratory: drop the whole Solar System around the horizon, bend gravity and time, stage mergers.</td></tr>
<tr><td align="left">Win condition</td><td align="left">Ascend past the Ultramassive era and transcend</td><td align="left">None — it is a toy</td></tr>
<tr><td align="left">Lose condition</td><td align="left">Evaporate to nothing, or be swallowed by a bigger rival</td><td align="left">None</td></tr>
<tr><td align="left">Systems</td><td align="left">Score, combos ×2–×20, gravitational-wave surge, time dilation, rivals, magnetars</td><td align="left">10 launch tools, 7 staged scenarios, G / time / mass / spin sliders, pause &amp; single-step</td></tr>
<tr><td align="left">Camera</td><td align="left">Follows the hole, eats get cinematic</td><td align="left">Auto-fit or manual wheel-zoom, middle-drag to move the hole</td></tr>
</tbody></table>


## What is actually ray-traced

The backdrop is a per-pixel geodesic integrator, not a texture with filters:

- **Null geodesics in the Schwarzschild metric** (r_s = 1) are marched with adaptive steps — finer near the photon sphere — for every pixel close to the hole; far pixels use the weak-field deflection `2/b`, keeping the frame cheap.
- **The shadow edge is the analytic critical impact parameter** `b = 3√3/2 · r_s ≈ 2.598 r_s`, blended over ±1.5 px (≈3 px total) so the silhouette is stable — a per-pixel capture test alone would dot the rim with flipping specks.
- **The photon ring is painted, not emergent**: an analytic Gaussian at `b ≈ 2.66 r_s`, widened with pixel footprint to preserve total energy — sub-pixel rings otherwise alias into flickering dashed rims. A matching analytic halo (`smoothstep(2.35, 2.75, b)`) is added after the shadow test, so a faint warm glow deliberately bleeds just inside the shadow's edge; the shadow is near-black, not pitch-black.
- **The Einstein ring**: lensing deflection is real, but the brightening is a painted magnification boost — a Gaussian centred at `b ≈ 4.6 r_s` (up to +70%) applied to the nebula layer only; point stars are deflected but never extra-boosted — boosted dots read as noise.
- **Relativistic beaming and gravitational redshift**: the disk's orbital `β` boosts the approaching side (`∝ dop^2.6`) while `√(1 − 1/r)` reddens the inner edge — the disk is brighter and bluer on one side by the maths, not by a gradient.
- **A star-free rim**: lensing piles star images up against the shadow, which would read as speckle; the immediate annulus keeps the nebula and clears the starfield.
- **Baked sky with mip-chain LOD** — nebula and a 2048² star atlas are baked once (GPU fbm / canvas sprites) and sampled at the mip level the pixel footprint demands, so heavily lensed sky filters instead of aliasing into white specks.

And in the simulation layer: softened Newtonian N-body gravity with a symplectic integrator, per-body Roche-style tidal disruption, frame-drag and orbital decay inside the ISCO (3.2 r_s), gravitational-wave inspiral drag for rival holes, spin that evolves with the angular momentum of everything you swallow, and Hawking evaporation that punishes idling.

## Features

- **Two full modes** — the seven-era Evolution climb and the tool-driven Sandbox laboratory.
- **The real Solar System** — all eight planets, the Moon, Pluto, Ceres, Haumea, Makemake and Eris with true masses (NASA fact-sheet values), plus six stellar classes, neutron stars, magnetars, exotic matter and rival black holes — 27 kinds in the catalog.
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

<table width="100%">
<thead><tr><th align="left">Evolution</th><th align="left"></th><th align="left">Sandbox</th><th align="left"></th></tr></thead><tbody>
<tr><td align="left"><code>W A S D</code> / arrows / hold pointer</td><td align="left">steer the hole</td><td align="left">left-drag from a point</td><td align="left">slingshot-launch a body (with live trajectory preview)</td></tr>
<tr><td align="left"><code>Space</code></td><td align="left">gravitational-wave surge</td><td align="left"><code>1</code>–<code>0</code></td><td align="left">pick the launch tool</td></tr>
<tr><td align="left"><code>Shift</code> (hold) or the button</td><td align="left">time dilation</td><td align="left">wheel · middle-drag</td><td align="left">zoom · move the hole</td></tr>
<tr><td align="left"><code>P</code> / <code>Esc</code></td><td align="left">pause</td><td align="left"><code>L</code> · <code>.</code></td><td align="left">laboratory panel · single-step</td></tr>
<tr><td align="left"><code>C</code> · <code>F</code> · <code>M</code> · <code>G</code></td><td align="left">photo · fullscreen · mute · grid</td><td align="left"><code>Space</code></td><td align="left">pause the lab · <code>C</code> · <code>F</code> · <code>M</code> · <code>G</code> as above</td></tr>
</tbody></table>


On touch: drag steers in Evolution; tap drops a body and drag-back slingshots in Sandbox.

## The seven eras

<table width="100%">
<thead><tr><th align="left">Era</th><th align="left">Mass threshold</th><th align="left">What it feels like</th></tr></thead><tbody>
<tr><td align="left"><strong>I — Quantum Micro</strong></td><td align="left">10⁻⁶ M☉</td><td align="left">A whisper of spacetime — fading unless fed.</td></tr>
<tr><td align="left"><strong>II — Stellar-Mass</strong></td><td align="left">≈ 3 M☉</td><td align="left">Born of a dying star. Hungry.</td></tr>
<tr><td align="left"><strong>III — Intermediate</strong></td><td align="left">≈ 300 M☉</td><td align="left">The missing link of the cosmos.</td></tr>
<tr><td align="left"><strong>IV — Supermassive</strong></td><td align="left">≈ 3×10⁵ M☉</td><td align="left">The heart of a galaxy.</td></tr>
<tr><td align="left"><strong>V — Quasar</strong></td><td align="left">≈ 2×10⁹ M☉</td><td align="left">The brightest engine in the universe.</td></tr>
<tr><td align="left"><strong>VI — Ultramassive</strong></td><td align="left">≈ 6×10¹⁰ M☉</td><td align="left">Rivaling the heaviest ever catalogued.</td></tr>
<tr><td align="left"><strong>VII — Transcendent</strong></td><td align="left">≥ 10¹² M☉</td><td align="left">Past every catalogued monster. Even light leans toward you.</td></tr>
</tbody></table>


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
The core optics are general-relativistic (per-pixel geodesics in the Schwarzschild metric), with analytic painted additions for the photon ring, halo and Einstein-ring brightening, as listed above. The orbital dynamics are deliberately softened Newtonian plus phenomenological ISCO/GW terms — real post-Newtonian integration is outside one file's budget, and the game is better for it.

**Where are the sound files?**
There are none. Every drone, chime, crackle and chirp is synthesized from oscillators and noise buffers at runtime.

**Does it work offline / on a phone?**
Offline: completely. Phones: tuned for it — panels collapse to phone widths, drag-steering and slingshots are first-class controls, and the adaptive quality system starts conservative on touch devices and climbs back within seconds on capable hardware. A keyboard helps in Evolution mode.

**My laptop fans spin up.**
The ray tracer is capped at ~2.6 MP of internal resolution and auto-scales down if the frame rate drops — within about two seconds, not twenty; "Lite" quality mode in Settings halves it further.

## Project structure

```
Umbra-Ascendant/
├── index.html             ← the whole odyssey (≈501 KiB, runs offline)
├── README.md              ← this file (English)
├── README.FA.md           ← its Persian twin
├── PREVIEW.png            ← hero preview (English)
├── PREVIEW.FA.png         ← hero preview (Persian)
├── PREVIEW-THEMES.png     ← dark & light, side by side (English)
├── PREVIEW-THEMES.FA.png  ← dark & light, side by side (Persian)
├── PREVIEW-EVOLUTION.png  ← Evolution gameplay (English)
├── PREVIEW-EVOLUTION.FA.png ← Evolution gameplay (Persian)
├── PREVIEW-SANDBOX.png    ← Sandbox, Solar System scenario (English)
├── PREVIEW-SANDBOX.FA.png ← Sandbox, Solar System scenario (Persian)
├── LICENSE                ← Apache License 2.0
└── SECURITY.md            ← security policy & legal disclaimer
```

## License

Released under the [Apache License 2.0](LICENSE); see [SECURITY.md](SECURITY.md) for the security policy and disclaimer.
