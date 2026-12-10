# It sounds wrong: where to look

Find what you hear, then tell your agent the lyric and the time and point it at the fix.

| What you hear | Usual cause | Go to |
|---|---|---|
| Robotic, notes jump or warble | pitch tracker errors fed to the model | `1-voice-model/4-clean-conversion.md` (repair the pitch line) |
| A second ghostly voice, or it sings in the gaps | reverb or backing vocals in the input | `4-clean-conversion.md` (dry, lead-only input, in stereo) |
| High notes crack, go airy or drop out | not enough training audio up there | `1-voice-model/2-coverage-chart.md` |
| Gritty or screamed words come out as mush or as a different word | the model has little or no grit in its training data | `1-voice-model/6-training-data-by-technique.md`, or sing those words yourself (`guides/where-to-stop.md`) |
| A croak or crack in the converted voice | often it is in the guide's own vocal: listen to the source first | `reference/lessons.md` |
| Sounds like someone else | zero-shot model, thin training set, or index weight too high | `1-voice-model/1-prepare-training-data.md`, `3-train.md` |
| Lispy or harsh "s" | de-esser too strong, or the model exaggerating sibilants | `5-mix/2-de-esser.md` |
| A word sounds foreign or mumbled | different vowel or consonant than the target | `4-real-takes/4-pronunciation-and-delivery.md` |
| Flat, no energy, though notes are right | delivery: grit and push differ | `4-real-takes/4-pronunciation-and-delivery.md` |
| Words feel rushed though on time | sung shorter than the target | `reference/lessons.md` (hold the vowel) |
| Click or bump between words | join inside a note, or outside the phrase's audio | `4-real-takes/5-artifact-check.md` |
| Bubbly or spitty consonants | loudness shaping applied to consonants; jagged time-stretch | `4-real-takes/2-real-takes-engine.md` (rules 2 and 4) |
| Chipmunk or hollow after a pitch move | formants not kept, or the shift is too large | `3-comping/4-vocal-editor.md` |
| Two voices slightly apart | double not aligned to the lead | `5-mix/3-double-and-harmony.md` |
| Swimming in reverb | effects fitted to the AI track as-is | `5-mix/1-match-effects.md` (turn the knobs down) |
| Muddy, vocal buried | unmastered preview, vocal under the music | `5-mix/4-song-leveller.md`, `6-finish/2-master.md` |
| Thin on a phone, fine on headphones | vocal relies on low-mids the phone cannot play | `5-mix/4-song-leveller.md` (check on small speakers) |
| Every option sounds the same | the options really are within 2 dB | `3-comping/3-word-optimiser.md` |
| Preview fails or a tool errors on pitch change | `rubberband` program missing | `0-setup/2-machine-setup.md` |

Still stuck? Open an issue with the template: what you heard, the lyric, the time, and what you tried.
