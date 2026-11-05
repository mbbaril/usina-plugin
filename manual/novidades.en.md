# What's new in alpha.2

[Português](novidades.md) · [Manual](README.en.md)

New since alpha.1: a tape recorder, six new rack effects and three experimental touch surfaces. Names in capitals are
the ones on screen.

## THE RECORDER (REC tab)

Four independent tapes and a fifth, MIX, that records the sum of the others.

- **Source:** each tape records LIVE (what Usina outputs), SYNTH (the synth only), INPUT (the audio input) or MIX.
- **REC, PLAY, DUB:** record, play, or record over what is on the tape (FEEDBACK sets how much of the old stays).
- **START and END:** the stretch that plays. With LOOP, it repeats.
- **SPEED:** from 2x down to almost stopped (1/1024x), and a full stop at the end of its travel; **REV** plays backwards.
- **SLEW, MOTOR, BRAKE:** the tape's inertia. SLEW smooths speed changes; MOTOR is how long the tape takes to reach
  speed; BRAKE, how long it takes to stop (up to 30 s).
- **Your hand on the tape:** click the tape to stop it; drag to move it; hold the button and it stays where it is.
- **Length:** 30 s to 30 min per tape. Long tapes use memory: about 23 MB per stereo minute at 48 kHz.
- **RETRO:** a recorder that is always listening. GUARDAR (save) keeps the last minutes; MARCA (mark) notes a moment. On by default in
  the Standalone only; in the plugin, turn it on when you want it.
- **Where the files go:** exported recordings in `Documents\Usina\Takes`; a session's tapes in
  `Documents\Usina\Sessions`, back when the project is reopened.
- **In the matrix:** each tape's START, END, SPEED, SLEW, MOTOR, BRAKE, FEEDBACK, LEVEL and PAN are modulation targets.

## New rack effects

### FREQ SHIFT
Moves every frequency of the sound by the same amount in Hz (not in semitones). Harmonics stop being multiples of
each other: the sound turns metallic, inharmonic. With feedback, frequencies spiral up or down.

### COMB
A comb filter tuned to a note or a frequency: the sound takes the comb's pitch. With high feedback it rings by itself;
two extra combs (tuned at intervals) thicken the chord.

### RESONATOR
Objects the sound sets ringing: choose the structure and the material, the tuning or the chord. The excitation (DRIVE,
LOW CUT, HARDNESS, TRANSIENT, HIT) sets how the sound strikes them. FREEZE holds what is ringing. Good for voice,
samples and drums.

### CIRCUITO
A mixing desk with its outputs patched back into its inputs: four loops that play by themselves, with no input.

- **Each loop:** GAIN (above 100 % it sings; below, it dies away), MID (the pitch it tends to sing), DELAY (the loop's
  length) and INSERT (how much of it goes through the effects inside).
- **Shared:** TOPOLOGY and CROSS (how and how much the loops feed each other), DRIVE and ASYM (the saturation), FOCUS and
  TILT (each loop's filter), EXCITE (the input sound playing the loops), SPREAD, MIX and LEVEL.
- **INSIDE 1–3:** three rack effects inside the loop. ON is each one's pedal; EDIT opens the effect's panel
  ("< CIRCUITO" goes back). SWITCH sets how the pedal cuts: HARD, at once (the loop jumps); BUFFER, a 10 ms ramp.
- **In the drawing:** click a loop for MUTE (red); Alt+click for SOLO (cyan).
- **The lights:** CANTA (sounding, glowing with its level), QUIETO (silent, ready to sing), PRECISA (no way to sing on
  its own: raise GAIN above 100 %, use CROSS with a singing loop, or EXCITE with an input).

### CORRENTE
The sound going through an old, dying electrical device: radio, oxidised contact, dry capacitors, valve, transformer,
supply, torn speaker, motor. Each fault has its knob, in its stage's column.

- **AGE** ages everything; **DECAY** ages the device while it plays; **SEED** picks which device; **REPAIR** is the
  slap on the case (hold it).
- **In the drawing:** click a stage to MUTE that fault.

### BANCO
Band-pass filters in parallel, in three modes:

- **FIXED:** twelve bands from 63 Hz to 10 kHz, each with its level (a fixed filter bank).
- **FREE:** six band-passes with their own FREQ and level.
- **VOWEL:** five formants that VOWEL moves through A, E, I, O, U: the sound speaks.

SHIFT moves every band together (in VOWEL, the size of the mouth); Q goes from wide to singing; SPREAD spreads the
bands in stereo. The bands, the frequencies, VOWEL and SHIFT are in the matrix.

### Where each effect lives
An effect exists in one place only: choosing it in a slot (or inside CIRCUITO) takes it from where it was.

## Experimental surfaces (PLAY tab)

Ways to play beyond the keyboard. They are **experimental**: their behaviour may change.

- **FITAS (ribbons):** two touch ribbons. Slide to change the note; the ÍMÃ (magnet) pulls toward the scale's notes. The
  second can be NOTES (another voice) or INDEX (the first one's timbre).
- **PLACA (plate):** a sheet of material. Across, the note; from the centre (dark) to the rim (bright), the timbre.
  Pressing is a strike (its force is how fast the pointer arrives); dragging while held is a bow; holding still with
  a tremble is a breath.
- **THEREMIN:** through the camera. The right hand sets the pitch, the left the volume; how open the hand is changes
  the timbre. When it starts, step out of the frame for a second so it learns the background. Detection depends on the
  light and the background: calibrate where you play (RECALIBRATE).
  - **The camera only turns on when you ask.** The picture is never recorded or sent: only the hands' numbers exist.
    A red light, "CÂMERA LIGADA", shows in the footer in every tab while it is open. Closing the editor closes the
    camera. (No camera on Linux for now.)
