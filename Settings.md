# Settings

Everything lives in one dialog, opened with **Settings** in the top bar. Changes
are saved as you make them. There is no OK button and nothing to lose by closing
the dialog.

A few settings are also reachable without opening it: the three sliders and the
line-numbers tick in the strip above each pane.

## What is in there

### Reading

| Setting | Range | Notes |
| --- | --- | --- |
| **Font** | 8 bundled or computer fonts, plus your own uploads | See [Accessibility](Accessibility). |
| **Font size** | 12 to 28 | |
| **Font weight** | 300 to 800 | Light through extra bold. |
| **Line spacing** | 1.0 to 2.4 | |
| **Letter spacing** | -0.5 to 4 | |

### Focus

| Setting | Values | Notes |
| --- | --- | --- |
| **Focus mode** | Off, Hide line numbers, Blur other lines | |
| **Blur intensity** | 0 to 1 | How far the other lines fade. |
| **Contrast** | Normal, High | High pushes the palette harder. |

### Theme

| Setting | Values |
| --- | --- |
| **Theme** | High Contrast, Dark, Pastel, Light, Ocean, Forest, Custom |
| **Custom colours** | Seven colours, used to build a custom theme |
| **Highlight colour** | Any hex colour, or empty to follow the theme |
| **Colour wash** | On or off |
| **Panel material** | Off, Frosted, Acrylic, Mica |
| **Panel tint** | Any hex colour, or empty to follow the theme |

## Language

English, Spanish, French, Arabic or Hindi. Arabic switches the layout to right
to left. The change applies to the whole interface, including error messages.

### Speech

| Setting | Values |
| --- | --- |
| **Speech** | On or off |
| **Voice** | Whatever your computer has installed |
| **Voice preference** | Any, Male, Female |
| **Rate** | 0.5 to 2.0 |
| **Read on hover** | Off, Controls, Everything |
| **Hover delay** | 0 to 3000 milliseconds |
| **Read on click** | On or off |

**Test voice** says a sample so you can hear a choice before keeping it.

### Updates

| Setting | Values |
| --- | --- |
| **Check automatically** | On or off. Off by default. |
| **Channel** | Beta, Stable, Dev |

See [Releases and updates](Releases) for what the channels mean and why the
automatic check is off to start with.

## Moving your settings to another computer

At the bottom of Settings:

- **Export** writes your settings to a single JSON file you choose.
- **Import** reads one back in.
- **Reset** puts every setting back to its starting value. This cannot be
  undone, so export first if you are unsure.

## Where the file is

Windows: `%USERPROFILE%\.accessible-ide\config.json`
macOS and Linux: `~/.accessible-ide/config.json`

Fonts you added are in a `fonts` folder beside it.

The file is plain JSON and can be read or hand-edited, but a hand-edited value
that does not make sense is refused rather than obeyed: a font size outside 12
to 28, a colour that is not a plain hex value, or a name that is not one of the
listed choices is ignored, and the app carries on with the previous value. That
is deliberate. A setting that made the screen unreadable would be worse than a
setting that quietly did not apply.

## The numbers are bounded on purpose

Every range above is enforced. A size, a spacing or a colour cannot be set to
something that would make the code unreadable, whichever way it gets set: the
slider, the keyboard, or a hand-edited file. Colours are accepted only as plain
hex values, which rules out a value that carries a second declaration along with
it.

## Running the setup again

**Open the setup again** starts the first-run tour over: language, font, theme
and the short walk through the screen. Useful if somebody else shares the
computer, or if you want to see the font previews again.
