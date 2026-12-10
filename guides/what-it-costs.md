# What it costs

Figures marked "measured" come from the author's project logs. Recording and comping time depend on the song and on you, so they are not listed.

## Time
| Step | How long |
|---|---|
| First result, zero-shot (`0-setup/0-first-result-in-an-hour.md`) | about an hour, mostly installs |
| Recording training data | about an hour of singing for 20 to 40 usable minutes |
| Training one RVC model, 160 epochs, 2,370 clips | about 4 hours on an RTX 3090 (measured: 1.5 minutes per epoch) |
| Converting a full song with the clean recipe | minutes |

## Money
- Software: everything here is free and open source. The coding agent is the paid part; a monthly subscription to one is enough.
- GPU: an NVIDIA card with 8 GB trains RVC; the author used a 24 GB card. Renting a similar card by the hour is
  the alternative; one model is an afternoon of rental. Check current prices; start nothing paid without a cap.
- Mic and interface: whatever you have. The room matters more.

## Disk
- One trained model with every checkpoint kept: 7 to 24 GB (measured)
- The author's whole voice-model workspace, three model versions and nine songs: about 50 GB (measured)

## Where the time really goes
Listening. The tools shrink the search from twenty takes to three; choosing is still yours.
