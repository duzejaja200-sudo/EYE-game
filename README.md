# EYE OBLITERATOR

Chaotic browser-based 3D FPS survival sandbox built with **Three.js**, **Rapier physics**, and modern WebGL post-processing.

Fight giant floating eye monsters, earn money, upgrade weapons, drive vehicles through hordes, and watch enemies explode into ragdolls with toilets spawning underneath.

## Quick Start

```bash
npm install
npm run dev
```

Open http://localhost:5173 — click **ENTER CHAOS**.

## Controls

| Key | Action |
|-----|--------|
| WASD | Move |
| Mouse | Look |
| Shift | Sprint |
| Space | Jump |
| C / Ctrl | Crouch / Slide |
| LMB | Fire |
| R | Reload |
| Tab | Shop |
| Q | Cycle weapon |
| 1-9 | Select weapon |
| E | Enter/exit vehicle |
| F | Rage mode |

## Features

- **AAA-style FPS controller** — sprint, crouch, slide, stamina, swimming, momentum
- **Cinematic camera** — bob, FOV sprint, recoil, shake, kill cam, slow-mo
- **9+ enemy eye types** — normal, giant, armored, explosive, laser, toxic, boss variants
- **Satisfying deaths** — ragdoll parts, debris, blood particles, toilet spawns, money drops
- **11 weapons** — including toilet cannon and Eye Destroyer railgun
- **Upgrade shop** — damage, fire rate, mag, reload, crit, explosive radius
- **Vehicles** — sports, truck, monster, tank, hover, meme toilet mobile
- **Large world** — city, highway, forest, industrial, arena, labs, gas station
- **Bright visuals** — bloom, neon lights, colorful fog (not dark/unreadable)
- **Wave system** — escalating difficulty with boss warnings

## Tech Stack

- Three.js r170 + WebGL2
- @dimforge/rapier3d-compat (physics)
- Vite (dev server & build)
- Procedural audio (Web Audio API)
- UnrealBloomPass post-processing

## Build for Production

```bash
npm run build
npm run preview
```

## License

MIT — destroy eyes responsibly.
