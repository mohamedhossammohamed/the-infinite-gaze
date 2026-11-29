# The Infinite Gaze

Interactive recursive self-portrait rendered procedurally from mixed calligraphic contours and discrete short engraving strokes.

**Live Demo:** https://mohamedhossammohamed.github.io/the-infinite-gaze/

## Features

- **Infinite Floating-Origin Recursion:** Zoom seamlessly inward through alternating left/right eye portals or outward to parent levels (`L-∞ ↔ L+∞`) with zero floating-point drift and automatic off-screen stroke pruning.
- **Engraving & Chiaroscuro Engine:** Multi-pass sculptural contours, 3D surface-normal directional hatching, cross-hatching, and curved hair/lash strokes with adjustable studio light angle, stroke density (`50%–180%`), and organic sketch energy.
- **Free Explore & Cinematic Loop:** Pan, pinch/scroll to zoom, tap the recursive eye socket to dive inward, or toggle Cinematic mode for an eased eye-focus loop in either direction.
- **Atelier Controls & Print Export:** Switch between curated print editions (*Archival Ivory*, *Gallery Pure*, *Noir Bone Ink*, *Riso Indigo*) or pick any custom background color with automatic high-contrast ink adaptation, customize poster typography, and export print-ready `2400×3200` PNG or layered Vector SVG.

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
