# Pronunciation and delivery

**Goal:** measure the two things the similarity score misses: which sounds you sing, and how hard you sing them.

Optional. The real-takes tools work without it. Add it when words sound "not right" though pitch and timing are
fine, or when you want the agent to coach your pronunciation (`guides/coaching.md`).

## Prompt

```
Add two measurements to the real-takes tools.

Pronunciation: run a phoneme recogniser (wav2vec2 espeak phoneme model) on the target and on each of my takes; it
gives a probability per IPA phoneme every 20 ms. Per word report what it hears the target sing, what it hears me
sing, and the distance between the two (0 same, 1 nothing in common), next to the distance between two of my OWN
takes of that word: a gap no bigger than that is noise. It only listens; nothing it produces goes into the audio.
It was trained on speech, so say where long notes or rasp make it unreliable.

Delivery: per word and take, grit (harmonics-to-noise ratio, dB) and push (energy at 2-5 kHz over 200 Hz-1 kHz,
dB). Pick one take per word by: distance of grit and push from the target's, longer words weighted more, plus a
little for a lower similarity score, plus a price for changing take (small across silence, large inside a phrase).
Leave out takes that sing a different note there.

Show both in the word picker as extra columns, and offer "delivery first" as an alternative set of picks.
```

## Check it worked
- Sing one word two ways on purpose ("sorry" with a hard r, then without). The pronunciation distance should
  separate them clearly; if not, the measure is not reading your singing.
- A singing accent is a choice. Decide it per song and pick takes that agree with each other.
