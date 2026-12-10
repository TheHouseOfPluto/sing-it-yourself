# Word picker for real takes

**Goal:** the engine's scores can't hear what you hear. Put your ear in the loop: it ranks, you choose, it builds.

**Full layout, control by control, with the reasons:** `tools/word-picker.md`. Give that page to your agent with this prompt.

## Prompt

```
Build a local web page on top of the real-takes engine.

- For every word of the section, rank all my takes by how close that word is to the target, with each take
  already tuned and timed exactly as it would be used. Show the score and its parts.
- Click a take to hear that word in context (the phrase around it), then the target for comparison.
- I pick per word or per phrase. Picks are saved and are binding for every later engine run.
- "Build" renders the section from my picks. Each take is processed once as a whole; a change of take is placed at
  the quietest point near the word boundary.
- Under the result, list checks: any take change that lands mid-note, any artifact found, and the similarity score
  before and after.
- Keep a dated backup of picks and comp before each build, with one-click restore.
```

## Check it worked
- Change one word, build, and confirm only that stretch changed (the tool should report it).
- When no take has the word right, that is a recording problem. Re-sing the phrase; don't ask processing to invent it.
