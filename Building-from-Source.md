# Building from source

## What you need

- **Python 3.12 or newer**, on `PATH`.
- **Node.js**, only for the front-end harness in the test suite.
- **Windows**, only if you want to build the exe or the installer.

## Run it from a checkout

```bash
git clone https://github.com/hot-hilux21/accessible-coding.git
cd accessible-coding
pip install -r requirements.txt
python app.py
```

The app opens in its own window, the same as the installed version. It runs a
local Flask server in a background thread and shows the interface in a native
WebView2 window, so no browser is involved.

For the browser version during development, run a WSGI server against `wsgi.py`:

```bash
gunicorn wsgi:app
```

## Run the tests

```bash
python smoke_test.py
```

```bash
PYTHONPATH=src python -m unittest discover -s tests -t . -v
```

```bash
node tests/dom_harness.js
```

The three cover different things and all of them matter:

- **`smoke_test.py`** starts the app and drives the real HTTP endpoints,
  including running code and reading the trace back.
- **The unit suite** covers the server, the config store, the translations, the
  colour maths and the contracts between the template, the stylesheet and the
  script.
- **`tests/dom_harness.js`** loads `app.js` against a stub DOM built from the
  rendered page and checks the wiring. It is the only thing that catches a
  control that was renamed in one file and not the other, which in a
  single-file front end stops the whole page rather than one feature.

`tests/test_contrast.py` is part of the unit suite and is the arbiter for
colour. It measures every theme's colours against their backgrounds at the
WCAG 2.1 AA ratio of 4.5:1, and it has to pass before any visual change lands.

## Build the Windows exe

```bash
pip install pyinstaller
pyinstaller AccessibleIDE.spec --noconfirm
```

The result is `dist/AccessibleIDE.exe`, a single file with no install.

## Build the installer

The installer ships the app as a folder rather than one file, so it starts
faster and updates in place:

```bash
pyinstaller AccessibleIDE-onedir.spec --noconfirm
```

Then compile `installer.iss` with [Inno Setup](https://jrsoftware.org/isinfo.php)
7\. The script expects the onedir build in `dist/AccessibleIDE/` and the
prerequisite installers in `installer/prereqs/`:

- `python-3.13.16-amd64.exe`
- `vc_redist.x64.exe`
- `MicrosoftEdgeWebview2Setup.exe`

CI downloads those three; for a local build, put them there yourself. Both
`installer/prereqs/` and `installer/*.exe` are ignored by git, since they are
large binaries that CI fetches.

Compiling writes `installer/AccessibleIDE-Setup.exe`.

## The version number

The version is written in two places, and they have to agree:

- `src/accessible_ide/__init__.py`
- `installer.iss` (`#define MyAppVersion`)

`tools/stamp_version.py` writes both from one value, which is what CI calls:

```bash
python tools/stamp_version.py stamp --version 0.4.0-beta
```

## What CI does

| Workflow | Runs on | Does |
| --- | --- | --- |
| `.github/workflows/build-release.yml` | a `v*` tag | tests, builds the exe and the installer, creates the release, moves the channels |
| `.github/workflows/build-exe.yml` | every push to `main` | tests, builds both, updates the `dev` release |

Both build the installer the same way, on `windows-latest`, with Inno Setup 7
installed by the workflow. A tagged release also runs the channel guards in
`tools/check_publish.py`, which refuse a run that would move a channel
backwards, because a reader who is offered a version older than the one they
are running would never be offered an update again.

Code signing is wired into the release workflow and switched off until the
SignPath organization id is set. See
[Signing the Windows build](https://github.com/hot-hilux21/accessible-coding/blob/main/docs/code-signing.md).
