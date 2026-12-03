<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mark-inverted.png" />
  <img src="assets/mark.png" width="96" alt="The Capote mark: horn-rimmed glasses above a pinstripe suit and tie" />
</picture>

# Capote

A small Mac app that records a meeting, transcribes it on your own computer,
tells the voices apart, and has the AI tool you already use write the notes.

Recordings, transcripts and voices stay on your computer. Only the transcript
goes to the AI program you chose, on your own login.

## Download

Get the latest version from [Releases](../../releases/latest): the `.dmg`
file. Open it and drag Capote to Applications.

**Opening it the first time.** Capote is not yet signed with an Apple
developer certificate, so macOS will refuse to open it at first. Open it once,
let macOS say no, then go to System Settings › Privacy & Security, scroll down
and choose **Open Anyway**. This is needed once.

## What it needs

- A Mac with Apple silicon, macOS 14.2 or newer.
- whisper.cpp, which does the transcribing: `brew install whisper-cpp`
- An AI program for the notes: Claude Code, Codex, Gemini or Ollama. Capote
  finds the one you have, including the Claude Code inside the Claude desktop
  app.

On first start Capote offers to download the speech and voice models (about
620 MB, once).

## Worth knowing

- Tell people you are recording. The app does not announce itself.
- Use headphones if you can; otherwise the microphone also hears the others.
- Roughly 1.1 GB of disk per hour for the screen, 30 MB per hour per sound
  track.
