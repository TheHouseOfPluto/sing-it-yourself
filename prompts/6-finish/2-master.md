# Master the song

**Goal:** a release file at a sensible loudness that still breathes. Or the knowledge that you should pay someone.

## Prompt

```
Master render/<mix>.wav. First measure and tell me, in plain words: loudness (LUFS), true peak, loudness range,
tone in bands against <a reference track I like, path>, stereo width per band, and whether the bass is mono.

Then propose a chain and explain each step: tone corrections as broad, gentle bands (check 560-1000 Hz, where
AI-generated mixes often honk); bass in mono below 120 Hz; a light compressor (about 1.5:1); a fixed gain; a
limiter with 4x oversampling and peaks under -1 dB true peak. Aim at about -14 to -11 LUFS, and aim tone and width
at the reference, not its loudness.

Do not use automatic loudness normalisation as the mastering step: it rides the level and flattens the song.
Check the snare still pops after the limiter (compare its attack before and after). Make two or three versions
of different strength, loudness-matched, on one page for me to A/B.
```

## Check it worked
- Compare at matched loudness or the louder one always wins.
- Master the full mix file. Rebuilding a song from separated stems and mastering that loses the glue.
