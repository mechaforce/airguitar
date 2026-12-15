# Air guitar — notes for Claude

Prototype of a camera-controlled air guitar for phones. Everything lives in `index.html` (inline CSS + one classic script wrapped in `{ }`). No build step, no dependencies besides CDN loads.

## How the code is laid out (index.html script)

- **Play modes:** `st.play` = `lead` (default, single notes for runs/solos) or `rhythm` (finger-count chords). `win()` gives the window of degrees the hand distance spans: lead = one octave + top root, picked by `st.oct` (fist = low, 3+ fingers = high, 2 = keep); rhythm = full 2 octaves. `st.p` is window-relative. `setDeg()` changes the note and, in lead with hammer-ons on, plays it if a pick happened in the last 1.5 s (velocity × 0.85 each time). `drawFrets()` draws note zones in the air along the strum-hand → fretting-hand line.
- **Music:** `MODES` (major, minor, minor pentatonic), `SHAPES` (finger count → intervals in semitones, snapped to the scale via `inScale`), `midiOf(degree)`, `chord(degree, fingers)`. Root sits between E2 and D#3; range is 2 octaves (`N()` degrees).
- **Audio:** `initAudio()` builds bus → clean path / overdrive path (waveshaper → mid boost → cab lowpass) → compressor. `ks(midi)` makes a cached Karplus-Strong buffer; its `playbackRate` corrects the integer-delay tuning error. `playNotes()` damps previous voices (like re-picking a string) and staggers chord notes 16 ms for a strum feel.
- **Tracking:** `loadTracker()` loads MediaPipe HandLandmarker (VIDEO mode, 2 hands, GPU with CPU fallback). `processHands()` sorts hands by mirrored screen x; the strum hand is the one on the chosen side.
  - Note position: palm-to-palm distance ÷ average hand size (wrist→middle MCP) → `setPos()` with EMA smoothing (0.6) + hysteresis (must pass 0.62 of a zone from the current note).
  - Finger count: tip farther from wrist than PIP × 1.12; must be stable for 3 frames.
  - Strum: `track()` detects the strum hand's index tip crossing the string line (`LINE_Y = 0.6` of screen height) with a ±1.5% band; velocity → gain.
- **Touch mode:** pointer events on the canvas; neck half sets the note directly, strum half reuses `track()`.
- **Settings** persist in localStorage key `airgtr`.

## Known gaps / ideas

- Not yet tuned on real devices — thresholds (finger ratio 1.12, strum band, reach range) likely need adjustment.
- String line height is fixed; make it draggable to match the player's stance.
- Picker/fretter assignment by screen side breaks if hands cross over.
- Possible additions: more modes, sustain/palm mute gesture, latency measurement, PWA manifest.

## Testing

Camera needs https or localhost: `npx serve .`. Claude artifact previews block the camera (touch mode only).
