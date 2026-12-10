# Vocals-vs-music leveller

**Goal:** balance the vocal against the track section by section, by ear, then render the song.

**Full layout, control by control, with the reasons:** `tools/song-leveller.md`. Give that page to your agent with this prompt.

## Prompt

```
Build a local web page, the song leveller.

- Render two full-length stems first: voice (all my sections with their effects) and music (instrumental plus any
  backing vocals I keep).
- Two faders per section, vocals and music, in dB, with sections on bar lines. The page plays the song with the
  faders applied live (Web Audio), with 300 ms ramps between sections.
- Under each section show vocals-over-music in dB and loudness against the first chorus.
- "Render song" writes the mix from the faders with peaks under -1 dB and NO limiter, and says clearly that it is
  not mastered. Keep every render with a dated name.
- A separate, optional step masters the render; do not use automatic loudness normalisation for that.
```

## Check it worked
- The unmastered preview sounds duller and quieter than a release. In one chorus the vocal sat 2 dB under the
  music and read as "muddy"; 3.5 dB more vocal and a 3 dB cut at 560-1000 Hz in the music cleared it.
- Check on the speakers your listeners use (phone, car), not only headphones.
