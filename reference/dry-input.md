# From a vocal stem to a dry lead, and keeping everything dry until the end

A generated vocal stem is not one voice. It is the lead, plus backing vocals, plus reverb and echo. A voice model
handed all of that tries to sing all of it: it voices the reverb tail, doubles the harmonies in one throat, and
sings in the gaps. Most "robotic AI voice" complaints start here.

The rule for the whole pipeline is **dry in, dry out, effects last**:

```
train on DRY recordings of you
convert a DRY lead
        │
        ▼
   dry output in your voice ──► your effects chain (reference/effects.md) ──► mix
```

## The three steps

| Step | Tool | Input | Output |
|---|---|---|---|
| 1. Lead only | a karaoke-split model (`mel_band_roformer_karaoke`) | the vocal stem, **stereo** | lead vocal without backing vocals |
| 2. Reverb off | a de-reverb model (`dereverb_mel_band_roformer`) | that lead, **still stereo** | dry lead |
| 3. Downmix | plain averaging | dry stereo lead | mono, at the model's sample rate |

Keep three files and name them so nobody, human or agent, mixes them up:
`guide_wet.wav` (the stem as it came: the reference for fitting effects), `guide_lead.wav` (step 1) and
`guide_dry.wav` (step 2: what gets converted and measured).

## The trap: mono
The de-reverb model uses the difference between left and right to find the reverb. Given a mono file it runs,
finishes without an error, and **changes nothing**. An entire first run of this project was wasted that way.
Separate in stereo. Downmix last.

## Making sure the conversion really uses the dry file
Do not trust that it worked. Have the agent prove it, and record what was used:

1. **Did the reverb come off?** Find the places where the singer stops abruptly and measure the level 100 to 400 ms
   after. In the dry file it should fall away far faster than in the wet one. If the two match, step 2 did nothing.
2. **Did the backing vocals come off?** Subtract the lead from the stem and report where the remainder has pitch.
3. **Is the model singing in the gaps?** After converting, measure output level where the dry lead is silent.
   With the raw stem this was 23% to 57% of silent frames in the worst phrases; with the dry lead, none.
4. **Write a manifest** beside every conversion: which input file, which pitch-line file, which model and checkpoint,
   which settings. When something sounds wrong later, this is the first thing to read.

## The pitch line comes from the dry lead too
Track pitch on `guide_dry.wav`, not the stem: reverb and harmonies make the tracker jump. Then repair the line
(`reference/recipes.md`) and feed that file to the model, so the model sings the melody you checked and not its
own tracker's guess.

## Training follows the same rule
The model learns whatever is in its training clips. Train it on dry recordings of you and it produces a dry voice
that takes effects well. Train it on recordings with room sound or music bleed and it bakes those in, and you can
never get them out again.

## What dry does not fix
Wrong notes. Using the dry lead alone made notes better in three songs of nine and worse in five. Notes are fixed by
the repaired pitch line; dryness fixes the ghost voices. You need both.
