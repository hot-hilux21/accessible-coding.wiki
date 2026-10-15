# Accessibility

This is the part of the app that everything else is arranged around. The rule
behind all of it: nothing on screen may cost contrast, and nothing may move
without being asked to.

## Reading fonts

Four fonts come with the app, so they work offline and need no download:

| Font | Why it is here |
| --- | --- |
| **OpenDyslexic** | Designed for readers with dyslexia. The default. |
| **Atkinson Hyperlegible** | Designed to stay clear at small sizes and low contrast. |
| **Lexend** | Designed for reading ease, and variable, so any weight in between works. |
| **Nunito** | Rounded and open, which many readers find easier to track. |

Four more come from your own computer, so they only appear if you have them:
**Calibri**, **Arial**, **Comic Sans MS** and **Courier New**.

You can also add your own font. Drop in a `.ttf`, `.otf`, `.woff` or `.woff2`
file up to 5 MB and it is copied into your settings folder and offered
alongside the rest. The file is checked properly rather than by its name, so a
file renamed to `.ttf` is refused with an explanation instead of being loaded
and silently rendering nothing.

Font weight is adjustable, from light through to bold. The bundled fonts that
are variable render anything in between; the others use their nearest real face.

## Text size and spacing

Text size, line spacing and letter spacing are set in Settings, and each pane
can be given its own values from the strip above it. Spacing is the setting
that helps most with tracking, and it is deliberately easy to reach.

## Focus mode

Two ways to quieten the screen while you read:

- **Hide the line numbers** removes the number column entirely, so the code
  starts at the left edge.
- **Blur other lines** fades every line except the one your cursor is on. How
  far it fades is adjustable, and the fades are real fades rather than
  disappearing text.

The editor strip also carries the line numbers as a tick, so you can turn the
number column off without opening Settings.

## Themes

| Theme | Notes |
| --- | --- |
| **High Contrast** | The default. Black background, white text. |
| **Dark** | A softer dark background. |
| **Pastel** | Low saturation, for readers who find strong colour tiring. |
| **Light** | Dark text on a light background. |
| **Ocean** | A dark theme with blue-green tones. |
| **Forest** | A dark theme with green tones. |
| **Custom** | Yours, built in Settings. |

Every code colour in every theme is measured against its own background at
4.5:1, the WCAG 2.1 AA requirement for body text. `tests/test_contrast.py` is
the thing that does the measuring, and it has to pass before any visual change
lands. That includes the light themes, which are the ones a contrast check
usually catches.

**Custom** lets you pick seven colours: the background, the text, and the
colours for keywords, strings, comments, numbers and function names. The rest of
the palette is worked out from those by the app, so a custom theme cannot land
on a combination that fails the contrast rule.

Two other settings sit alongside the themes:

- **Highlight colour** tints the line your cursor is on. It is drawn as a tint
  of the theme's own background rather than a strong colour, because a strong
  colour behind text is how a highlight hides the text it is meant to help.
- **Panel material** gives the panels a see-through finish imitating acrylic or
  mica. It is off by default on purpose: a see-through surface costs contrast,
  and contrast is the one thing this app does not trade away.

## Text to speech

Speech can be turned on for reading your code and for hearing what the screen
says. What is available depends on what your computer has installed.

- **Read line** speaks the line the cursor is on.
- **Hover** can read out a control under the pointer, or the words on the page
  as well. There is a delay before it starts, so passing the pointer over a row
  of buttons does not start a queue of voices.
- **Click to speak** reads a control out when it is pressed.
- **Voice** and **rate** choose which voice and how fast. The speech system does
  not report whether a voice is male or female, so the gender preference applies
  to whatever is installed rather than being a promise.
- **Test voice** says a sample line so you can hear a choice before keeping it.

## Plain-English errors

Errors are translated. A `KeyError` becomes a sentence saying you are trying to
use a dictionary key that does not exist, and an `IndentationError` says that
Python groups code blocks with spaces and the indentation needs to be
consistent. The wording is in the same five languages as the rest of the
interface.

## Movement

Anything that animates uses opacity and position transforms, never changes to
width, height or layout, so opening a panel cannot reflow the line you are
reading.

Reduced motion follows your operating system setting until you choose
otherwise. Once you have chosen in the app, that choice is what is used.

## Keyboard

Every control can be reached with `Tab`, every control shows a focus ring, and
the targets are at least 44px so a tremor or a stylus can hit them. See
[Keyboard shortcuts](Keyboard-Shortcuts).

## Languages

The interface is available in English, Spanish, French, Arabic and Hindi.
Arabic switches the interface to right to left.

## If something is hard to use

That is worth reporting. The app is developed by testing it with dyslexic
readers, so a setting that helps, or a screen that does not, is the most useful
thing to hear about. See [Contributing](Contributing).
