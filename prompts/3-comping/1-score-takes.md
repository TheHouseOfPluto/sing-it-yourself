# Score takes

**Goal:** rank every take of every line, so you audition the top three and not all twenty.

## Prompt

```
Write build/take_score.py. For each line of <section> and each take, measure against the guide vocal:
  notes   share of sung frames on the guide's note (octave-folded, within half a semitone)
  cents   median pitch distance to the guide
  timing  loudness-envelope lag to the guide in ms, after removing the take's overall offset
  sung    share of the guide's sung frames the take also sings (catches skipped or cut-off words)
  key     share of my sung frames within 30 cents of a note of the song's scale
score = notes - |timing|/400 - max(0, 0.85 - sung)

Pick one take per line with the joins weighed in: changing take between lines costs 0.03, and 0.06 at a tight
mid-phrase split, so takes only change where the gain is real. Write picks.json with the pick and the top 3 per
line. If I edit picks.json, my picks win over the scores.
Splice the comp with joins at the quietest point between lines, 20 ms equal-power crossfades.
```

## Check it worked
- The score ranks pitch and timing. It cannot rank feeling or tone; that is why the picker exists.
- A take that scores well but skips a word should be near the bottom. If not, the `sung` term is not working.
