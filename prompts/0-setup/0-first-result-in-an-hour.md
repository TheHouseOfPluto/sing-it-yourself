# First result in an hour

**Goal:** hear one chorus in your own voice today, with no training, so you know whether this is worth your week.

**You need:** one section of a song as a vocal stem (or a full mix, see `3-from-a-mixed-file.md`), and a phone or
laptop recording of you singing anything for 20 to 30 seconds, dry, in a quiet room.

## Prompt

```
I want a first result fast. Convert one section of my song to my voice with a zero-shot model, no training.

1. Run the machine setup prompt first if it has not been run. If this machine cannot run a voice model at a
   useful speed, say so and tell me my options before installing anything.
2. Install one zero-shot singing voice conversion model that runs here (SoulX-Singer or Seed-VC), in its own
   environment, and run its self-test.
3. Take <section, start-end seconds> of song/guide_vocal.wav. Make it lead-only and reverb-free (separate in
   stereo, downmix after). Track its pitch and repair the line (see reference/recipes.md).
4. Convert it using my sample <path> as the voice. Give the model the repaired pitch line if it accepts one.
5. Level-match the result to the original vocal there, add a plain reverb, and mix it with the instrumental.
6. Give me one page with four players: original vocal, my voice dry, my voice in the track, original in the track.
Tell me what you measured (wrong notes, lost notes) and remind me that likeness is for my ears.
```

## Check it worked
- It will sound like a relative of you, not you. Zero-shot models guess your voice from 20 seconds.
- If the notes and the feel are right and you want it to sound more like you, go to `1-voice-model`.
- If you would rather sing it yourself and use this only as a target, go to `2-recording` and `4-real-takes`.
