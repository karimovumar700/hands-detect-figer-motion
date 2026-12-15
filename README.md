# hands-detect-figer-motion

Browser demo: a wireframe figure hovers above your hand and is controlled with gestures.
Runs fully locally вЂ” MediaPipe Hand Landmarker + Three.js, no backend.

**Live demo:** https://karimovumar700.github.io/hands-detect-figer-motion/ вЂ” open it, allow the camera, show your hand. Add `?demo` to the URL to try it without a camera.

## Run

```bash
npm install   # also copies the MediaPipe wasm runtime and downloads the hand model into public/
npm run dev
```

Open the printed URL and allow camera access. `/?demo` drives the figure with a synthetic hand (no camera needed).

## Controls

- **First hand in frame** is the lead: the figure hovers above it and follows it with a springy lag.
- **Number of raised fingers** sets the shape: 0 вЂ” cylinder, 1 вЂ” line, 2 вЂ” flat frame, 3 вЂ” triangular prism, 4 вЂ” cube, 5 вЂ” pentagonal prism.
- **Second hand** is the tool:
  - pinch or close the hand вЂ” shrink, open вЂ” grow;
  - fast index-finger flick вЂ” spin the figure (it keeps spinning by inertia);
  - twist the wrist вЂ” roll in the screen plane.

## Tuning

- `CFG` in `src/main.js` вЂ” follow spring, hover height, scale range, spin, blur.
- Constants at the top of `src/hands.js` вЂ” gesture thresholds.
