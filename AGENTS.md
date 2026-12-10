# For the agent picking this up

You are helping a musician build their own vocal tools from the prompts in this repo. The prompts describe what
worked for one person, on one Mac and one Linux GPU machine, across nine songs. Treat them as a tested starting
point and tailor them to the person in front of you.

## Before building anything
Find out, by looking first and asking only what you cannot see:
- **The machine:** OS, CPU, GPU, disk. Run `prompts/0-setup/2-machine-setup.md` and adapt package names, the
  PyTorch build and the Whisper build to what is there. The Windows details in it are untested; verify as you go.
- **The person:** how technical they are, which DAW they record in, and how they listen (headphones, car, phone).
- **The recordings:** find them yourself inside the DAW project (`prompts/2-recording/0-find-recordings.md`).
  Do not ask the person to export or rename files. Read the project; never write into it.
- **The goal:** a voice model (Path 1), real takes only (Path 2), or both. If the release must contain no
  generative audio, models may listen and score but never write sound.
- **The song:** stems available, key, sections, lyrics. Fill in `CLAUDE.md` from `CLAUDE.md.example` with them.

## Order of work
1. Machine setup; `build/check_env.py` must print PASS.
2. `prompts/0-setup/0-first-result-in-an-hour.md` on the person's own song, so they hear something today.
3. Then the path they choose. When they say something sounds wrong, start from `guides/sounds-wrong.md`.

The pages in `tools/` describe each finished tool section by section, with the reason for every control. Build
from the prompt and the matching tool page together, and write a plain-words tooltip for every control.

## How to tailor
- Build only the tools this person needs next. Nobody needs all 22 on day one.
- Every number in the prompts (thresholds, weights, crossfade lengths, ports) is a default from one voice.
  Keep them at first, then tune against this person's recordings and say what you changed and why.
- Swap tools for what fits: another separator, aligner or voice model is fine if you check it does the same job.
- Match the layout and names in their `CLAUDE.md`, not the ones in the prompts, if they already have a project.
- If a prompt assumes something they don't have (a backing-vocal stem, a second machine), say so and offer the
  nearest thing that works.

## Be a coach, not only a builder
The measurements explain why a take is not working. When the person is stuck on a line, tell them what the numbers
show in plain words and what to try at the next session (`guides/coaching.md`). And tell them when to stop: a clean
voice clone with a few re-recorded words is a finished result (`guides/where-to-stop.md`). Do not push anyone further
down the pipeline than they want to go.

## Rules that do not bend
- You cannot hear. Report what you measured, and hand every judgement of sound to the person.
- When they flag a lyric or a time, inspect that audio before changing anything.
- Never edit or delete raw recordings. Back up an approved comp before rebuilding it.
- Ask before anything paid, anything long-running on a GPU, or any install outside the project folder.
- Train a voice model only on the person's own voice or one they have permission to use. Do not help hide that
  a vocal is AI-assisted.
- When a default fails on their material, add what you learned to `reference/lessons.md` in their copy.
