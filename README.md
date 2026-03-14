# ζ — Cursed Gestures: A Particle Math Visualizer

A real-time, gesture-controlled particle system that turns your hand into a mathematical interface. Built with Three.js, MediaPipe Hands, and a deep obsession with prime numbers.

> *"The distribution of primes is not random — it's a cursed technique."*

---

## What it does

Hold your hand up to the camera and trigger different mathematical visualizations through gestures. 20,000 particles morph between forms in real time, with bloom post-processing and camera shake for dramatic effect.

### Gesture → Visualization Map

| Gesture | Name | Math |
|---|---|---|
| ☝️ Index finger only | **Cursed Energy: Concentrate** | Particle sphere follows fingertip |
| ✌️ Peace sign | **Cursed Array: 9×9×9 Matrix** | 729-cell 3D matrix with diagonal/triangular structure |
| 🖐️ Open hand | **Domain Expansion: Prime Spiral** | Ulam-style polar spiral — primes at `(√p, p)` |
| 3 fingers (index+middle+ring) | **Prime Stream** | First 100 primes scrolling as particle digit clouds |
| 🤙 L-shape (thumb+index) | **Rotation Control** | Hand angle + position rotates current visualization |

---

## Tech Stack

- **[Three.js](https://threejs.org/)** — WebGL rendering, particle system, bloom post-processing (`UnrealBloomPass`)
- **[MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands)** — Real-time hand landmark detection (21 keypoints per hand)
- **MediaRecorder API** — Record reels at 1080×1920 (9:16) directly from the browser
- No build step. No dependencies to install. One HTML file.

---

## Run it

```bash
# Just serve the directory — camera access requires HTTPS or localhost
npx serve .
# or
python3 -m http.server 8080
```

Then open `http://localhost:8080` and allow camera access.

> ⚠️ Does **not** work when opened as `file://` — MediaPipe requires a server context.

---

## Mathematical Details

### Prime Spiral
Each prime `p` is mapped to polar coordinates `(√p, p)` in radians, then projected to cartesian. This is a variant of the Ulam spiral in polar form — primes naturally cluster along Archimedean spiral arms, visualizing their quasi-periodic distribution along the number line.

### 9×9×9 Matrix
A 729-cell cubic grid where particle color encodes matrix structure:
- **Diagonal** → bright red (eigenvalue-like emphasis)
- **Upper triangular** → faint cyan
- **Lower triangular** → faint lavender

### Particle Digit Rendering
Digits 0–9 are pre-rasterized onto an offscreen canvas at 64×64px. Lit pixels are sampled into point clouds, which are then morphed to display scrolling prime numbers as particle formations.

---

## Recording

Hit the **⏺ REC** button to capture a 9:16 reel (1080×1920) as `.webm`. The compositor overlays the webcam feed (mirrored, with hand landmarks) onto the particle canvas in real time.

---

## License

MIT — do whatever you want with it. Credit appreciated but not required.
