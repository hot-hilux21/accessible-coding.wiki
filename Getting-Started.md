# Getting started

## What you need

- **Desktop app:** Windows 10 or 11.
- **Browser version:** any current browser. Nothing to install.

## Install on Windows (recommended)

1. Download [AccessibleIDE-Setup.exe](https://github.com/hot-hilux21/accessible-coding/releases/download/beta/AccessibleIDE-Setup.exe).
2. Run it. Windows will warn you that the publisher is unknown, because the
   build is not code signed yet. Click **More info**, then **Run anyway**.
3. Choose any install folder.
4. Leave **Install Python and add it to PATH** ticked unless you already have
   Python and would rather keep your own. The installer also adds the Microsoft
   Visual C++ runtime and the WebView2 runtime the app needs.
5. Choose whether you want a Start Menu entry and a desktop shortcut.
6. Finish. AccessibleIDE opens in its own window, with no browser involved.

## Run the portable version instead

1. Download [AccessibleIDE.exe](https://github.com/hot-hilux21/accessible-coding/releases/download/beta/AccessibleIDE.exe).
2. Double-click it. It opens in its own window with no install.

The portable build uses the Python already on your computer. If there is none,
use the installer instead, which brings its own.

Either way the app needs the Microsoft Edge **WebView2 runtime**. It is part of
Windows 10 and 11 already, and the installer adds it if it is somehow missing.

## Use it in a browser

Open [accessible-coding.onrender.com](https://accessible-coding.onrender.com).

The browser version cannot do everything the desktop app does. It runs your code
in a sandbox that refuses anything touching the network or the filesystem, so
`import os` and `open()` are refused with an explanation rather than allowed.
The desktop app runs ordinary Python with no such limits.

## The first run

The first time the app opens it shows a short setup, one step at a time:

1. **Language** English, Spanish, French, Arabic or Hindi.
2. **Font** OpenDyslexic by default, with the other bundled fonts beside it and
   a preview of each.
3. **Theme** High Contrast by default, with the others beside it.
4. **A short tour** of where things are.

Your answers are saved as you go. You can open the setup again later from
Settings, which is useful if somebody else shares the computer and wants their
own font and theme.

## Where your settings live

Everything you change is saved straight away to a single file:

- Windows: `%USERPROFILE%\.accessible-ide\config.json`
- macOS and Linux: `~/.accessible-ide/config.json`

Fonts you add yourself are copied into `fonts` beside that file. Nothing else is
written anywhere, and nothing is sent anywhere unless you ask for an update
check. See [Settings](Settings) for what is in the file and how to move it.

## Next

- [Using AccessibleIDE](Using-AccessibleIDE) to find your way around the screen.
- [Accessibility](Accessibility) for the fonts, focus modes and themes.
- [Keyboard shortcuts](Keyboard-Shortcuts) if you would rather not use a mouse.
