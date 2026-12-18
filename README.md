<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mark-inverted.png" />
  <img src="assets/mark.png" width="96" alt="The Capote mark: horn-rimmed glasses above a pinstripe suit and tie" />
</picture>

# Capote

Meeting notes that never leave your Mac unless you say so.

Capote records your meeting, writes down who said what, and gives you notes
you can skim in half a minute. The recording and the transcription happen on
your own computer.

**[Download for Mac](../../releases/latest)** · [See it at work](https://capote.dev/)

## Your meetings stay yours

Most meeting note-takers work by sending your meeting to their servers.
Capote has no servers.

- **Transcribed on your Mac.** Speech is turned into text by a model that
  runs on your own computer. The recording stays there.
- **Voices stay on your Mac.** Capote learns to tell people apart and
  remembers them for next time. Those voice prints are kept on your computer
  and are never given to any AI.
- **Bring your own AI.** The notes are written by the AI tool you already
  use: Claude Code, Codex or Gemini, on your own login. Capote holds no keys
  or accounts of its own, and starts the tool with as little access as it
  allows: for Claude Code and Codex, the one meeting's folder and nothing else
  on your Mac.
- **Fact boxes, if you switch them on.** An experiment: while recording, a
  product, company or reference that comes up is explained in a small box on
  your screen. Only then do the last lines said go to the AI tool during the
  meeting, and it may search the web with them. It is given no files. If you
  add a TypeSafe key to decide what is worth looking up, those lines go to
  TypeSafe too; without one, a small model on your Mac can decide instead.
- **Your calendar is only read.** Also an experiment: Capote can show the
  next meetings from your Mac's calendar. It reads them on your computer,
  through macOS, and writes and sends nothing.
- **Shared only when you share it.** You can let people on the same network
  read one meeting from your Mac: its notes, transcript and recording, as far
  as you allow, to the people you let in, for as long as you leave it on.
  Nothing is copied to their computer, and your Mac is closed to the network
  again when you stop.
- **Or keep it all local.** Choose Ollama and the notes are written on your
  Mac too. Then nothing about the meeting goes anywhere.
- **No account, no tracking.** There is nothing to sign up for. Capote itself
  goes online for three things only: to fetch its speech models once, to check
  for a new version, which you can switch off, and once a month for a license
  for the model that tells voices apart, which says that this Mac uses it and
  nothing about your meetings.

Everything is kept as ordinary files in a folder you choose, so you can read,
move or delete it without Capote.

## What you get

- Notes sorted by subject, with the decisions and who does what next.
- A transcript with names and times; click a time to hear that moment.
- Names spelled right: keep a list of the words it should know, and a name
  you correct goes on it.
- A recording named after the meeting in your calendar, with who was invited.
- Pictures of the screen when someone says "screenshot this", or
  "Capote, remember this".
- Questions answered about any meeting: "what did we agree on the price?"
- Meetings that change language midway. You choose the languages you speak.
- Notes as a PDF to send on, after you have chosen what goes in.

## Getting started

1. **Download** the `.dmg` from [Releases](../../releases/latest), open it and
   drag Capote to Applications.
2. **Open it.** macOS will refuse the first time, because Capote is not yet
   signed with an Apple certificate. Go to System Settings › Privacy &
   Security, scroll down and choose **Open Anyway**. Once is enough.
3. **Press Record.** Capote offers to download its speech models the first
   time (about 620 MB).

You need a Mac with Apple silicon and macOS 14.2 or newer. For the notes you
need one of Claude Code, Codex, Gemini or Ollama; Capote finds the one you
have. It keeps itself up to date.

## One thing to remember

Tell people you are recording. Capote does not announce itself.
