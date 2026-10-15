# Using AccessibleIDE

## The screen

The window is split into panes:

- **Editor** on the left, where you write Python.
- **Output** at the top right, where a run's printed text appears.
- **Python shell** at the bottom right. It starts closed and costs nothing until
  you open it.
- **Trace window** floats over everything and only appears when you ask for it.

The lines between the panes can be dragged. They can also be moved from the
keyboard: put focus on one and use the arrow keys, or `Home` and `End` to go to
the ends. A screen reader hears the current size as a percentage.

## The strip above each pane

Each pane carries a thin strip at its top. The arrow on the left opens a row of
three sliders for that pane alone:

- **A** text size
- **↕** line spacing
- **↔** letter spacing

Each pane keeps its own values. A pane you have never touched follows the
reading settings instead, so changing those still moves everything together
until you adjust one pane deliberately.

The editor's strip also has a **Line numbers** tick. Untick it to hide the
numbers beside the code, which some readers find quieter. Tick it again to bring
them back.

## Running code

Press **Run**, or `Ctrl+Enter`, or `Cmd+Enter` on a Mac. The whole editor runs,
not just a selection.

A run is stopped after ten seconds. The output pane shows what the program
printed, and an error shows in the panel underneath in plain English rather
than as a Python traceback. The original exception is never thrown away; the
message is written so that it says what went wrong and what to try.

**Clear** empties the output pane. It does not touch your code.

## The trace table

**Trace** opens a table of what your variables did during the last run, one row
per change, so you can see a value grow or a list fill up without adding
`print` calls everywhere.

- The button stays disabled until something has been run.
- Long runs are capped, and the table says so when it has been cut short rather
  than quietly showing you part of the story.
- The table floats so it does not push your code around, and it can be moved out
  of the way by its grip. From the keyboard, focus the grip and use the arrow
  keys, or `Home` to put it back.

## The Python shell

**Shell** opens a live Python session below the output. Anything you define in
it stays defined for the next command, so you can try things out step by step
next to the code you are writing.

The shell is a separate session from the editor. Running the editor does not
clear it, and clearing the shell does not touch your code. Closing the shell
hands the session back and leaves the window as it was.

## Saving and opening

**Save** writes your code to a `.py` file wherever you choose. **Open** loads one
back in. Both use the ordinary Windows file dialogs, so your code lives in
ordinary files in ordinary folders, not inside the app.

## Text to speech

**Read line** speaks the line your cursor is on. Settings has a fuller set of
speech options, including what a hover should read aloud and how long it should
wait first. See [Accessibility](Accessibility).

## Settings and quitting

**Settings** opens everything else: fonts, themes, focus mode, contrast,
language, speech, updates, and the setup tour again. See [Settings](Settings).

**Quit** closes the app. It is in the sidebar footer, which is only shown in the
desktop version.
