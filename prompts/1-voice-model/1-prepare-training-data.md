# Prepare training data

**Goal:** 20 to 40 minutes of your singing, dry and clean, cut into clips a trainer accepts.

**You need:** recordings of you singing. Sing what you want the model to sing: your full range, loud and soft, the
vowels and the grit you want back.

## Prompt

```
Build a training set for a voice model of my singing from the recordings in <folder>.

- Use dry recordings (no reverb, no backing). If a file has music or reverb, separate the lead and remove reverb
  first; feed the separator STEREO audio, then downmix to mono afterwards.
- Remove silence, clipping, talking, coughs and count-ins. Cut into 3 to 12 second clips at quiet points, never
  mid-note. Peak-normalise each clip; do not compress.
- Leave pitch correction OFF. The model should learn my real voice.
- Report: total minutes kept, minutes thrown away and why, and a list of the 10 worst clips for me to audition.
- Write the set to data/<model name>/ and keep a manifest (source file, start, end) so it can be rebuilt.
```

## Check it worked
- Listen to 20 random clips. One bad clip with music bleed teaches the model to sing the bleed.
- Then run the coverage chart (next prompt) before training.
