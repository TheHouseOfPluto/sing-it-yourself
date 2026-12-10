# Machine setup

**Goal:** a working Python environment and the command-line tools every later prompt assumes, on macOS, Windows or
Linux, and a clear answer on what this machine can and cannot run.

## Prompt

```
Set up this machine for the vocal tools. Work out the operating system, CPU type and GPU yourself, show me each
install command before running it, and never install Python packages into the system Python.

1. Report what is here: OS and version, CPU (Intel/AMD or Apple Silicon), GPU model and memory, free disk space,
   and which of these already exist: Python 3.10-3.12, git, ffmpeg, rubberband.

2. System tools, using this OS's package manager (Homebrew on macOS; winget, scoop or choco on Windows; apt, dnf
   or pacman on Linux):
   - ffmpeg
   - rubberband, the command-line program (package name is rubberband, rubberband-cli or rubber-band depending
     on the manager). The pitch and time tools call it as a program; a Python package alone is not enough.
   - git
   Confirm each by running its version command from a fresh shell, so PATH problems show up now.

3. Python environment, inside the project folder so it is the same on every OS:
   - create it with `python -m venv .venv` (or `uv venv` if uv is installed)
   - from then on call the environment's own interpreter by path (.venv/bin/python, or .venv\Scripts\python.exe
     on Windows) in every command and script you write. Do not rely on "activate".
   - write requirements.txt and install from it: numpy, scipy, soundfile, librosa, pyloudnorm, pedalboard,
     praat-parselmouth (PSOLA pitch), transformers (phoneme recogniser), plus torch and torchaudio.
   - torch: install the build for this machine from the official selector (CUDA build for an NVIDIA card, the
     default build on Apple Silicon, the CPU build otherwise). Then print which device it will use: cuda, mps or cpu.
   - a Whisper build for word timings: mlx-whisper on Apple Silicon, faster-whisper everywhere else. Hide the
     choice behind one function, transcribe(path) -> words with start and end times.
   - after installing, write the exact versions to requirements.lock.txt (`pip freeze`).

4. Paths and portability rules for every tool you write later:
   - build paths with pathlib from the project root; no hard-coded home folders or drive letters
   - start other programs with a list of arguments, not a shell string
   - local web pages bind to 127.0.0.1 on a free port and print the address
   - model downloads go to the default Hugging Face cache; tell me its location and size

5. Heavy tools get their OWN environments, outside this one, because their pinned versions clash:
   - a voice-conversion front end (Applio for RVC)
   - a source-separation tool (audio-separator)
   Install each as its project documents for this OS and run its smallest self-test.

6. Say what this machine is good for:
   - NVIDIA card with 8 GB or more: training and conversion
   - Apple Silicon or a smaller card: conversion and all the picking, scoring and mixing tools; training is slow
   - CPU only: the picking, scoring and mixing tools
   If training is not practical here, give me the two options (a second machine reached over ssh, or renting a GPU
   by the hour) and what each needs from me. Start nothing paid without asking. If I rent, my recordings and the
   model leave my machine: tell me what is uploaded, and delete it from the rented machine when the job ends.

7. Finish with a self-test script, build/check_env.py, that imports every package, runs ffmpeg and rubberband on a
   one-second test tone, pitch-shifts it, and prints PASS or the exact thing that is missing. I will run it again
   whenever something breaks.
```

## Check it worked
- `build/check_env.py` prints PASS.
- "Preview failed: file not found" from any later tool almost always means the `rubberband` program is missing
  or not on PATH.
- With two GPUs, pin jobs to the right one by bus order (`CUDA_DEVICE_ORDER=PCI_BUS_ID`), or the small card gets picked.
- The phoneme recogniser may also ask for the `espeak-ng` program and the `phonemizer` package; install them when
  it does.
