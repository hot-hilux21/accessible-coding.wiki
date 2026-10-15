# Troubleshooting

## Windows says "Windows protected your PC"

Click **More info**, then **Run anyway**.

This appears because the builds are not code signed yet. Signing is being set
up through [SignPath Foundation](https://signpath.org/), which issues
certificates to open source projects at no cost and keeps the signing key on
their own hardware, so it works with a cloud build. Until that is approved,
Windows has nothing to check the download against and warns instead. See
[Releases and updates](Releases).

Being signed will not remove the warning immediately either. Microsoft builds up
a reputation for a certificate over time and downloads, so there is a period
after the first signed release when the warning is still there but names a
publisher.

## The window opens blank or white

The desktop app draws itself in the Microsoft Edge WebView2 runtime. If the
window opens but stays empty, that runtime is missing or broken.

- The installer adds it if it is absent, so run the installer again and leave
  that box ticked.
- Otherwise install it from Microsoft's
  [WebView2 page](https://developer.microsoft.com/microsoft-edge/webview2/),
  then start the app again.

## The portable version says Python was not found

The portable `AccessibleIDE.exe` uses the Python on your computer. If there is
none, use the installer instead: it installs Python, puts it on `PATH`, and
configures itself not to need anything else.

## The web version refuses `import os`, or `open()`

That is the sandbox, not a bug. On the public website your code runs on a server
shared with other people, so anything that reaches the filesystem or the network
is refused:

- `import os`, `sys`, `subprocess`, `socket`, `pathlib`, `shutil` and similar
  modules
- `open()`, `eval()`, `exec()`, `input()` and similar builtins
- names in double underscores, which is how Python's internals are reached

The refusal is explained in the output pane in plain words rather than as a
traceback. The desktop app runs ordinary Python with no such limits, so install
it if you need a module the sandbox does not allow.

## A run is refused with a message about trying again later

The public website limits how often it will run code, to keep one visitor from
using the machine for everybody. Ten runs a minute is the limit. Wait a moment
and press Run again.

The Python shell has its own, higher limit, since a shell session is meant to be
used step by step.

## A run stops on its own

Programs are stopped after ten seconds. This is what stops an accidental endless
loop from freezing the window. If yours needs longer, run it outside the app.

## A setting did not apply

Settings with a fixed set of values ignore anything else. A font size outside 12
to 28, a colour that is not a plain hex value, or a name that is not one of the
listed choices is refused and the previous value is kept, rather than being
obeyed and producing a screen that cannot be read.

If a value was changed by hand in the config file, change it back in Settings
and it will be written correctly.

## Something looks wrong and I want to start over

- **Settings, Reset** puts every setting back to its starting value.
- **Settings, Open the setup again** reruns the first-run tour, which is the
  quickest way back to a font and theme you can read.
- Deleting the config file does the same thing more thoroughly:
  `%USERPROFILE%\.accessible-ide\config.json` on Windows,
  `~/.accessible-ide/config.json` elsewhere. Your code files are not kept there
  and are not touched.

Export your settings first if you want them back.

## Reporting something

If none of the above fits, the problem is worth reporting. Say what you did,
what you expected, and what happened instead. See
[Contributing](Contributing).
