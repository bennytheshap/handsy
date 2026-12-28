# Handsy

Play pop chords with your hands, entirely in the browser (no server).

Open `index.html` in Chrome (or run `python3 -m http.server` and visit http://localhost:8000), click **Start**, and allow camera access.

- **Right hand** — fingers up selects the chord: 1 = C (I), 2 = G (V), 3 = Am (vi), 4 = F (IV), 5 = Dm (ii). A fist means silence.
- **Left hand** — tilt it left or right to shift down or up by up to 2 octaves. Raise or lower it to change the volume (near the top of the frame = loudest, near the bottom = silent). If it's not visible, chords play in octave 4 (the middle) at 75% volume.
- **Sound** dropdown (top left) picks a synth style: Mellow Pad, Electric Piano, Blues Organ, Overdrive Rock or 80s Brass. Your choice is remembered.
- Keys: `H` swaps left/right if they're detected backwards, `M` mutes.

Hand tracking uses MediaPipe Hand Landmarker (loaded from a CDN). Sound is synthesized with Web Audio (oscillators, FM, drive, tremolo, filters and reverb).
