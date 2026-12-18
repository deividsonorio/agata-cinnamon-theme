# Agata Cinnamon Theme
v1.1.5

Cinnamon themes inspired by the [Nord](https://www.nordtheme.com/) color palette
and based on [vinceliuice's Jasper GTK theme](https://github.com/vinceliuice/Jasper-gtk-theme).

- [Agata-Nord-Dark](Agata-Nord-Dark/)
- [Agata-Nord-Light](Agata-Nord-Light/)

Each theme directory follows the Cinnamon Spices layout:

```
<UUID>/
├── info.json
├── screenshot.png
├── README.md
└── files/
    └── <UUID>/
        └── cinnamon/cinnamon.css
```

## What's New in v1.1.5

- Fix GTK 3 theme parsing errors (e.g. `Theme parsing error: gtk.css: Junk at end of value for background-color` when launching Nemo): remove the unsupported `!important` flag from the dialog button rules.
- Fix GTK 4 theme parsing errors: replace the GTK 3-only `gtkmix()` color function with the equivalent precomputed colors, and fix the invalid `Opacity()` and `border-radius` values.
- Fix the color swatch "add color" button selector (`colorswatch#add-color-button`) in the GTK 3 and GTK 4 themes.

## License

Distributed under the terms of the GPL-3.0 license. See [COPYING](COPYING).
