# Releases and updates

## Where it is now

The newest release is **0.4.0-beta**. The app ships incrementally rather than
waiting for a finished v1: each release is a working program, tagged and
published, and the next one builds on it.

## What is in a release

| File | What it is |
| --- | --- |
| `AccessibleIDE-Setup.exe` | The installer. Installs to a folder you choose, brings Python and the two runtimes, and makes shortcuts. |
| `AccessibleIDE.exe` | The portable build. One file, no install. |
| `version.json` | The manifest the app reads to find an update. Not something you download by hand. |

## Channels

A channel is a fixed address the app checks. It is not a mailing list and not a
branch: it is one manifest, pointing at one release.

| Channel | Moves when | Meant for |
| --- | --- | --- |
| **Beta** | every tagged release | the working channel, and the default |
| **Stable** | a tag with no pre-release suffix | a finished change, without the work in progress in between |
| **Dev** | every push to `main` | following development closely. Opt in; nothing links to it. |

Beta is the default because it is the channel actually being worked on. A reader
who has never chosen should not be parked on a channel waiting for a first
release.

The two download links on [Home](Home) point at the beta channel, which is why
they always fetch the newest build.

## A channel never moves backwards

Every tagged release runs a guard before it publishes. If the version is older
than the one already on the channel, the release fails instead of publishing.

This is not tidiness. The app decides whether an update exists by comparing
versions. A channel that moved backwards would leave every reader on it being
told there is nothing newer, permanently, with nothing anywhere raising an
error. Failing the run is the only place that can be caught.

## Checking for updates

**Settings, Updates:**

- **Check for update** asks now and shows you what it finds.
- **Install update** downloads the newer build and stages it. The new version
  starts the next time the app does.
- **Check automatically** does the check on its own from then on. It is **off by
  default**.

The automatic check is off because the app runs on your own computer, and it
should not tell a server you never agreed to hear from that you have opened it.
Being told about a fix is worth something, but it is not worth your address by
default. Pressing the button always works; the switch is only about doing it
without being asked.

## Code signing

The Windows builds are **not code signed yet**, so Windows shows "Windows
protected your PC" the first time you run one. Click **More info**, then **Run
anyway**.

Signing is being arranged through [SignPath Foundation](https://signpath.org/),
which issues code signing certificates to open source projects at no cost and
keeps the private key on their own hardware security module, so a build in the
cloud can use it without a physical token. The workflow has been wired up and is
switched off until that is approved.

Two things worth knowing about what signing will and will not do:

- It replaces "unknown publisher" with a publisher name. It does not remove the
  warning on the first signed release, because Microsoft builds up a reputation
  for a certificate over time and downloads. The warning is still there for a
  while after, but it names who signed it.
- It is also what ties the file you download to the code in this repository,
  which is worth having on its own.

The full plan, including what was considered and rejected, is in
[docs/code-signing.md](https://github.com/hot-hilux21/accessible-coding/blob/main/docs/code-signing.md).

## Older versions

All releases are at
[github.com/hot-hilux21/accessible-coding/releases](https://github.com/hot-hilux21/accessible-coding/releases).
An older build is worth keeping if a newer one disagrees with your machine; the
settings file in your home folder is portable between them.
