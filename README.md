# 🚛 Joburg Hauler

A vertical-portrait 3D long-haul truck driving game set in Johannesburg. First-person cab view, heavy truck physics, three progressive stages, and Rand-denominated payout summaries.

Built with Three.js in a single self-contained `index.html` — no build step, no dependencies to install.

## ▶️ Play

- Open `index.html` in a mobile browser, ideally in portrait orientation.
- Or host it on GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.

## 🗺️ Stages

1. **Johannesburg M1 Haul** — wide 3-lane highway with green M1 gantry signs and minibus taxis. Pull into the glowing green drop-off zone.
2. **Industrial Avenue** — busier 2-lane industrial road with construction barriers, cones, and warehouse rows. Make the tight right turn into the depot loading bay.
3. **Container Terminal** — dense freight yard with colorful container stacks and gantry cranes. Pull **past** the bay, shift to **R (Reverse)**, and back into the glowing green loading bay.

## 🎮 Controls

| Control | Action |
| --- | --- |
| **STEER ◀ ▶** | Steer left / right (hold) |
| **Brake** | Brake — heavy truck, long stopping distance |
| **Throttle** | Accelerate — gradual, heavy acceleration |
| **D / R** | Drive / Reverse gear |
| **Pause** | Pause menu (top right) |

## 💰 Scoring

Each completed stage pays out in Rand (R):

- **Base delivery payout** — R 5,000
- **Speed bonus** — based on time remaining
- **Scratch penalty** — based on truck damage taken
- **Precision bonus** — based on parking alignment in the bay

Earn up to **3 stars** per stage based on truck health and collisions.

## 🛠️ Tech

- **Three.js r128** (CDN) — low-poly 3D graphics, shadows, daytime lighting
- **Vanilla JS** — game loop with custom heavy-vehicle physics (gradual acceleration, long braking, wide turning radius)
- **HTML/CSS HUD** — top bar, touch controls, stage-complete payout cards
- **Canvas 2D** — mini-map radar with lanes, traffic, route line, drop-off target, and live distance

## 📐 Cab & HUD layout

- Windshield takes ~70% of the screen; dark dashboard with live digital speed display, rotating steering wheel, slim A-pillars, and side mirrors
- Top bar: stage name, countdown timer, truck health, pause
- Mini-map radar below the pause button with live distance to the drop-off
- Bottom controls: gear + speed readout above the STEER / Brake / Throttle cluster

Have a safe haul. 🇿🇦
