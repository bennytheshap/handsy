# Handsy

Play pop chords with your hands, entirely in the browser (no server).

Open `index.html` in Chrome (or run `python3 -m http.server` and visit http://localhost:8000), click **Start**, and allow camera access.

- **Right hand** — fingers up selects the chord: 1 = C (I), 2 = G (V), 3 = Am (vi), 4 = F (IV), 5 = Dm (ii). A fist means silence. Tilt it more than 30° to the left to switch to C minor: 1 = Cm (i), 2 = Gm (v), 3 = Ab (VI), 4 = Fm (iv), 5 = Bb (VII). Keep it upright (or tilted right) for C major, the default.
- **Left hand** — tilt it left or right to shift down or up by up to 2 octaves. Raise or lower it to change the volume (about three-quarters of the way up the frame = loudest, near the bottom = silent). If it's not visible, chords play in octave 4 (the middle) at 75% volume.
- **Sound** dropdown (top left) picks a synth style: Mellow Pad, Electric Piano, Blues Organ, Overdrive Rock or 80s Brass. Your choice is remembered.
- Keys: `H` swaps left/right if they're detected backwards, `M` mutes.
- Press `W` to show a live waveform along the bottom of the screen (off by default); press `W` again to hide it.

Hand tracking uses MediaPipe Hand Landmarker (loaded from a CDN). Sound is synthesized with Web Audio (oscillators, FM, drive, tremolo, filters and reverb).
