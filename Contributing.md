# Contributing

## License

MIT. Free to use, modify and fork. See
[LICENSE](https://github.com/hot-hilux21/accessible-coding/blob/main/LICENSE).

## How this project takes changes

Core development is solo. **Please ask before sending a pull request.** Changes
are reviewed before merging, and a change that arrives without a conversation
first is likely to sit there.

The most useful contributions are not code:

- **Feedback from dyslexic and neurodivergent readers.** This is the thing the
  project is built for and the thing it most needs. A setting that helps, a
  screen that does not, a message that is still too hard to read: all of it is
  worth hearing.
- **Testing.** The app is meant to be tried by its readers and changed on the
  strength of what they say, not by guessing.
- **Bug reports.** Say what you did, what you expected, and what happened
  instead. See [Troubleshooting](Troubleshooting) first.

## What a change has to pass

These are not preferences. A change that trips any of them is wrong even if it
looks good.

- **`tests/test_contrast.py` passes.** Every colour in every theme is measured
  against its own background at 4.5:1. It is the arbiter for colour, and it runs
  as part of the unit suite.
- **The full test suite passes**, along with `smoke_test.py` and the DOM
  harness. A control renamed in the template and not the script is the failure
  the harness exists to catch.
- **Plain language.** Anything a reader sees, especially an error message, is
  written the way you would say it to a person. No jargon, no marketing words,
  no exclamation marks doing the work of a sentence.
- **Reduced motion is respected.** Anything that moves animates opacity and
  transforms, never width, height or position. Nothing moves without a reason.
- **No new font, colour, radius or size.** The tokens in
  `src/accessible_ide/static/css/style.css` are the vocabulary. A new value is
  drift even when it is an improvement, because a reader who has chosen a theme
  has chosen all of it.
- **Nothing that is a setting is hardcoded.** Fonts, themes, spacing and speech
  behaviour are persisted and read from the config store.
- **Ten seconds is the ceiling on a run.** The desktop app stops a program after
  ten seconds and the public website runs code in a sandbox. A change must not
  quietly widen either.

## Writing an error message

The pattern is what went wrong, and then what to try. For example, an
`IndentationError` does not say `unexpected indent`; it says that Python groups
code blocks with spaces and that the indentation needs to be consistent.

An error a reader cannot act on is not finished. If a message needs a footnote
to be understood, write it again.

## Working on the interface

The interface is one page, one stylesheet and one script, and a large share of
the tests check the contract between them. Before changing a control, read
[Architecture](Architecture) and run the harness; it is quick and it catches the
mistake that would otherwise stop the whole page.

Colour work starts at the theme table in `src/accessible_ide/routes.py`, which is
the single source of truth for both the editor and the chrome around it. Change
it there and the settings screen and the editor move together.

## Reporting a problem

Open an issue at
[github.com/hot-hilux21/accessible-coding/issues](https://github.com/hot-hilux21/accessible-coding/issues).

Useful things to include:

- Whether you are on the web version, the installer, or the portable build.
- What you did, step by step.
- What you expected, and what happened instead.
- The exact wording of any message, rather than a paraphrase of it.

Do not paste anything private. Your code is yours, and a bug report does not
need it.
