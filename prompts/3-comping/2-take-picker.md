# Take picker

**Goal:** a page where you audition takes line by line in the song, pick, and hear the comp with tuning and effects.

**Full layout, control by control, with the reasons:** `tools/take-picker.md`. Give that page to your agent with this prompt.

## Prompt

```
Build a local web page, the take picker, on top of take_score.py.

- One row per line of the section; each take is a button coloured by score, top 3 marked.
- Click plays that take for that line WITH the instrumental, starting a bar early. A/B key flips between two takes
  at the same position. Solo, guide on/off, and separate voice and music volume.
- Picking a take saves picks.json and re-splices straight away.
- "Process" renders the comp with gentle pitch correction and the effects chain, in the background.
  Pitch correction: each sung note moves as a whole toward the guide's note when that is within 75 cents, else the
  nearest scale note; vibrato, slides, breaths and consonants untouched; strength per section and per line.
- Per line: volume, tuning strength, reject. Per section: reverb level, reverb length, width, saved to a file.
- AI-model renders can be loaded as extra takes, cut and level-matched the same way, each model in its own colour.
- A "phone speaker" toggle (band-limit, mono) to check the vocal survives small speakers.
- Every rebuild keeps the previous comp, with an Undo button.
```

## Check it worked
- Pick with the music on. A take that sounds best solo is often not the one that sits best.
- You don't sound the way you think you do: your skull adds low end only you hear. Judge the recording, not memory.
