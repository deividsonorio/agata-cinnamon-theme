## Agata-Nord-Light
v1.1.5

A light theme inspired by the [Nord](https://www.nordtheme.com/) color palette,
based on [vinceliuice's Jasper GTK theme](https://github.com/vinceliuice/Jasper-gtk-theme).

This is a complete, self-contained theme package. It includes the Cinnamon theme
along with matching GTK2, GTK3, GTK4 and Metacity themes.

## Installation

Install it from [Cinnamon Spices](https://cinnamon-spices.linuxmint.com/themes)
using Cinnamon's Themes module, or download it from the same page and extract
the archive into your `~/.themes` directory.

Then select `Agata-Nord-Light` as the Desktop, Controls and Window Borders theme
in the Cinnamon Themes module.

## What's New in v1.1.5

- Fix GTK 3 theme parsing errors (e.g. `Theme parsing error: gtk.css: Junk at end of value for background-color` when launching Nemo): remove the unsupported `!important` flag from the dialog button rules.
- Fix GTK 4 theme parsing errors: replace the GTK 3-only `gtkmix()` color function with the equivalent precomputed colors, and fix the invalid `Opacity()` and `border-radius` values.
- Fix the color swatch "add color" button selector (`colorswatch#add-color-button`) in the GTK 3 and GTK 4 themes.

## Credits

Based on [Jasper GTK theme](https://github.com/vinceliuice/Jasper-gtk-theme)
by vinceliuice.

## License

Distributed under the terms of the GPL-3.0 license. See [COPYING](COPYING).
