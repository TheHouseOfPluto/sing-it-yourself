# The effects chain: what is done to the voice, in order, and how each part is set

Every vocal in the workflow, real takes and AI renders alike, starts **dry** and goes through the same chain. Nothing
is set by taste first. Each effect is **measured on a reference vocal** (the guide singer's wet stem, in that section
of the song) and fitted so your dry voice lands close to it. Then you turn knobs relative to that fit.

Prompt: `prompts/5-mix/1-match-effects.md`. Where the knobs live: `tools/take-picker.md` (sound panel).

## Before the chain: tuning and timing
These change the performance, not the sound, and happen first on the dry comp.

- **Pitch correction:** each sung note is moved as a whole toward the target note by a strength you choose (formants
  kept, so the voice stays yours). Vibrato, slides, breaths and consonants are left alone. Target is the guide's note
  when you are within 75 cents of it, otherwise the nearest note of the song's key.
- **Hand edits** from the vocal editor (notes, timing pins, mutes, volume rides).
- **Level per line:** takes are level-matched on sung frames so a splice does not jump.

## The chain

| # | Stage | What it does | How it is set |
|---|---|---|---|
| 1 | High-pass, 80 Hz | removes rumble and mic handling | fixed |
| 2 | De-esser | turns down s, sh and z only while they happen, mostly in the harshest bins | strength 0 to 3; 1 is standard |
| 3 | Compressor | evens out loud and soft | grid search: threshold, ratio, attack and release chosen so your short-term loudness spread (50 ms windows, 10th to 95th percentile) matches the reference's |
| 4 | EQ | moves your long-term tone onto the reference's | linear-phase filter from the third-octave difference between the two, capped at 12 dB either way |
| 5 | Reverb (stereo), plus echo if found | puts the voice in a space | measured from the reference's own phrase ends (below) |
| 6 | Extra tone | your taste, on top of the fit | bass, warmth, presence, air, low cut; applied last so the fit cannot undo them |
| 7 | Thicken (optional) | density and width | saturation, synthetic double, or a real double from your other takes |
| 8 | Level | sets the vocal against the music | matched to the reference's sung level in that section, then your section volume |

### How the reverb is measured
A guessed reverb never matches. Wherever the reference singer **stops abruptly** (a drop of more than 12 dB within
60 ms), what follows is pure effect with no voice on top. From those tails:

- the **slope per frequency band** gives the decay time (RT60) in four bands, 150 Hz to 12 kHz
- the tail's **starting level against the held note** gives how wet it is, per band
- a **bump at a tempo-synced delay** means there is an echo as well
- the **side-to-mid ratio** of the reference gives the stereo width

It is rendered as noise decaying at those rates per band, different in left and right so the width matches.
The dry voice stays in the middle; only the effect is wide.

### What the fit gets wrong, on purpose
The fit copies the reference faithfully, and AI-generated vocals are usually drenched. The author's own settings
average about **10 dB less reverb, three-quarters of the fitted length and three-quarters of the width**. Start
there, not at the fit.

## Your knobs, relative to the fit
`1` means as fitted, `0` means off, for everything that was fitted.

| Knob | Range | Note |
|---|---|---|
| De-esser | 0 to 3 | above 1 catches softer hiss and cuts deeper; too much sounds lispy |
| Compressor amount | 0 to 1 | pulls the ratio toward 1:1 |
| Compressor attack | ms | short is tight; 30 ms lets the start of words punch through |
| EQ amount | 0 to 1.5 | scales the fitted curve in dB |
| Reverb level | -18 to +6 dB | offset from the fit |
| Reverb length | 0.3 to 1.5 | scales the decay time |
| Width | 0 to 2 | scales the stereo spread |
| Bass / warmth / presence / air | -6 to +6 dB | shelf at 180 Hz, bell at 400 Hz, bell at 3 kHz, shelf at 10 kHz |
| Low cut | Hz | a steep cut for a lighter, phone-recording feel |
| "As I hear it" | 0 to 1.5 | adds the low end you hear through your own skull, so recordings stop sounding thin to you |
| Saturation | 0 to 1 | gentle tape-style drive: denser and fuller |
| Double | 0 to 1 | a synthetic doubled voice, spread left and right |
| Real double | on/off, level | your other takes, time-aligned to the lead and tuned the same |

## One chain or one per section
Fitting each section to the reference *in that section* makes your tone jump at every section change, because
generated songs often change the singer's sound between sections. Two fixes, both worth building:

- **One song-wide chain:** a fixed EQ (the middle of all sections' fitted curves) with one compressor and one reverb.
- **Borrowing:** a section can use another section's chain ("verse 2 sounds like verse 1").

## Per-line overrides
A single line can carry its own settings (less reverb on a fast line, no double on an intimate one). The section is
rendered a second time with those settings and crossfaded in for that line: 60 ms in, and out 300 ms after the line
ends so the reverb tail is not chopped.

## The same chain on AI renders
Voice-model output is treated exactly like a dry take: converted dry, then this chain. That is what lets you swap a
word between your real voice and the model without the room changing around it.

## Order matters
- De-ess **before** compression is in the chain, and a second smart de-esser can run at the very end: compression
  raises hiss, so check it again after.
- Extra tone goes **after** the fitted EQ, or the fit undoes your change.
- Reverb is added to the compressed, equalised voice, never compressed afterwards, or the tail pumps.
