# Vocal editor

**Unit:** a note. **Use it when:** everything is chosen and one note is still flat, a word is late, or a breath needs
to go. It is the small, fast version of what a pitch-correction plugin does in a DAW, built around your sections.
**Prompt:** `prompts/3-comping/4-vocal-editor.md`.

## Layout

### 1. Toolbar
**Play**, **play with effects**, **music** on/off, **hear the guide**, **show the guide's melody**, **snap to semitone**,
then the tools: **Flatten** (with strength), **glide**, **As sung**, **Tune range**, **Silence**, **Move**, **Volume**,
and **Undo**, **Reset section**, **Auto-tune on/off**, **Apply to take picker**.

### 2. Note view (piano roll)
Your pitch as a curve, cut into note blocks; the guide's melody as a grey line behind.

- **Drag a note up or down** to retune it. With snap on it lands on a semitone; hold Alt for 10-cent steps.
- **Double-click** to split a note, so you can fix just the end of a held word.
- **Flatten:** centres the note and smooths its wobble by the strength you set. 100% can sound robotic; 60% is a
  good start.
- **Glide:** how long an edited note takes to slide into its new pitch. Short is a step, long is a scoop.
- **Tune range:** drag across part of a note or a whole phrase and move it as one piece, keeping the intervals.
- **As sung:** that stretch plays exactly as recorded, no automatic tuning and no hand edits.

*Why the guide's line is shown:* you can see whether you are flat against the melody or the melody itself is
unusual there.
*Why "As sung":* automatic tuning sometimes "corrects" a deliberate bend. This protects it.

### 3. Timing lane
Your waveform with word ticks where the guide sings each word, and the guide's loudness as an outline.

- **Pins:** click to add one, drag it to move the sound under it. Audio between pins stretches.
- **Move:** slide a word or phrase earlier or later without changing its length; the gaps around it give way.
- **Silence:** drag across a clipped word start or a stray breath to mute it.
- **Volume:** drag across part of a line and raise or lower it.
- A strip along the bottom shows which take is playing where.

*Why two ways to move time:* a late word with the right length wants "Move"; a word that is too short wants pins.

### 4. Auto-tune switch
The take picker's automatic tuning under your edits, on or off for this section. Either way, every note you moved
stays where you put it.

### 5. Apply
Saves, and re-renders the section in the take picker so effects, doubles, harmonies and song renders all use the
edits.

## Keys
Space plays. Arrows move a note by a semitone (Alt: 10 cents). F flatten, K nearest note in the key, U as sung,
T tune range, S split, M merge, G move, X silence, V volume, 0 back to automatic.

## What it saves
`edits.json`: a list of small edits, re-applied on every rebuild. Change a take upstream and your edits to the
other notes survive.

## Limits
Pitch and time changes keep the formants, so the voice stays yours. Past about three semitones, or a large stretch,
it sounds processed whatever you do. Pick another take.
