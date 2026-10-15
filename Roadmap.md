# Roadmap

## How the order is decided

Not by date. The specification says to ship incrementally rather than build a
finished v1, so work is grouped by milestone and each one is released when it is
working, at version 0.x. Between milestones, the thing that moves a feature up
or down the list is testing it with the readers it is for.

That means this page describes direction, not a schedule. A feature that turns
out to make the code harder to read does not ship because it was on the list,
and something a tester finds annoying can jump the queue.

The authoritative document is
[accessible-ide-requirements.md](https://github.com/hot-hilux21/accessible-coding/blob/main/accessible-ide-requirements.md).
Its section 10 is the MVP checklist and section 13 is what comes next.

## Where it is

Released at **0.4.0-beta** and working end to end on Windows and in a browser.

### Done

- Python editor with syntax highlighting, and a runner that stops a program
  after ten seconds
- Plain-English errors, translated rather than printed as a traceback
- Five interface languages, with Arabic laid out right to left
- Four bundled reading fonts plus four from the computer, and font uploads
- Text size, line spacing and letter spacing, set for the whole app and
  separately for each pane
- Focus mode: hide the line numbers, or blur every line but the one you are on
- Themes, including a custom theme built from seven colours where the rest of
  the palette is derived so contrast cannot be lost
- Text to speech, with hover reading whose delay and scope you control
- A trace table showing what your variables did during the last run
- A Python shell that keeps what you define between commands
- Save and open for code files
- Settings stored locally, and exportable to move to another machine
- An updater with beta, stable and dev channels, off by default
- Windows installer and portable build, produced by CI from a tagged commit
- A test suite that measures colour contrast rather than trusting it

## Next

- **Code signing.** Applying to SignPath Foundation, then switching it on. See
  [Releases and updates](Releases).
- **Feedback from testers.** The project is developed by trying it with dyslexic
  readers and changing it on the strength of what they say. This is not a
  milestone so much as the thing that decides the others.

## Later

- More languages in the editor. Python is the only language for now, on purpose:
  one language done properly beats several done halfway.
- A custom theme builder with a preview of real code rather than a swatch
- More speech options, including reading a selection rather than a line
- A Linux build. Windows first because that is what the readers this was started
  for are using.

## Not planned

A few things are deliberately out:

- **Anything that sends your code anywhere.** The app is local. An update check
  is the only network call and it is off until asked for.
- **A feature that needs contrast to be traded away.** Panel materials are off by
  default for exactly this reason. Nothing on screen is allowed to be harder to
  read in exchange for looking better.
- **Animations for their own sake.** Movement competes with reading, so nothing
  moves unless the movement is telling you something.

## Asking for something

Feature requests are welcome, especially from the readers this is built for. Say
what you were trying to do and where it got difficult, rather than the feature
by name; that is usually more useful. See [Contributing](Contributing).
