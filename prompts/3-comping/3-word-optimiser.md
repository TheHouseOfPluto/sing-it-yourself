# Word optimiser: mixing models word by word

**Goal:** no model wins every word. Put every render on one clock and choose per word.

**Full layout, control by control, with the reasons:** `tools/word-optimiser.md`. Give that page to your agent with this prompt.

## Prompt

```
Build a local web page, the word optimiser, for <section>.

- Strips: every AI render of the section (each RVC version, Seed-VC, SoulX-Singer, conversions of the guide's
  performance and conversions of my own singing) plus my current tuned comp. All on the section's clock.
- Words: cut the lyrics into words on a reference strip; get each other strip's word times by DTW against the
  reference (different renders sing a few tens of ms apart).
- I choose a strip per word. The comp joins strips at the quietest moment between two words, 20 ms equal-power
  crossfade. Level-match strips on sung frames so a swap does not jump.
- Per word: brightness, warmth, volume; and pitch: flatten toward the note, glide time between notes. Pitch edits
  need a new conversion, so a "re-sing" button converts again with the edited pitch line and adds a new strip.
- Glitch fallback: wherever a strip drifts more than 1.5 semitones from my own pitch or goes silent while I sing,
  for 40 ms or more, suggest another strip for that word.
- Show per word how different the strips really are (level difference in dB), so I know when two choices are
  effectively the same sound.
- "Send to take picker" adds the comp as a take.
```

## Check it worked
- Versions of the same model family can differ by under 2 dB on a word and sound identical; different model
  families differ by 3 to 4 dB. If every pick sounds the same, check that number before assuming a bug.
