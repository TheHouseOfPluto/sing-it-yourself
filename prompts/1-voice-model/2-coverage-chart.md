# Training coverage chart

**Goal:** see which notes your model will have heard. A model cannot sing a note it was barely shown: the top of a
chorus cracks or goes airy when the training set has seconds, not minutes, up there.

## Prompt

```
Chart what my training set covers.

1. Track pitch on every clip in data/<model name>/ (RMVPE, 10 ms frames, sung frames only).
2. Draw a histogram: seconds sung per semitone, note names on the axis.
3. Track the guide vocal of the song I want to convert, and overlay its histogram on the same axis.
4. List every note where the song needs more than 2 seconds and the training set has under 30 seconds, and give
   the song times where those notes are sung.
5. Report the top of my range in the set (99.9th percentile) and seconds at or above C5, D5, E5, G5.
```

## Check it worked
- The gaps the chart shows should be the phrases that sound worst after conversion.
- Fixes, in order: record more up there (head voice counts), transpose the song down, or sing those lines yourself.

Example from the songs this came from: 3.5 minutes at G4 or above and 0.5 minutes at C5 or above; a phrase reaching G5
lost its pitch for 19% of its length.
