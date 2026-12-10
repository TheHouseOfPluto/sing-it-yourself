# Match effects to a reference

**Goal:** your dry vocal sitting in the track the way the AI singer's did, with knobs to take it somewhere else.

**The whole chain, stage by stage, with how each part is measured:** `reference/effects.md`. Give it to your agent with this prompt.

## Prompt

```
Write build/fx_match.py: fit an effects chain so my dry vocal sounds like a reference vocal (the guide stem).
Measure each effect on the reference directly:
  chain       high-pass 80 Hz -> de-esser -> compressor -> EQ -> reverb (stereo) -> level
  compressor  grid search so my short-term loudness distribution (50 ms, 10th to 95th percentile) matches
  EQ          linear-phase, long-term tone moved onto the reference's (third-octave, within 12 dB)
  reverb      wherever the reference's voice stops abruptly (over 12 dB drop within 60 ms) the tail is pure effect:
              its slope per band gives the decay time, its level against the held voice gives wet/dry, a bump at a
              tempo-synced delay gives an echo. Render as band-wise decaying noise, decorrelated left/right.
Save the fitted values per section, and separate user knobs on top (reverb level in dB, length, width) that default
to the fit. Print the values in plain words.
```

## Check it worked
- The fit copies the AI track's reverb, which is usually a lot. The author's own settings average about 10 dB
  under the fit and three-quarters of its length and width.
- "Air" is a boost up high (10 kHz and above); "warmth" is the low-mids (150 to 400 Hz). Ask for them by name.
