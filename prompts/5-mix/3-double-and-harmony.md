# Double and harmony

**Goal:** a real double-track from your spare takes, and harmonies that follow what the backing vocal sings.

## Prompt

```
Double: for each line pick the good take that sings it most like the lead (not the lead's take). Time-warp it onto
the lead with DTW on MFCC plus loudness inside each line, local stretch between 0.5x and 2x, so consonants land
together. Tune it like the lead. Mix it under the lead with its own level and a width control.

Harmony: track the backing-vocal stem and the guide lead. Every 10 ms where the backing sings, take the interval
between backing and lead (not octave-folded: a tenth above stays up there). Split my lead into notes; give each
note the interval used most during it (at least 30% of the note covered), snapped to the key, never a unison or a
second (move those to the nearest third). Produce the harmony by pitch-shifting my own vocal with formants kept,
audible only on harmony notes while I am voicing, with 40 ms fades. Report the intervals chosen per line.
```

## Check it worked
- Solo lead plus double: it should sound like one thicker voice, not two people slightly apart.
- Shifts beyond a fourth sound processed. For those, sing the harmony.
