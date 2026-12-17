# Air guitar — notes for Claude

Prototype of a camera-controlled air guitar for phones. Everything lives in `index.html` (inline CSS + one classic script wrapped in `{ }`). No build step, no dependencies besides CDN loads.

## How the code is laid out (index.html script)

- **Play modes:** `st.play` = `lead` (UI "Lead", DEFAULT — the user's baseline: notes come from tracked fingers), `solo` (UI "Licks") or `rhythm`. `win()` returns `{base,count,step}`; the note is `zoneRoot(st.i) + off()` where `st.i` is the distance zone.
  - Licks (`solo`): real lead runs built from cells (`PATS[i].cell(c,R,L)` → absolute scale degrees; `n(L)` cells, cycling). 8 licks: scale run (2 oct up/down), threes up, fours up, fours down, sixes down (cascading), repeating triplets, arpeggio sweeps (minor i–VI–VII, major I–IV–V, pentatonic i–III), thirds. `soloPick()` plays the next note; the run never restarts on its own. The note hand's zone root is read only at the START of each cell and held for the cell (`solo.cell`), so jitter can't scramble a group, while moving the hand carries the run up/down the scale cell by cell. Zones: one octave, one per scale note. `soloMoved()`: 3+ scale notes within 0.4 s switches lick (up = next, down = previous); no banner (user: no "gaming" effects). Finger presses shift notes up 1–4 scale steps. No hammer-ons.
  - Lead (`lead`, `st.fing='notes'`): neck position picks the START note, which can be ANY scale note (no fixed blocks: `win()` = one zone per scale note, one octave, step 1); fingers pick the note from there: fist = start note, index/middle/ring/pinky = +1..+4 scale steps (highest pressed wins). Notes may run up to N-1+4 (`top()`). `presses()` measures each finger's curl in 3D (knuckle bend ×0.6 + middle-joint bend) against its "up" pose `lo` (follows lifts at 50%/frame, drifts only 0.1%/frame otherwise so a held finger stays down); pressed > `pressT()` (Finger sensitivity low 24° / med 18° / high 12°), released < 55% of that; 2 stable frames. "Calibrate fingers" records the relaxed grip as `lo` (kept when the hand leaves view). The note that will play is drawn at the note hand. Simulated: scale up/down 0-1-2-3-4-4-3-2-1-0 correct, a finger held 10 s stays down, no false presses from ±3° jitter.
  - Lead, `st.fing='octave'`: one octave of single-note zones; fist = low octave, 3+ fingers = high (2 = keep).
  - Rhythm: full 2 octaves, fingers (counted as extended, tip vs PIP × 1.12) pick chord shapes.
  - `setDeg()` changes the note and, in lead with hammer-ons on, plays it if a pick happened in the last 1.5 s (velocity × 0.85 each time) — so finger changes and position slides after a pick sound as hammer-ons.
  - `drawFrets()` draws the zones in the air along the strum-hand → fretting-hand line.
- **Music:** `MODES` (major, minor, minor pentatonic), `SHAPES` (finger count → intervals in semitones, snapped to the scale via `inScale`), `midiOf(degree)`, `chord(degree, fingers)`. Root sits between E2 and D#3; range is 2 octaves (`N()` degrees).
- **Audio:** each voice has a lowpass at 900 + vel²·6000 Hz, so harder picks are brighter as well as louder. `initAudio()` builds bus → clean path / overdrive path (waveshaper → mid boost → cab lowpass) → compressor. `ks(midi)` makes a cached Karplus-Strong buffer; its `playbackRate` corrects the integer-delay tuning error. `playNotes()` damps previous voices (like re-picking a string) and staggers chord notes 16 ms for a strum feel.
- **Tracking:** `loadTracker()` loads MediaPipe HandLandmarker (VIDEO mode, 2 hands, GPU with CPU fallback). `processHands()` sorts hands by mirrored screen x; the strum hand is the one on the chosen side.
  - Note position: palm-to-palm distance ÷ average hand size (wrist→middle MCP) → `setPos()` with EMA smoothing (0.6; Licks 0.85) + hysteresis (must pass 0.62 of a zone from the current note; Licks 0.56). No time-based restarts anywhere in Licks mode.
  - Finger count (Rhythm / Octave only): tip farther from wrist than PIP × 1.12; must be stable for 3 frames.
  - Picking (camera): no string line. `pickMotion()` measures the strum hand's vertical speed (index+middle tips) in hand-lengths/s and fires at the START of a flick, when speed crosses `SENS[st.sens]` (low 6 / med 4 / high 2.6). A direction reversal re-fires (alternate picking); slowing below 45% re-arms. Simulated: catches 18/19 sixteenths at 140 BPM at 20–30 fps, no false picks from slow movement.
  - Blur fallback: `checkBlur()` crops a box around the strum hand each video frame to 40×40 and measures gradient energy vs a learned sharp baseline. Blur > 0.45 fires a pick (opposite direction to the last) when the tracker missed it; blur > 0.3 also lowers the speed threshold. `fire()` de-duplicates within 60 ms.
  - On-screen: ring flash at the picking hand (blue = blur-triggered) and tuning meters above the panel: pick speed, blur, and in Free mode four finger-curl bars.
  - Touch mode: the control panel is tall; tap the neck in the upper part of the screen (or hide controls).
  - Touch mode still uses the swipe-across string via `track()` at `lineY()` (0.6 of height, but kept 80 px above the controls panel), ±1.5% band.
- **Touch mode:** pointer events on the canvas; neck half sets the note directly, strum half reuses `track()`.
- **Audio unlock (iPhone):** `navigator.audioSession.type='playback'` (Safari 17+) so the silent switch doesn't mute; `unlock()` resumes the context + plays a silent sample inside a tap; any later tap re-unlocks if suspended. Start buttons and the Test sound button play a note so the user can confirm audio separately from tracking. Status shows "Sound is paused: tap the screen" if the context isn't running.
- **Settings** persist in localStorage key `airgtr`.

## Known gaps / ideas

- Not yet tuned on real devices — thresholds (press 18°, pick speeds, reach range) likely need adjustment.
- Blur thresholds (0.45 / 0.25) and baseline learning are untested on real video.
- Ideas not yet built: decouple a cheap per-frame motion check from the slower hand tracker; request 60 fps; vibrato/bends from fretting-hand wiggle.
- Picker/fretter assignment by screen side breaks if hands cross over.
- Planned direction (user): Lead is the groundwork for Licks — play licks, then inversions of those licks depending on where the note hand is on the neck. Lick ideas: user-editable patterns, licks that follow the backing track's chord. Touch mode has no way to press fingers in Licks mode. Jump threshold (3 notes / 0.4 s) untested on camera.
- Possible additions: more modes, sustain/palm mute gesture, latency measurement, PWA manifest.

## Testing

Build label: bump `Build N · date` (status line + intro) on every push so the user can tell if Safari served a cached copy (Pages caches ~10 min). Current: Build 10.

Live build: https://mechaforce.github.io/airguitar/ (GitHub Pages from `main`). After every push, post this link in the reply so the user can open it on their phone.


Camera needs https or localhost: `npx serve .`. Claude artifact previews block the camera (touch mode only).
