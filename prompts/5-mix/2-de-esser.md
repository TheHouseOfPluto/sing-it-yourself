# De-esser

**Goal:** tame harsh s, sh and z sounds without dulling the voice.

## Prompt

```
Write build/deess_smart.py.
- Per 5 ms frame: how sibilant it is (0 to 1) from energy at 4-14 kHz against 150 Hz-3 kHz, and how far the hiss
  sits above my nearby vowels beyond a threshold.
- Turn down only those frames, and inside them mostly the harshest frequency bins, up to a maximum cut.
- Vowels and the bright top of the voice are left alone.
- One amount control from 0 to 2, and a report listing each sibilant found with its time and the cut applied.
Run it at the end of the effects chain, after compression (compression brings the hiss up).
```

## Check it worked
- Listen for a lisp. If "s" turns into "th", the amount is too high.
- Voice models often exaggerate sibilants; check Path 1 renders with this before blaming the mix.
