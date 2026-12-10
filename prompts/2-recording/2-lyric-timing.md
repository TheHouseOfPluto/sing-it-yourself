# Lyric timing

**Goal:** the start and end of every word, in every take and in the guide. Everything word-level depends on this.

## Prompt

```
Write build/force_align.py: word start and end times from audio plus the exact lyrics, with a forced aligner
(torchaudio MMS). It works from the sounds of words, not pitch, so soft or creaky singing is fine.

Run it on the guide vocal and on each take of <section>. Save words.json per file.
Then check the result instead of trusting it:
- flag any word shorter than 60 ms or longer than 3 seconds
- flag words whose start differs from the guide's by more than 250 ms
- for flagged words, show me the neighbouring words and their times
Never use word timings as cut points on their own: a cut goes to the quietest 20 ms near the boundary.
```

## Check it worked
- Aligners squeeze short words. One song had "coffin" given 40 ms and the rest handed to the next word, and two
  takes were then spliced inside the word. The flags above catch that.
