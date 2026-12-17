# Air guitar

A camera-controlled air guitar that runs in a phone browser. Prop the phone up, step back, and play.

- **Strum hand:** flick up or down anywhere — no line to hit. A note fires at the start of each quick flick; harder flicks are louder and brighter. A motion-blur detector catches strokes too fast for the hand tracker. Pick sensitivity is adjustable.
- **Fretting hand:** distance to the strum hand picks the note on the scale (closer = higher, two octaves). Distance is measured in hand-lengths, so it works near or far. "Calibrate reach" records your full arm stretch.
- **Lead mode (default):** neck position picks the note you start from, any note in the scale; your fingers pick the note from there. Fist = the start note, then index, middle, ring, pinky = the next 4 scale notes, so you can play scales from any note. Each flick plays the note your fingers hold; pressing right after a pick plays a hammer-on. "Calibrate fingers" and finger sensitivity help tune it to your hand.
- **Licks mode:** each flick plays the next note of a real lead run, at your own rhythm, so you can jam along to music. 8 runs: scale run, threes up, fours up, fours down, sixes down, repeating triplets, arpeggio sweeps, thirds. Move your note hand and the run follows up and down the scale (applied at the start of each note group, so phrases stay intact); jump far up or down the neck to switch runs. Press a finger (index…pinky) to shift notes up 1–4.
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
