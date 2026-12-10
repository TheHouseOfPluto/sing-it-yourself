# Song leveller (vocals vs music)

**Unit:** a section. **Use it when:** every section sounds right on its own and you need the vocal to sit
consistently against the track from start to finish.
**Prompt:** `prompts/5-mix/4-song-leveller.md`.

## Layout

### 1. Transport and timeline
**Play**, the time, **Undo**, **Rebuild stems**, **Render song**. A timeline of the whole song with sections as
coloured blocks; click anywhere, or a section's name, to jump there (starting a second early).

*Why whole-song playback:* balance problems are transitions. A chorus only sounds too loud after the verse before it.

### 2. One column per section
Two faders, **Vocals** and **Music**, in dB, with a **Link** tick to move both together. Sections sit on bar lines,
and the instrumental stretches (intro, break, outro) get columns too.

- Drag, scroll for half-dB steps, double-click back to zero.
- The faders act **live** while the song plays, with short ramps between sections. No rendering while you decide.

*Why a music fader too:* sometimes the fix is the band coming down under a quiet verse, not the vocal going up.

### 3. Readouts under each column
**Vocals over music** in dB, and the section's **loudness against the first chorus**, as a number and a bar.

*Why:* they give your ears a second opinion. If one verse reads 3 dB lower than the others and also sounds buried,
you know which way to push.

### 4. Render
Writes the mix with the faders applied, peaks kept under -1 dB, **no limiter**, with a dated name. The page says
plainly that it is not mastered.

*Why no limiter:* a limiter here would hide balance problems you are trying to hear, and mastering is a separate
decision (`prompts/6-finish/2-master.md`).

## What it saves
`levels.json` (two numbers per section), and each render.

## Worth knowing
The preview is quieter and duller than a release. A vocal sitting 2 dB under the music in a chorus reads as "muddy";
bring the vocal up before reaching for EQ.
