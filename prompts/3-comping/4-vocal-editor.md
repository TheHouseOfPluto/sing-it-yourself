# Vocal editor

**Goal:** fix one note or one late word by hand, without opening a DAW.

**Full layout, control by control, with the reasons:** `tools/vocal-editor.md`. Give that page to your agent with this prompt.

## Prompt

```
Build a local web page, the vocal editor, working on a section's tuned comp.

- Piano-roll view: my pitch curve, the notes found in it, the guide's curve faintly behind, the waveform and words.
- Drag a note up or down (snaps to the scale, hold a key for free). Drag a note's edge or a word to move timing.
  Per note: flatten, vibrato amount.
- Preview plays the edited stretch, optionally with effects and music. Pitch and time changes use rubberband with
  formants kept.
- Edits are saved as a list (edits.json) and re-applied on every rebuild of the section; "Apply" re-renders the
  section in the take picker so effects, doubles and song renders pick them up.
- A switch for automatic tuning per section that keeps every note I moved where I put it.
```

## Check it worked
- Move a note a third up and preview: the voice should stay yours, not turn chipmunk. If it does, formants are off.
- Extreme shifts sound artificial however they are done. Past about 3 semitones, pick another take.
