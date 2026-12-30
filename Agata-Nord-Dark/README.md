## Agata-Nord-Dark
v1.1.7

A dark theme inspired by the [Nord](https://www.nordtheme.com/) color palette,
based on [vinceliuice's Jasper GTK theme](https://github.com/vinceliuice/Jasper-gtk-theme).

This is a complete, self-contained theme package. It includes the Cinnamon theme
along with matching GTK2, GTK3, GTK4 and Metacity themes.

## Installation

Install it from [Cinnamon Spices](https://cinnamon-spices.linuxmint.com/themes)
using Cinnamon's Themes module, or download it from the same page and extract
the archive into your `~/.themes` directory.

Then select `Agata-Nord-Dark` as the Desktop, Controls and Window Borders theme
in the Cinnamon Themes module.

## What's New in v1.1.7

- GTK 4: fix hard-to-see header bar buttons in Velocitty. The header bar of Velocitty terminal windows (background, title, buttons and window controls) now follows the terminal palette instead of the theme colors.

## What's New in v1.1.6

- Fix the GTK 2 theme in Agata-Nord-Light: it shipped the same GTK 2 files as Agata-Nord-Dark, so GTK 2 applications (e.g. Eclipse/SWT) rendered dark even with the Light theme selected. It now ships a light `gtkrc` color scheme and light-surface GTK 2 assets.
- Match the GTK 2 theme to the Nord palette in both themes: the `gtkrc` colors follow the GTK 3 theme, and the accent-colored GTK 2 assets (checked checkboxes, radio buttons, active entries and combo boxes) use the Nord accent `#81A1C1`.

## What's New in v1.1.5

- Fix GTK 3 theme parsing errors (e.g. `Theme parsing error: gtk.css: Junk at end of value for background-color` when launching Nemo): remove the unsupported `!important` flag from the dialog button rules.
- Fix GTK 4 theme parsing errors: replace the GTK 3-only `gtkmix()` color function with the equivalent precomputed colors, and fix the invalid `Opacity()` and `border-radius` values.
- Fix the color swatch "add color" button selector (`colorswatch#add-color-button`) in the GTK 3 and GTK 4 themes.

## Credits

Based on [Jasper GTK theme](https://github.com/vinceliuice/Jasper-gtk-theme)
by vinceliuice.

## License

Distributed under the terms of the GPL-3.0 license. See [COPYING](COPYING).
