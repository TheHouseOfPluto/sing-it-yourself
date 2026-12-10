# Word optimiser

**Unit:** a word. **Use it when:** the line is right but one word is not (the AI sings "choffin", a vowel is wrong, a
note warbles), or when different voice models each sing different words best.
**Prompt:** `prompts/3-comping/3-word-optimiser.md`.

## Layout, top to bottom

### 1. Transport and sources
**Play section**, stop, and switches for **effects**, **you**, **music**, **harmonies**, the **guide**.
Then the starting points: **Use suggestions**, **Start from take picker**, **All words from** (one source),
**Reset timing to take picker**, **Snap timing to the guide**.

- *Use suggestions:* per word, the render with the fewest measured glitches, staying on the same render where it is
  a tie so there are fewer joins. A sensible first draft in one click.
- *Start from take picker:* your own comp as the baseline, then swap in only the words that need help.
- *Snap timing to the guide:* moves each word's start to where the guide sings it, keeping your performance.

### 2. The grid: words across, strips down
Columns are the words of the section. Rows ("strips") are every version you have of it: each voice model and
checkpoint, conversions of the guide's performance, conversions of your own singing, and your real takes ranked by
score. **More AI takes** and **Your takes** reveal the rest.

- **Click a box:** use that strip for that word and hear it in context.
- **Shift-click:** hear just that strip's word on its own.
- **Red dot:** a glitch measured in that strip's word. **Warning mark:** every AI strip glitches there, so use a real
  take or re-sing it.
- A row for the **guide's own vocal**, listen-only: click a word to hear how it was meant to go.

*Why a grid:* the choice is two-dimensional, and seeing it laid out shows patterns at a glance (one model wins the
verses, another holds the long notes).
*Why "in context" by default:* a word that sounds fine alone can clash with its neighbours' tone.

### 3. Tone (selected words)
**Brightness, warmth, volume, timing (ms), even out, tune.** Applied instantly to the comp, whichever strip each
word uses.

- *Even out:* flattens swells and dips inside the word; for a word that blooms or dies.
- *Timing:* earlier or later; select several words to move a phrase.
- *Tune:* off, halfway to the guide's note, or onto it. Only for words from your own takes.

*Why per word:* when you splice words from different sources, their tone and level differ slightly. Matching them is
what makes the join disappear.

### 4. Pitch (selected words)
**Flatten, glide, vibrato (width, speed, starts after), jitter**, and **Re-sing** from your words or from the guide's
performance.

- *Flatten:* pulls a note onto its centre (1 = dead flat).
- *Glide:* how long the move between notes takes.
- *Vibrato:* how wide and fast the wobble on held notes is, and how long the note stays straight first. Applied
  directly, no new conversion.
- *Jitter:* how uneven the vibrato is. Zero sounds like a machine.
- *Re-sing:* flatten and glide change the pitch line the model is given, so they need a fresh conversion (under a
  minute on a GPU). The result arrives as a new strip.

*Why re-sing and not pitch-shift:* a voice model handed a corrected pitch line sings the right note in its own
voice; shifting the audio afterwards drags the artifacts along.

### 5. Word clips
A small timeline of the selected word and three either side. **Drag a clip** to move it, **drag its edges** to trim,
**Alt-drag** to slide the take inside the clip, with **fade in/out** per clip. Overlaps are allowed.

*Why:* automatic joins sit at the quietest point between words, which is right nine times in ten. This is for the
tenth, when a consonant belongs to the other word.

### 6. Pitch chart
For the selected line: what you hear, the guide's melody, the pitch the AI was given, your pitch edits, and loudness
as shading. Orange handles mark where each selected word starts and ends.

*Why:* it shows *why* a word sounds off (flat, late, or a tracker glitch) before you start changing things.

### 7. Hand-offs
**Note and timing editor** opens the vocal editor on this comp. **Send to take picker** adds the comp as a take and
can pick it for every line.

## What it saves
`state.json` (strip per word, tone, pitch and clip edits), the comp dry and with effects.

## Worth knowing
Checkpoints of the same model can be under 2 dB apart on a word and sound identical; different model families differ
more. If every pick sounds the same, that is usually why.
