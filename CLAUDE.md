# Air guitar — notes for Claude

Prototype of a camera-controlled air guitar for phones. Everything lives in `index.html` (inline CSS + one classic script wrapped in `{ }`). No build step, no dependencies besides CDN loads.

## How the code is laid out (index.html script)

- **Play modes:** `st.play` = `solo` (UI "Licks", default), `lead` (UI "Free") or `rhythm`. `win()` returns `{base,count,step}`; the note is `zoneRoot(st.i) + off()` where `st.i` is the distance zone.
  - Licks (`solo`): each pick plays the next note of the current pattern (`soloPick()`); the pattern never restarts on its own. Zones are one octave, one per scale note (`win()` count L+1, step 1), and every note is built from the CURRENT zone root, so small hand moves carry the lick up/down the scale mid-run. `soloMoved()` keeps a 0.4 s zone history: a move of 3+ scale notes within it switches pattern (up = next, down = previous) with a big banner. `PATS` has 11 patterns (run up & back, groups of 3, fours down, sixes, thirds zigzag, triad sweeps, octave cycle, pedal tone, neo-classical, trills, blues phrase); chips also select one. Patterns return absolute scale degrees from root d (`tri()` maps snapped triads back to degrees). Finger presses (same `presses()` as Free) shift notes up 1–4 scale steps live. No hammer-ons.
  - Free (`lead`, `st.fing='notes'`): positions 2 scale steps apart; fingers stay in a loose fist and each PRESS adds a step (index +1 … pinky +4, highest pressed wins). `presses()` measures each finger's curl in 3D (knuckle bend ×0.6 + middle-joint bend, from MediaPipe x/y/z) against its own least-curled recent pose (`lo`, follows lifts instantly, drifts 0.4%/frame otherwise); > 18° = pressed, < 10° = released; 2 stable frames. Baselines reset if the hand is gone > 1 s. Simulated: a 15° per-joint curl registers, no false presses from ±3° jitter.
  - Free, `st.fing='octave'`: one octave of single-note zones; fist = low octave, 3+ fingers = high (2 = keep).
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
  - Touch mode still uses the swipe-across string via `track()` at `lineY()` (0.6 of height, but kept 80 px above the controls panel), ±1.5% band.
- **Touch mode:** pointer events on the canvas; neck half sets the note directly, strum half reuses `track()`.
- **Audio unlock (iPhone):** `navigator.audioSession.type='playback'` (Safari 17+) so the silent switch doesn't mute; `unlock()` resumes the context + plays a silent sample inside a tap; any later tap re-unlocks if suspended. Start buttons and the Test sound button play a note so the user can confirm audio separately from tracking. Status shows "Sound is paused: tap the screen" if the context isn't running.
- **Settings** persist in localStorage key `airgtr`.

## Known gaps / ideas

- Not yet tuned on real devices — thresholds (press 18°, pick speeds, reach range) likely need adjustment.
- Blur thresholds (0.45 / 0.25) and baseline learning are untested on real video.
- Ideas not yet built: decouple a cheap per-frame motion check from the slower hand tracker; request 60 fps; vibrato/bends from fretting-hand wiggle.
- Picker/fretter assignment by screen side breaks if hands cross over.
- Lick ideas: user-editable patterns, licks that follow the backing track's chord. Touch mode has no way to press fingers in Licks mode. Jump threshold (3 notes / 0.4 s) untested on camera.
- Possible additions: more modes, sustain/palm mute gesture, latency measurement, PWA manifest.

## Testing

Build label: bump `Build N · date` (status line + intro) on every push so the user can tell if Safari served a cached copy (Pages caches ~10 min). Current: Build 7.

Live build: https://mechaforce.github.io/airguitar/ (GitHub Pages from `main`). After every push, post this link in the reply so the user can open it on their phone.


Camera needs https or localhost: `npx serve .`. Claude artifact previews block the camera (touch mode only).
