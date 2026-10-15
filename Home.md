# AccessibleIDE

AccessibleIDE is a free, open source Python editor built for dyslexic and
neurodivergent learners. It runs as a Windows desktop app, or in a browser
with nothing to install.

Python only, for now. Offline by default: your code and your settings stay on
your own computer.

## Get the app

| Where | What it is | Download |
| --- | --- | --- |
| Windows installer | Installs the app to a folder you choose, and adds Python, the Visual C++ runtime and the WebView2 runtime it needs | [AccessibleIDE-Setup.exe](https://github.com/hot-hilux21/accessible-coding/releases/download/beta/AccessibleIDE-Setup.exe) |
| Windows portable | One file, no install, opens in its own window | [AccessibleIDE.exe](https://github.com/hot-hilux21/accessible-coding/releases/download/beta/AccessibleIDE.exe) |
| Browser | Nothing to install | [accessible-coding.onrender.com](https://accessible-coding.onrender.com) |

The Windows builds are not code signed yet, so Windows shows a warning the first
time you run one. [Getting started](Getting-Started) says what to click, and
[Releases and updates](Releases) explains where signing is up to.

## Start here

- **[Getting started](Getting-Started)** install it on Windows or open the web version, and what happens on the first run.
- **[Using AccessibleIDE](Using-AccessibleIDE)** the screen, the panes, running code, the trace table and the Python shell.
- **[Accessibility](Accessibility)** fonts, focus and blur modes, themes, text to speech, and the rules the colours are held to.
- **[Settings](Settings)** every setting, where it is stored, and how to move it to another computer.
- **[Keyboard shortcuts](Keyboard-Shortcuts)** every key the app answers to.
- **[Troubleshooting](Troubleshooting)** the warnings and messages you may meet, and what they mean.

## For people working on it

- **[Building from source](Building-from-Source)** run it from a checkout, run the tests, build the exe and the installer.
- **[Architecture](Architecture)** how the pieces fit together.
- **[Roadmap](Roadmap)** what is done, what is next, and how the order is decided.
- **[Contributing](Contributing)** license, how to send a change, and what a change has to pass.

## Why it exists

Most editors are built for people who read fluently. Every part of this one is
built around the opposite assumption: that reading the screen is the hard part,
and that the tool should not add to it. That shapes the fonts, the focus modes,
the way errors are written, and the rule that nothing on screen may cost
contrast for the sake of looking nicer.
