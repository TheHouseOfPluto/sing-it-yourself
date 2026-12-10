# Word picker (real takes only)

**Unit:** a word, from your own recordings. **Use it when:** the release must contain no generated audio, and you want
your real voice to land as close as possible to a version you like (the *target*: your AI comp, or the guide).
**Prompts:** `prompts/4-real-takes/` (score, engine, picker, pronunciation and delivery, artifact check).

The target is only ever listened to and measured. Nothing from it reaches the output.

## Layout, top to bottom

### 1. Section and view controls
Section selector, then **Play: with N seconds either side**, **Rank by** (overall match or one of its parts), **Show**
(all takes, or only the top few).

*Why "either side":* you judge a word by how it sits between its neighbours.
*Why rank by part:* if a word's problem is pitch, rank by pitch; if it is tone, rank by tone.

### 2. Phrases
The section is split into breath phrases. Each has **play the target phrase**, **play the last build of this
phrase**, and **use one take for the whole phrase**.

*Why phrases:* a phrase sung in one breath sounds most natural from one take. Start there and go word by word
only where a phrase has a weak spot.

### 3. Words and candidate chips
One row per word. Each chip is one of your takes, best match first, showing **take number**, **how much processing
it would get** (raw = untouched, pitch = tuned, smooth = tuned and timed) and **match %**.

- **Click the left of a chip:** hear that take's word, processed exactly as it would be used.
- **Click the tick:** use it.
- **Hover:** the breakdown into tone, pitch, timing and loudness shape.
- Markers show takes from your latest session and what the current build uses.
- With the pronunciation and delivery measures added: extra columns for how far the sounds are from the target's,
  and grit and push.

*Why show the processing level:* a raw take at 60% often sounds better than a heavily processed one at 65%.
The number cannot tell you that; the label lets you weigh it.
*Why your pick overrides the score:* the score measures closeness, not what you meant. One word chosen because it
rings out longer than the target is a real example.

### 4. Build
**Build with my picks** renders the section; **Clear my picks** hands the choice back to the engine.

*What the build does that is hard by hand:* each take is processed once as a whole (so its tone is consistent), and
every change of take is placed at the quietest point near the word boundary.

### 5. Result and checks
Players for the result **in the song** and **vocal only**, then a list of checks in plain words: joins that did
not land in silence, places where pitch is off, artifacts found, and the similarity score before and after.

*Why the checks are text under the player:* they tell you where to listen. "Join not in silence at 59.5 s" is a
ten-second check; hunting for a click by ear is ten minutes.

## What it saves
`picks.json` (binding for every later build), the comp dry, with effects, and in the song, each with a dated backup.

## What it teaches you
Low scores on the same word across every take mean the recording is the problem, not the pick. Ask the agent what
drags the score down (pitch, a vowel, a short note) and re-sing that phrase. It doubles as a practice tool.
