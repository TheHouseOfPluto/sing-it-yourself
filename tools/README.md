# The tools, section by section

The prompts tell an agent *how* to build each tool. These pages describe *what the finished tool looks like*: every
area of the screen, what each control does, and why it earned its place. Hand the page to your agent along with the
prompt, or read it first to decide which parts you want.

Every tool is a local web page backed by a small Python server. None of them replaces your ears; each one shrinks a
search (twenty takes to three, forty words to the four that need work) so your ears are spent where they matter.

## How they connect

```
 recordings ──► TAKE PICKER ──► WORD OPTIMISER ──► VOCAL EDITOR ──► SONG LEVELLER ──► export / master
                line by line     word by word       note by note     section by section
                     │                 ▲
                     │                 │ target
                     └──► WORD PICKER (real takes only) ──┘
```

| Tool | Unit you work in | Question it answers | Page |
|---|---|---|---|
| Take picker | a sung line | Which take of this line is the keeper, and how should the section sound? | [take-picker.md](take-picker.md) |
| Word optimiser | a word | Which render or take sings *this word* best, and can I reshape it? | [word-optimiser.md](word-optimiser.md) |
| Vocal editor | a note | This one note is flat, or this word is late. Fix just that. | [vocal-editor.md](vocal-editor.md) |
| Word picker | a word, real takes only | Which of my own recordings is closest to the version I like? | [word-picker.md](word-picker.md) |
| Song leveller | a section | Is the vocal sitting right against the music, all the way through? | [song-leveller.md](song-leveller.md) |

## Design rules they all share

- **Everything is heard in the song.** A take that wins solo often loses in the track, so every play button has the
  music under it by default, starting a little before the thing you clicked.
- **Nothing is destroyed.** Raw recordings are never touched; every pick, slider and edit is a small saved file that
  is re-applied on each rebuild; every rebuild keeps the one before.
- **Measured first, chosen by ear.** The tool ranks and flags; you pick. Every score can be overruled by a click.
- **Changes flow downstream.** A pick in the take picker re-tunes, re-applies effects, and is what the word
  optimiser, vocal editor and leveller see next.
- **Tooltips explain in plain words.** Every control says what it does and what a sensible value is. Ask your agent
  to write these; they are what makes the tool usable a month later.
