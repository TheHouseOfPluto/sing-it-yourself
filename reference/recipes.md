# Conversion recipes, from naive to clean

All with RMVPE pitch and no transposition. Each row changes one thing.

| Recipe | Input | Pitch line | Index | Protect | Volume envelope |
|---|---|---|---|---|---|
| 1 naive | vocal stem as it comes | tracker | 0.75 | 0.33 | 1 |
| 2 dry input | lead only, reverb removed | tracker | 0.75 | 0.33 | 1 |
| 3 settings | lead only, reverb removed | tracker | 0 | 0.5 | 0.5 |
| 4 clean | lead only, reverb removed | two passes, repaired and smoothed | 0 | 0.5 | 0.5 |

What each step fixed, measured on nine songs in 6-second windows:

- **Dry input** stops the model singing the reverb and the backing vocals. With the raw stem the output had sound
  in 23% to 57% of the frames where the lead was silent; with the dry lead, none.
- **Dry input alone does not fix notes**: better in three songs, level in one, worse in five.
- **The repaired pitch line fixes notes**: wrong or lost notes down by a third to two thirds in six songs, 12% to
  23% in the other three. The raw tracker line jumped more than 5 semitones within 10 ms 25 to 95 times per sung
  minute; repaired, 0 to 3.
- **Nothing fixes notes above the trained range.** See the coverage chart prompt.

Pitch-line repair, per sung run of at least 50 ms, in cents: 150 ms median; frames more than 600 cents from it take
the median's value; then a 50 ms median and a 50 ms moving average.

Separation models used: `mel_band_roformer_karaoke_aufr33_viperx` (lead only) and
`dereverb_mel_band_roformer_anvuew` (reverb), both on stereo.
