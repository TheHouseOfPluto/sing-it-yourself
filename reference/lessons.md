# What went wrong, and why

- **Reverb removal did nothing.** The stem had been downmixed to mono first; the de-reverb model needs stereo and
  fails silently. Separate in stereo, downmix last.
- **The model sang the backing vocals and the reverb.** Feed it the dry lead only.
- **Robotic jumps.** The pitch tracker's line, not the voice model. Repair the line.
- **High notes crack.** Not enough training audio up there. Chart coverage before blaming settings.
- **A croak blamed on the voice model was in the guide's own vocal.** The model copied it faithfully. Listen to the
  source at that spot before changing anything.
- **Gritty words garbled by every model.** None of them had much grit to learn from. Technique coverage matters as
  much as pitch coverage.
- **More epochs did not measure better.** Pick checkpoints by ear.
- **A model's training loss can fall while the voice gets no better** (true of Seed-VC fine-tuning in particular).
- **Two takes spliced inside a word.** The aligner gave a word 40 ms. Never cut on word times alone; cut in quiet.
- **Consonants boosted 8 to 11 dB.** Loudness shaping applied to unvoiced sounds. Shape vowels only.
- **A wobble copied onto the voice.** A tracker misread in the target's pitch line. Clean the target's line first.
- **Hard starts.** A join placed outside the next phrase's audio left 10 ms of digital silence.
- **"Every pick sounds identical."** Versions of one model family were under 2 dB apart on that word.
- **Words read as rushed though they started on time.** They were sung shorter than the target; hold the vowel
  into the quiet after it (time-map with formants kept).
- **Preview failed: file not found.** The `rubberband` command-line tool was missing.
- **The whole thing sounded muddy in the demo.** An unmastered preview with the vocal under the music.
- **Screen recording with a mic interface as the output device** put the computer's sound on the mic channel too,
  and push-to-talk then muted the examples. Record the mic and the computer audio as separate tracks.
