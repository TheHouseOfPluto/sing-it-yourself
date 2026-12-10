# Artifact check

**Goal:** find the clicks, dropouts and buzzes processing leaves behind, before you do.

## Prompt

```
Write build/pure_artifacts.py. Compare my processed comp with the target and list:
  click    2-12 kHz energy rising more than 12 dB within 3 ms where the target has no such jump
  dropout  inside a sung word, level falling more than 15 dB for 15 to 80 ms while the target keeps singing
  buzz     voiced frames where my pitch jumps more than 4 semitones from one frame to the next (octave slips)
  silence  any run of exact digital zero inside a phrase
Tag each with the song time, the nearest word, and whether it sits on a join. Write artifacts.json and export a
2-second clip around each so I can audition them from one page.
For each artifact, trace which stage introduced it by rendering that stretch with stages switched off one at a time.
```

## Check it worked
- Plant a click by hand and confirm it is found.
- An empty report does not mean it sounds good. It means these four faults are absent.
