# Clean conversion

**Goal:** the AI singer's performance in your voice, without the robotic artifacts of the default recipe.

Most "AI voice sounds bad" comes from three things, in this order: reverb and backing vocals in the input, a broken
pitch line, and index settings. See `reference/recipes.md` for what each step fixes.

**Why dry, how to get there, and how to prove the model was really given the dry file:** `reference/dry-input.md`.

## Prompt

```
Convert song/guide_vocal.wav to my voice with model <name>, using the clean recipe:

1. Input: lead only, then reverb removed.
   - lead: a karaoke-split model (mel_band_roformer_karaoke) on the STEREO stem
   - reverb: a de-reverb model (dereverb_mel_band_roformer) on the STEREO lead. On mono it silently does nothing.
   - downmix to mono only after both.
2. Pitch line: track the dry lead, then repair it instead of trusting the tracker:
   - per sung run: 150 ms median; any frame more than 6 semitones from that median takes the median's value;
     then a 50 ms median and a 50 ms average
   - report jumps over 5 semitones within 10 ms, per sung minute, before and after
3. Convert with the repaired pitch line fed in from a file (if the front end has no option for that, add one),
   index weight 0, consonant protection 0.5, volume envelope 0.5, no transposition.
4. Also render the naive version (raw stem, tracker pitch, index 0.75, protect 0.33) so I can hear the difference.
5. Measure both against the dry lead in 6-second windows: wrong notes (sung frames over a semitone from the
   repaired line), lost notes (sung frames with no pitch in the output), sound where the lead is silent.
6. Prove the input was dry: compare reverb-tail level after abrupt phrase ends in the stem and in the dry lead, and
   report output level where the dry lead is silent. Write a manifest beside each conversion (input file, pitch-line
   file, model, checkpoint, settings).
7. Level-match everything and give me a page with the source, naive and clean, per section.
```

## Check it worked
- Listen dry first, then with effects and the music in. Air and slight roboticness can hide in a mix; wrong notes do not.
- Phrases above your trained range will still fail. That is the coverage chart's job, not a settings problem.
