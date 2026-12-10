# Project brief

**Goal:** one folder per song, laid out the same way every time, with a brief the agent reads on every session.

**You need:** the song's instrumental and vocal stems (keep the vocal stem in stereo), the lyrics, a rough idea of the key.

## Prompt

```
Set up a vocal project for my song "<title>" in this folder.

1. Create song/, rec/raw/, rec/takes/, build/, render/ and a Python virtual environment in .venv.
2. Copy CLAUDE.md.example to CLAUDE.md and fill in what you can measure yourself:
   - tempo and key from song/instrumental.wav (tell me how confident you are; I will confirm the key)
   - section boundaries on bar lines, from the lyrics in lyrics.txt and the guide vocal: run a forced aligner on
     the guide vocal with the exact lyrics and report each line's start and end
3. Write build/song_config.py holding sample rate, key/scale, file paths and the section list, so every later tool
   imports it instead of repeating numbers.
4. Show me the section table and ask me to correct it before anything else is built.
```

## Check it worked
- Play the song and jump to each section start in the table. Each should land just before the first word.
- The key matters later (tuning snaps to it). If unsure, hum the home note against the track.
