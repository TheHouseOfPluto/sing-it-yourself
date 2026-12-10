# Cut takes out of a loop recording

**Goal:** record a section 10 to 20 times in one go (loop record in your DAW), then get every pass as its own
clip on the song's clock.

## Prompt

```
I recorded <section> as one long file of repeated passes: rec/raw/<file>. Cut it into takes.

- Slide the guide vocal's loudness envelope for this section along my recording; each pass is a peak in the
  correlation. Report how many passes you found and each one's offset.
- Write each take as rec/takes/<section>/takeNN.wav, timed to the song: section start minus 1 second to section end
  plus 1 second, so every take lines up sample for sample with the instrumental.
- Level-match takes to each other on sung frames. Keep the raw file untouched.
- Flag passes that are incomplete, that start late, or where I stopped singing.
```

## Check it worked
- Play any take with the instrumental from the section start. It should be in time without nudging.
- A missing pass usually means you talked or laughed through it; the tool should say so, not guess.
