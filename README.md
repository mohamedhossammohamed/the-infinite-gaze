# The Infinite Gaze

Interactive infinite-zoom recursive optical illusion crafted procedurally from jagged hand-inked contours and smooth chiaroscuro strides.

**Live Demo:** https://mohamedhossammohamed.github.io/the-infinite-gaze/

## Features

- **Illusion-First Infinite Recursion:** Opens directly into a smooth infinite zoom loop across alternating left/right eye portals (`L-∞ ↔ L+∞`) backed by a `16`-level pre-generated buffer (`L-5..L+10`) and full-opacity deep rendering so transitions stay spotless at any speed.
- **Balanced Male-to-Neutral Contour Portrait:** Clean, natural, gender-neutral contour anatomy (rounded oval cranium, soft cheekbones, poised gaze, refined jawline) shaded with directional jagged ink strides tuned for smooth 60 FPS motion.
- **One-Click Speed Presets & Non-Overlapping Retractable Sidebar:** Switch instantly between *Slow Drift* (`0.22×`), *Smooth Glide* (`0.55×`), *Fast Rush* (`1.25×`), and *Hyper Dive* (`2.20×`), flip direction, or switch to *Free Scroll*. Settings live in a plain-sight right sidebar that retracts and resizes the canvas cleanly without covering the artwork.
- **Print Editions & Ultra-High-Res Export:** Switch between curated print editions (*Archival Ivory*, *Gallery Pure*, *Noir Bone Ink*, *Riso Indigo*) or pick any custom background color with automatic high-contrast ink adaptation, customize poster typography, and export `4200×5600` Print PNG or layered Vector SVG.

## Controls

- **Drag / Scroll / Pinch:** Pan and zoom continuously across recursion levels
- **Click / Tap Recursive Eye:** Dive one level inward
- **`← Out` / `In →`:** Step smoothly outward or inward by one portrait level
- **`Space`:** Play/Pause stride reveal (Free) or dolly motion (Cinematic)
- **`C`:** Toggle Free Explore / Cinematic Loop
- **`R`:** Reverse Cinematic zoom direction
- **`0`:** Reset camera to Level 0 origin
- **`+` / `-`:** Zoom in / out

## Local Preview

Serve the directory with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.
