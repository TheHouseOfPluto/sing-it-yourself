# Take picker

**Unit:** a sung line. **Use it when:** you have recorded a section 10 to 20 times and need one performance out of it.
**Prompt:** `prompts/3-comping/2-take-picker.md` (scores from `1-score-takes.md`).

## Layout, top to bottom

### 1. Section tabs
One tab per section of the song, in order, each labelled with its first words ("Verse 1 (I was dying...)").

*Why:* you record and judge a song in sections, and a section is short enough to hold in your head. First words beat
"Verse 2b" when you are looking for a line.

### 2. Mix bar
Volume sliders for **Music**, the **guide singer**, the **guide's harmonies**, **your harmonies** and **you**; a switch
for the **AI voice** across all sections; **Rank by** (two modes); a **Re-record list** button; **Stop**.

- *Guide volume:* sing-along reference. Turn it up to check timing, down to judge your take alone.
- *AI voice off everywhere:* nothing gets converted, so every change renders in seconds while you are still picking.
- *Rank by "Follows the guide":* on the guide's notes, in time, every word sung. Use it when you want the guide's
  melody.
- *Rank by "In key":* on a note of the song's key, whatever the guide sings; timing does not count. Use it when you
  have changed the melody on purpose.
- *Re-record list:* every line you flagged, written to a file. This is your to-do list for the next session.

### 3. Listen row
Buttons to play the whole section as: the **guide**, **my comp (dry)**, **my comp (tuned + effects)**, the **AI voice
(tuned + effects)**, and **guide, then me** back to back. Next to them: the best **whole takes**, and "use this whole
take everywhere".

*Why:* these are the A/B you do most. "Guide, then me" is the fastest way to hear whether you have matched the
feel. A good whole take is the best starting point: begin from one, then replace only the lines that are weak.

### 4. Sound panel (tuning and effects)
Collapsible, per section. Groups:

| Group | Controls | Why it is there |
|---|---|---|
| Section volume | vocal level against the music | sections are sung at different intensities; this balances them |
| Tuning | tune to (the key / the guide's melody), amount, glide | amount at 50% keeps you human; glide stops notes snapping |
| AI voice | strength (full to light), which reference voice | light = most like you; full = most like the guide |
| De-esser | strength | 0 off, 1 standard, higher catches softer hiss; too much sounds lispy |
| Compressor | amount, attack | attack decides whether consonants punch through or get flattened |
| EQ | amount of the fitted curve | the fit copies the guide's tone; you choose how much of it |
| Reverb | level, length, width | the fit usually has too much; most sections end up well under it |
| Extra tone | "as I hear it", phone mic, low cut, bass, warmth, presence, air | named in words you would use, on top of the fit |
| Thicken | saturate, double, real double | real double = your other takes, aligned and stacked underneath |

Buttons: reset to fitted, all effects off (tuning only), everything off (raw comp), copy these settings to every section.

*Why the "as I hear it" slider:* you hear your own voice partly through your skull, with more low end than a mic
captures. Recordings sound thin to their owner for that reason. This adds that back so you can judge takes without
hating them, and you can turn it down again for the mix.

*Why "everything off":* when something sounds wrong, the first question is whether it is the take or the processing.

### 5. Lines and takes
One row per sung line. Each take is a chip showing its number and score, best first, top three marked.

- **Click a chip:** hear that take of that line over the music, in place; the second before and after come from your
  current comp, so you hear the joins.
- **Click its circle:** use it. The comp re-splices and re-tunes in the background.
- **B pick:** park a second choice beside your pick and flip between them while it plays.
- **Hear join:** plays the spliced comp across the seam into this line.
- **✕:** hide a take you never want offered again.
- **Per line:** volume, tuning strength, brightness around 3 kHz (for one harsh held note), AI voice on or off,
  blend with the guide singer, which take sings the double, harmony level, flag to re-record, its own effects.
- **AI-model takes** sit in the same row as your own, each model in its own colour.
- **Keys:** space stops, up/down moves between lines, left/right between takes, Enter uses the one playing.

*Why per-line controls:* one line with a croak should not force a setting on the whole section.
*Why keyboard keys:* you will audition hundreds of takes. Mouse-only picking doubles the time.

## What it saves
`picks.json` (take per line, B picks, per-line settings), `sound.json` (your knobs), the comp dry and with effects.
Everything later in the chain reads these.
