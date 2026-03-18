# ASCII Fire

Canvas fire effect. Vanilla JS, no build step.

**Credits:** [runv.sh](https://runv.sh) (runawaydevil)

---

## How it works

- Looks for a `<canvas id="ascii-fire-canvas">` inside an element with class `ascii-fire-wrap`. If either is missing, the script does nothing.
- A buffer (grid of numbers 0–36) holds "heat". Each frame, heat is spread upward: each cell becomes the average of the three cells below it, minus a random decay. The bottom row is re-lit randomly so the fire keeps going.
- A palette maps those numbers to RGB (black → red → orange → yellow → white). The buffer is drawn into the canvas with edge masks so the fire fades at the sides and bottom.
- Resize uses the wrap’s size and `devicePixelRatio`; the internal fire grid size is capped (width 32–256, height 24–128).
- If the user has `prefers-reduced-motion: reduce`, the animation does not run.

---

## Setup

1. In your HTML, add the wrapper and canvas:

```html
<div class="ascii-fire-wrap">
  <canvas id="ascii-fire-canvas"></canvas>
</div>
```

2. Style the wrapper so it has dimensions (e.g. width/height in CSS).
3. Include the script after that markup:

```html
<script src="ascii-fire.js"></script>
```

No dependencies.

---

## Configuring / changing behaviour

Everything is in one file: `ascii-fire.js`. No config object; change the script directly.

| What | Where in code |
|------|----------------|
| Fire grid size limits | `resize()` — `newFireH`, `newFireW` and the `Math.max` / `Math.min` (e.g. 24, 128, 32, 256). |
| Heat intensity (0–max) | `maxIntensity = 36` at the top. |
| Fire colours | `buildPalette()` — edit the `colors` array (RGB triplets). |
| How often the fire updates | `tick()` — `frameCount % 3 === 0` means every 3rd frame; change `3` to update more or less often. |
| Edge softness | `draw()` — `edgeFrac = 0.18`; smaller = sharper edges. |
| Brightness | `draw()` — `boost = 1.35`; increase for a brighter look. |
| Bottom row reignite chance | `spreadFire()` — `Math.random() > 0.3` and the `20 + Math.floor(Math.random() * 10)`; tweak for more/less fire at the base. |

To **add** features (e.g. options, pause, multiple fires), add variables and logic in the same IIFE or expose a small API at the end. To **remove** something (e.g. reduced-motion check, edge mask), delete or comment out the corresponding block and any variables only used there.
