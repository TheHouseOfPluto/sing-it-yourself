# Compare models

**Goal:** know which model wins which kind of phrase, so you can mix them (see `3-comping/3-word-optimiser.md`).

## Prompt

```
Run the same dry leads and repaired pitch lines through every model I have and compare them:
- my RVC versions (<v4, v5, v6>), clean recipe
- Seed-VC fine-tuned on my voice (30 diffusion steps, pitch conditioning on, automatic pitch adjust off)
- SoulX-Singer zero-shot from a 20-second sample of me, given the repaired pitch line; cut the input at quiet
  points about every 22 seconds and crossfade the joins

Per model and per 6-second window report wrong notes, lost notes, sound in silence and changed speech sounds
(a phoneme recogniser on source and output). Then pick 8-second examples automatically: the best and worst window
per model, and the phrases above my trained range. Build one page: each example with every model, the numbers, and
one line saying why it is there. Give every example an Effects tick and a Music tick (and one of each for the whole
page) that swap in versions with my usual reverb and with the song's instrumental underneath, so I can hear what a
mix hides and what it does not. Bring every clip to the same loudness. Say clearly that tone and likeness are not
measured.
```

## Check it worked
- Listen dry, then with effects and music. Slight roboticness and air often vanish in the mix; a wrong word or a
  wrong note does not. If six of eight words survive, the model has done most of the job.
- Expect no single winner. In the songs this came from, SoulX-Singer held the high notes RVC dropped, Seed-VC
  followed its own pitch tracker (so it measured like naive RVC on notes), and RVC sounded most like the singer.
- "Wrong notes" is judged against the line the clean recipes were fed, so it flatters them. Trust your ears on ties.
