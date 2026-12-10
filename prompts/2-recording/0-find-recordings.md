# Find the raw recordings in a DAW project

**Goal:** you record in your DAW as usual; the agent finds the audio files itself and works out where in the song
each one belongs. No exporting, no bouncing, no naming files by hand.

**You need:** to tell the agent which DAW you use and where the project is saved. Record with **no effects printed**
(monitoring with reverb is fine) and, if you can, with loop/cycle recording so every pass lands in one file.

## Prompt

```
My vocal recordings for this song are in my DAW project: <path to project>, DAW: <Logic / GarageBand / Ableton /
Reaper / Pro Tools / other>. Find the raw recordings and place them on the song's clock. Read only: never write
inside the DAW project, and copy what you use into rec/raw/ unchanged.

1. Find the audio. Look inside the project for the recorded files, not bounces or imported stems:
   - Logic: the project is a folder (.logicx); recordings are under Media/Audio Files (also check Alternatives)
   - GarageBand: the .band package, Media/Audio Files
   - Ableton: the project folder's Samples/Recorded
   - Reaper: beside the .rpp file or in its Media folder; the .rpp is text and lists each item's position
   - Pro Tools: the session's Audio Files folder
   - anything else: search the project folder for wav/aiff/caf newer than the instrumental, and ask me
   List what you found: file, date, length, channels, sample rate, and which look like vocals (mono, sung pitch).
   Tell me which files are new since the last time you looked.

2. Place each file in the song, using the most reliable evidence available, and say which you used:
   a. the position the DAW wrote into the file (broadcast-wave "bext" time reference; Logic counts bar 1 as
      01:00:00:00, so subtract an hour) or into its project file (Reaper)
   b. the words: transcribe the recording and match runs of 3 or more words to the lyric timings of the guide vocal
   c. the loudness envelope of the guide vocal slid along the recording
   Choruses repeat, so a chorus-only pass can match more than one place: list the runner-up and ask me.

3. Loop recordings: one long file holds many passes, each one cycle length after the last (whole bars). Fit the
   cycle length from the offsets found in step 2, then report per file: cycle length, number of passes, and which
   sections each pass covers. A pass must contain most of the section's words to count.

4. Cut each pass into a take for every section it covers (section start minus 1 s to end plus 1 s, on the song
   clock), numbered after the takes already there. Re-score the section, but keep every pick I have made.

5. Sanity checks before you call it done: sample rate matches the project, no clipping, no effects printed (a
   reverb tail after I stop singing), and the take plays in time with the instrumental. Show me anything doubtful.
```

## Check it worked
- Play the newest take against the instrumental from the section start. It should be in time with no nudging.
- If takes come out late by a constant amount, the DAW's recording delay or the project's start offset is the
  cause; tell the agent the amount and have it apply the correction to every file from that project.
- When you record more, say "I recorded more of the chorus" and the agent repeats steps 1 to 4 for the new files only.
