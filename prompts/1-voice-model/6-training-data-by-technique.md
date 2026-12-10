# Training data by technique, not only by pitch

**Goal:** a model that can sing the way the song is sung: clean, breathy, gritty, screamed. A model trained only
on clean singing turns a gritty word into mush ("a roast" for "arose"), however good the settings are.

Do the pitch coverage chart first (`2-coverage-chart.md`). This adds the second axis.

## Prompt

```
Build a pipeline that turns everything I have sung into a balanced training set, and tells me what to record next.

1. Ingest anything I sing: full takes, karaoke sessions, warm-ups. Cut each recording into phrases at the silences.
   It does not need to be a structured take of a song.
2. Technical checks: reject clipping, background noise, room reverb (training data must be dry), backing-track
   bleed and headphone spill. Report what was rejected and why.
3. Label technique, and keep the labels: tag each phrase as clean, breathy, grit, scream or fry, from measures of
   how noisy and rough the voice is (harmonics-to-noise, spectral tilt, pitch stability).
4. Remove faults: voice breaks and cracks (sudden pitch flips or dropouts in the middle of a note), coughs,
   laughs, talking, false starts, mouth clicks.
5. Balance: choose clips toward a target mix of pitch x technique. Cap any one song or session so its mic and room
   do not dominate.
6. Chart it: seconds per note, stacked by technique, with the song I want to convert overlaid. Then tell me in one
   line what to record next, for example "short on G4-C5 clean singing and on high grit".

Do NOT select training clips by how close they are to the guide singer. That suits comping, but the model is
learning MY voice: a take that phrases differently or sits off the guide's melody is still good training data.

Step 4 is the hard one: measurement alone cannot reliably tell a crack from intended grit. Build a small labelling
page that plays a clip and lets me tag it keep / crack / grit / scream. About 200 tags is enough to tune the
thresholds; after that the pipeline runs on its own and I only spot-check.
```

## Check it worked
- The chart should explain your failures: thin bars where the model garbles words.
- Sing songs, not scales, and don't just talk for 20 minutes. Karaoke of songs outside your own catalogue adds
  variety a single project never will.
- Keep each model version. A model is its training data plus how long it trained, so an older set sometimes sings
  a word better than the newer one.
