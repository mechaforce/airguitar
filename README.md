# Air guitar

A camera-controlled air guitar that runs in a phone browser. Prop the phone up, step back, and play.

- **Strum hand:** your index fingertip crossing the glowing string plays a note. Down and up strums both count; faster swipes are louder.
- **Fretting hand:** distance to the strum hand picks the note on the scale (closer = higher, two octaves). Distance is measured in hand-lengths, so it works near or far. "Calibrate reach" records your full arm stretch.
- **Lead mode (default):** built for runs and solos. Distance covers one octave in big zones, drawn as "frets" in the air between your hands. Fist = low octave, open hand = high octave. Hammer-ons: change notes within 1.5 s of a pick and the new note sounds without picking.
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
