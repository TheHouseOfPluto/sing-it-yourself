# Real-takes engine

**Goal:** build a section from your own recordings, shaped toward the target with signal processing only.

## Prompt

```
Write build/pure_engine.py. Input: my takes of <section>, and a target vocal on the same clock. Output: a comp made
only from my recordings. No voice model and no neural vocoder may write audio.

Rules built into the plan (each one is a glitch I already had):
1. Units are breath phrases: stretches of the target between real silences, found from the AUDIO, not from lyric
   lines or word timings. One take per phrase by default; joins only in silence.
2. Timing: one DTW per phrase (MFCC + loudness + onsets, within 0.35 s), the offset curve smoothed (150 ms),
   local stretch limited and smoothed, no jumps. Rendered with rubberband, formants kept.
3. Pitch: the target's line copied onto my voice with PSOLA, octave-folded to my register. Ignore pitch-tracker
   misreads in the target, smooth the correction over 50 ms, ease it in over 80 ms at each vowel start, leave
   unvoiced sounds alone.
4. Level: follow the target's loudness shape inside vowels only, within 6 dB. Never boost consonants.
5. Tone: one static EQ toward the target's long-term spectrum, third-octave, within 6 dB.
Choose takes per phrase by the similarity score, with a price for changing take.
After every render run the artifact check and refuse to call a section done while it reports anything.
Each stage has a strength from 0 to 1, overridable per word.
```

## Check it worked
- Listen dry before effects. Clicks at joins and a "bubbly" consonant mean a rule above is being broken.
- If a word still sounds wrong, it is usually the take, not the processing. Go to the word picker.
