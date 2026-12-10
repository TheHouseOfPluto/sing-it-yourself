# Every measurement in one place

## Conversion quality (model output against the dry lead)
- **wrong notes**: sung frames more than a semitone from the repaired pitch line
- **lost notes**: sung frames where the output has no pitch
- **sound in silence**: output above the floor where the lead is silent
- **speech sounds changed**: phoneme recogniser on source and output (weak on sung vowels)

## Take score (your take against the guide, per line)
`score = notes - |timing ms|/400 - max(0, 0.85 - sung)`
- notes: share of sung frames within 50 cents of the guide's note, octave-folded
- sung: share of the guide's sung frames you also sing
- join price when choosing: 0.03 between lines, 0.06 at a mid-phrase split

## Similarity (your real voice against a target, per word)
`score = 0.40 timbre + 0.25 pitch + 0.20 timing + 0.15 level`
- timbre: `100 * exp(-d/K)`, d = MFCC 1-24 distance along a DTW path
- pitch: `100 * exp(-cents/40)`; timing: `100 * exp(-ms/40)`; level: `100 * max(0, r)` of 10 ms loudness curves

## Pronunciation (optional add-on)
The similarity score works without this. Add it when a word sounds wrong though pitch and timing measure fine.

Distance between phoneme probabilities (20 ms frames) of target and take, per word, read against the distance
between two of your own takes of the same word (the noise floor).

## Delivery
- grit: harmonics-to-noise ratio, dB
- push: 2-5 kHz over 200 Hz-1 kHz, dB

## Artifacts
- click: 2-12 kHz up more than 12 dB within 3 ms; dropout: more than 15 dB down for 15-80 ms inside a word;
  buzz: pitch jump over 4 semitones between frames

## Using the numbers as coaching
Every measure above also answers "why isn't my take working?". `guides/coaching.md` maps each one to what it usually
means and what to try at the next session.

## What nothing here measures
Tone, likeness to you, and whether it moves anyone. Those are yours.
