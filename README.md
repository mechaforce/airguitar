# Air guitar

A camera-controlled air guitar that runs in a phone browser. Prop the phone up, step back, and play.

- **Strum hand:** flick up or down anywhere — no line to hit. A note fires at the start of each quick flick; harder flicks are louder and brighter. A motion-blur detector catches strokes too fast for the hand tracker. Pick sensitivity is adjustable.
- **Fretting hand:** distance to the strum hand picks the note on the scale (closer = higher, two octaves). Distance is measured in hand-lengths, so it works near or far. "Calibrate reach" records your full arm stretch.
- **Licks mode (default):** each flick plays the next note of a pattern, at your own rhythm, so you can jam along to music. 11 patterns: run up & back, groups of 3, fours down, sixes, thirds zigzag, triad sweeps, octave cycle, pedal tone, neo-classical, trills, blues phrase. Move your note hand a little and the lick keeps going, following you up and down the scale; jump far up or down the neck to switch to the next or previous pattern. Press a finger (index…pinky) to shift notes up 1–4.
- **Free mode:** keep a loose fist like on a real neck and press fingers down: index, middle, ring, pinky step up the scale from the hand's position. Pressing right after a pick plays a hammer-on.
- **Rhythm mode — fingers for intervals:** fist = single note, 1 finger = + 3rd, 2 = power 5th, 3 = triad, open hand = 5th + octave. Intervals snap to the chosen scale.
- **Settings:** 12 keys; Major, Minor, Minor pentatonic; left- or right-hand strum; clean or overdrive tone.
- **Touch mode:** works without a camera (drag on the neck side, swipe across the string on the other).

## Run it

The camera needs https (or localhost).

- **Phone:** enable GitHub Pages (Settings → Pages → deploy from `main`, root), then open `https://mechaforce.github.io/airguitar/`.
- **Local:** `npx serve .` and open `http://localhost:3000`.

On iPhone, turn off the silent switch or web audio stays muted.

## Tech

Single file, no build step.

- Hand tracking: [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) (`@mediapipe/tasks-vision@0.10.14` from jsDelivr, model from Google Storage)
- Sound: Karplus-Strong plucked string synthesized per note with Web Audio, optional waveshaper overdrive
