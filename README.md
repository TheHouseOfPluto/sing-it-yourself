# Sing it yourself: prompts for building your own AI vocal tools

These are the prompts behind a workflow for replacing an AI singer (Suno and similar) with **your own voice**: either
through a voice model trained on you, or with nothing but your real recorded takes. You don't download the tools.
You paste a prompt into a coding agent (Claude Code or similar) and it builds the tool on your machine, for your song.

**Watch:** [How I replaced the AI singer with my own voice](https://youtu.be/kxqUp277u4c) (19 min) shows the tools these
prompts build and where each approach works and fails.

Each prompt carries the parts that took weeks to find: what to measure, the formulas, the settings, and the mistakes
that make a result sound robotic.

**Start here:** `prompts/0-setup/0-first-result-in-an-hour.md` gets one chorus into your voice today, with no
training. If you like what you hear, pick a path.

The guide singer does not have to be AI. Any vocal works as the guide, including your own rough demo, and if you
only have a finished mix, `prompts/0-setup/3-from-a-mixed-file.md` splits it.

## Two paths

| | Path 1: voice model | Path 2: real takes only |
|---|---|---|
| What sings | A model trained on your voice, driven by the AI singer's performance | Your own recordings, comped word by word |
| Generative audio in the result | Yes, label it as AI-assisted | None: signal processing only |
| Start at | `prompts/1-voice-model` | `prompts/2-recording`, then `prompts/4-real-takes` |

Path 2 can use a Path 1 render as its **target** (the thing your real takes are matched to) without any of it ending
up in the audio. The voice model is optional even for that: you can comp your real takes straight against the
guide singer and never train anything.

## Why prompts and not code

- **You can read them.** A prompt is plain English. If something in it looks wrong or dodgy, you can see it, which
  is not true of a stranger's install script.
- **The result fits you.** The agent builds for your machine, your DAW and your song, instead of you bending to
  someone else's setup.
- **The tool is yours to change.** If a button is in the wrong place or a screen confuses you, ask the agent what it
  does or tell it to move it. The layouts in `tools/` are one person's workflow, not a spec.
- **Your voice stays with you.** Recordings, training data and the model live on your own machine unless you choose
  to rent a GPU.

## How to use a prompt

1. Do `prompts/0-setup` once. It gives the agent a project brief so every later prompt lands in the same layout.
2. Open a prompt file, fill in the `<angle brackets>`, paste the **Prompt** section into your agent.
3. Run the **Check it worked** steps yourself. Your ears are the test; the agent cannot hear.
4. When something sounds wrong, tell the agent the lyric and the time, and ask it to inspect that audio before
   changing anything.

The numbers and tool choices in the prompts are defaults from one person's voice and machines. `AGENTS.md` tells your
agent to check your setup and tailor them to you; most agents read it on their own, otherwise say "read AGENTS.md first".

## Map

```
prompts/
  0-setup/         first result in an hour, project brief, machine setup, starting from a mixed file
  1-voice-model/   training data, coverage chart, training, clean conversion, comparing models, training by technique
  2-recording/     finding recordings inside your DAW project, cutting takes out of a loop recording, lyric timing
  3-comping/       scoring takes, take picker, word optimiser (mixing models per word), vocal editor
  4-real-takes/    similarity score, real-takes engine, word picker, pronunciation and delivery, artifact check
  5-mix/           effects matched to a reference, de-esser, double and harmony, vocals-vs-music leveller
  6-finish/        export for a DAW or mix engineer, mastering
tools/             what each finished tool looks like: every section and control, and why it is there
guides/
  recording.md           how to record takes and training data that work
  sounds-wrong.md        what you hear -> where to look
  coaching.md            using the scores to learn why a take is not working
  where-to-stop.md       four finished results, from voice clone to real takes only
  what-it-costs.md       time, money and disk
  rights-and-labelling.md
reference/
  metrics.md       every score and formula in one place
  recipes.md       conversion settings, from naive to clean, with what each step fixes
  dry-input.md     from vocal stem to dry lead, and proving the model was given it
  effects.md       the effects chain stage by stage, and how each part is measured
  lessons.md       what went wrong and why
  glossary.md      comping, DAW, de-esser, pitch line and the rest
TESTED.md          which prompts have been run, on what
```

## You can stop early

A clean voice clone is a finished result. So is the clone with the three words it got wrong re-recorded by you and
stitched in, which is where most people should aim first. `guides/where-to-stop.md` lays out the four stopping points.

## The tools

| Tool | You work in | It answers |
|---|---|---|
| [Take picker](tools/take-picker.md) | lines | Which take of this line, and how should the section sound? |
| [Word optimiser](tools/word-optimiser.md) | words | Which render or take sings this word best? |
| [Vocal editor](tools/vocal-editor.md) | notes | Fix this one flat note or late word |
| [Word picker](tools/word-picker.md) | words, real takes only | Which of my recordings is closest to the version I like? |
| [Song leveller](tools/song-leveller.md) | sections | Does the vocal sit right against the music throughout? |

`tools/README.md` shows how they connect.

## When it sounds wrong

`guides/sounds-wrong.md` maps what you hear (robotic, airy, rushed, muddy, clicks) to the prompt that fixes it.
If it is not there, open an issue with the template; that is how this repo learns.

## Ground rules

- Train a voice model only on your own voice, or a voice you have clear permission to use.
- Say so when a release has AI-assisted vocals. Nothing here is for hiding that.
- The agent can measure; it cannot listen. Every prompt asks it to say what it measured and what it could not judge.

## Licence

CC BY 4.0. See `LICENSE`. This repo contains no audio: it is a recipe for building your own tools on your own songs.
