# Similarity score

**Goal:** a number for "how close is my real voice to the target", per word, so the search has something to climb.

The target is the version you like (for example your Path 1 comp). It is only listened to.

## Prompt

```
Write build/pure_score.py: similarity 0 to 100 between my vocal and a target vocal, per word and per section.

Per word (target word plus or minus 60 ms, my audio on the same clock):
  timbre  mean distance between the two words' mel-cepstra (MFCC 1-24, dB scale) along a DTW path
          -> 100 * exp(-d / K)        choose K so two of my own takes of a word score about 85
  pitch   median |cents| over frames both sing, octave-folded        -> 100 * exp(-cents / 40)
  timing  median offset of the DTW path from the diagonal, in ms     -> 100 * exp(-ms / 40)
  level   correlation of the two 10 ms loudness curves               -> 100 * max(0, r)
  score = 0.40 timbre + 0.25 pitch + 0.20 timing + 0.15 level
Section score = word scores weighted by word length.
Print a table per section and list the ten lowest words with the part that drags each one down, in plain words
I can act on ("flat by 40 cents on every take", "sung 80 ms shorter than the target").
Pronunciation and delivery measures are optional extras (prompt 4 in this folder); design the score so they can be
added as extra columns later without changing these four parts.
```

## Check it worked
- Score a take against itself (100) and against a different take of the same line (the realistic ceiling).
- Timbre has the smallest spread of the four parts, so the score cannot rank delivery. See prompt 4 in this folder.
