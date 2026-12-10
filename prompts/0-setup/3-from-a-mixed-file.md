# Starting from a single mixed file

**Goal:** you only have the finished song as one file. Get an instrumental, a lead vocal and backing vocals out of it.

The guide does not have to come from an AI generator. Any singer works as a guide: a demo you sang badly, a
co-writer, a session singer. The tools only need the notes, the timing and the words.

## Prompt

```
I only have the full mix: <file>. Split it into the stems the other prompts expect, all in STEREO, same length and
sample rate as the mix:
1. vocals and instrumental, with a current vocal-separation model (a mel-band roformer vocals model)
2. from the vocals: lead only and backing vocals (a karaoke-split model)
3. from the lead: a reverb-free version for conversion and analysis; keep the wet one for matching effects
Write them to song/ under the names in CLAUDE.md.
Then check the split: instrumental plus vocals should rebuild the mix (report the leftover in dB), and list any
stretch where the "instrumental" still has voice in it or the "lead" has instruments in it, with times.
```

## Check it worked
- Solo the instrumental through a chorus. Ghost vocals there will sit under your new vocal and blur it.
- If the generator offers its own stems, use those. Separation is the fallback.
