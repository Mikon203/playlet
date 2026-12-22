# Playlet themes

Playlet themes are small JSON files with the `.theme` extension. They are bundled into the Playlet library at build time.

## Add a theme

1. Create a file in `playlet-lib/src/config/themes/`, for example `my-theme.theme`.
2. Give it a unique lowercase filename. The filename without `.theme` is the theme ID.
3. Add the required metadata and color tokens:

```json
{
  "name": "My Theme",
  "author": "Your Name",
  "colors": {
    "background": "#202020",
    "surface": "#181818",
    "surfaceAlt": "#303030",
    "text": "#FFFFFF",
    "muted": "#AAAAAA",
    "accent": "#A78BFA",
    "focus": "#FFFFFF",
    "success": "#80C080",
    "warning": "#E0B060",
    "error": "#E07070"
  }
}
```

All color values must be six-digit hexadecimal strings. The `name` and the `background`, `surface`, `surfaceAlt`, `text`, `muted`, `accent`, and `focus` color tokens are required.

4. Build Playlet normally. The existing `config/**` package rule includes every `.theme` file automatically.
5. Open **Settings → Appearance → Theme** and select the new theme.

Invalid theme files are ignored by the theme picker. The selected theme is saved in Playlet preferences. If a selected theme is missing or invalid, Playlet falls back to Catppuccin Mocha.

## Built-in themes

- Catppuccin Mocha, Latte, Macchiato, and Frappé
- Nord
- Dracula
- Tokyo Night
- Gruvbox Dark
- Rosé Pine
- OLED Black

Theme files are data only; they do not execute code.