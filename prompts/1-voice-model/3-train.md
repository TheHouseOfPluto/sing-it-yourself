# Train the model

**Goal:** an RVC model of your voice, with checkpoints you can compare.

## Prompt

```
Train an RVC v2 model named <name> on data/<name>/ with Applio, 40 kHz or 48 kHz, RMVPE pitch, on the GPU.

- Save a checkpoint every 20 epochs up to <200> and keep all of them.
- Build the index file too, though the clean recipe sets its weight to 0.
- While it trains, tell me in plain words what an epoch is (one pass over all my clips) and what the loss curve is
  showing. Warn me that a lower loss is not a promise of a better-sounding voice.
- When it finishes, convert the same 20-second test phrase with the checkpoints at 20, 80, 160 and the last
  epoch, level-match them, and give me a page to A/B them blind.
```

## Check it worked
- Pick the checkpoint by ear. On note accuracy the 20-epoch and 160-epoch models measured about the same;
  the difference is tone, which nothing here measures.
- Keep older model versions. A later prompt mixes models word by word, and an older one sometimes wins a word.
