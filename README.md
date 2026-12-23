# Amberpunk for Standard Notes

An amber-phosphor terminal theme for [Standard Notes](https://standardnotes.com/), forked from [Cypherpunk](https://github.com/nickstruglia/standard-notes-cypherpunk) by Nick Struglia (MIT License).

This fork replaces the original green-phosphor palette with a warm amber terminal aesthetic while preserving the original project's build pipeline, manifest generation, and WCAG contrast checks.

## Installation

### Desktop and Android
1. Open **Preferences → Plugins → Install Custom Plugin**.
2. Paste one or more of the URLs below and confirm:
   - **Theme (Amberpunk):** `https://marcosdiasalves.github.io/standard-notes-amberpunk/ext.json`
   - **Rain layer (optional):** `https://marcosdiasalves.github.io/standard-notes-amberpunk/rain/ext.json`
   - **Scanlines layer (optional):** `https://marcosdiasalves.github.io/standard-notes-amberpunk/scanlines/ext.json`
3. Select **Amberpunk** from the theme palette menu at the bottom of the sidebar.

### Web App
The web app (`app.standardnotes.com`) does not install external plugin URLs directly. Install the theme on Desktop or Android first so it syncs via your account.

## Color Palette

### Core Theme Variables (`src/amberpunk.css`)

| Variable | Color | Role |
| :--- | :--- | :--- |
| `--cp-void` | `#080604` | Main background |
| `--cp-panel` | `#140f0a` | Sidebar and secondary panels |
| `--cp-raised` | `#1f170f` | Raised surfaces and inputs |
| `--cp-raised-2` | `#2b1e10` | Secondary raised surfaces |
| `--cp-hover` | `#291c08` | Hover states |
| `--cp-selected` | `#33220a` | Selected items |
| `--cp-text` | `#ffdca8` | Primary text |
| `--cp-text-soft` | `#f2c480` | Soft body text |
| `--cp-muted` | `#b88438` | Muted text |
| `--cp-subtle` | `#c29044` | Subtle text and placeholders |
| `--cp-dim` | `#8f6a32` | Dimmed labels and accents |
| `--cp-line` | `#9c6a22` | Borders and dividers |
| `--cp-line-strong` | `#8a5e22` | Emphasized borders |
| `--cp-phosphor` / `--cp-amber` | `#ffb000` | Primary accent |
| `--cp-ink` | `#1a1000` | Dark ink on amber accents |
| `--cp-red` | `#ff4d4d` | Danger / error states |
| `--cp-glow` | `rgb(255 176 0 / 0.45)` | Text and UI glow effects |

### Additional Stylekit & Manifest Colors

| Variable / Element | Color |
| :--- | :--- |
| `--sn-stylekit-info-color-darkened` | `#cc8c00` |
| `--sn-stylekit-passive-color-0` | `#d9a959` |
| `--sn-stylekit-passive-color-3` | `#3d2a0f` |
| `--sn-stylekit-passive-color-4` | `#261b0c` |
| `--sn-stylekit-passive-color-4-opacity-variant` | `rgb(255 176 0 / 0.16)` |
| `--sn-stylekit-passive-color-5` | `#1a1208` |
| `--sn-stylekit-passive-color-6` | `#21170a` |
| `--sn-stylekit-accessory-tint-color-5` | `#ffd166` |
| Manifest `dock_icon` (background / border) | `#ffb000` |
| Manifest `dock_icon` (foreground) | `#1a1000` |

## Development

Requires Node.js 22+.

```bash
npm test
```

Runs `scripts/build.mjs` and the test suite in `scripts/*.test.mjs` (including WCAG contrast and manifest validation).

## Credits & License

- Original theme: [nickstruglia/standard-notes-cypherpunk](https://github.com/nickstruglia/standard-notes-cypherpunk)
- License: MIT
