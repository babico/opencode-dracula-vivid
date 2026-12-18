# Dracula Vivid

A colorful [Dracula](https://draculatheme.com) theme for [OpenCode](https://opencode.ai).

The built-in Dracula theme leaves most of the interface gray. Dracula Vivid uses the [official palette](https://draculatheme.com/spec) across the whole interface and colors chat markdown the way the Dracula spec does.

![Dracula Vivid screenshot](screenshot.png)

## Features

- Purple and pink buttons, purple focus rings and hover tints
- Chat markdown per the Dracula spec: purple headings, orange bold, yellow italics and quotes, green inline code, pink links and cyan list bullets
- Code highlighting per the Dracula spec
- Green, orange, red and cyan for success, warning, error and info, and a different Dracula color for each agent
- Light mode uses Alucard, Dracula's official light palette

## Install

### OpenCode / Rune desktop 2.6.3+

Rune desktop loads custom themes from `~/.config/opencode/themes/`. Copy both theme files there:

```sh
mkdir -p ~/.config/opencode/themes
cp themes/dracula-vivid.json themes/dracula-vivid-desktop.json ~/.config/opencode/themes/
```

- **Rune desktop:** open **Settings › Appearance › Theme** and pick **Dracula Vivid** (uses `dracula-vivid-desktop.json`).
- **OpenCode CLI / TUI:** select the docs V2 theme (`dracula-vivid.json`) in `~/.config/opencode/cli.json`:

```json
{
  "theme": {
    "name": "dracula-vivid",
    "mode": "dark"
  }
}
```

The two files can coexist in the same themes directory: Rune skips TUI-only themes and the CLI skips desktop-only themes.

> OpenCode/Rune desktop 2.6.3+ is required for custom desktop theme JSON files. Older Rune versions (2.6.1 and earlier) do not scan `~/.config/opencode/themes/`; use the legacy plugin below instead.

### Legacy OpenCode desktop app (old GUI plugin SDK)

Clone this repository into OpenCode's global plugins folder on the machine that runs the desktop app:

```sh
# macOS and Linux
git clone https://github.com/babico/opencode-dracula-vivid ~/.config/opencode/plugins/dracula-vivid
```

```powershell
# Windows
git clone https://github.com/babico/opencode-dracula-vivid "$env:USERPROFILE\.config\opencode\plugins\dracula-vivid"
```

Then open **Settings › Appearance › Theme** and pick **Dracula Vivid**.

## Customize

All colors are defined in:

- [`themes/dracula-vivid-desktop.json`](themes/dracula-vivid-desktop.json) — Rune desktop theme (`desktop-theme.json` schema)
- [`themes/dracula-vivid.json`](themes/dracula-vivid.json) — CLI/TUI theme (`opencode.ai/theme.json` V2 schema)
- [`gui-experimental.cjs`](gui-experimental.cjs) — legacy desktop GUI plugin (old `@opencode/plugin/gui` SDK)

There's no build step. Save the file and the app picks up the change within a few seconds.

Dark mode uses Dracula's darker official background shades, with one extra shade (`#111217`) for the sidebar.

## Notes

- Rune desktop 2.6.3+ loads desktop theme JSON files from `~/.config/opencode/themes/*.json` (or `$OPENCODE_CONFIG_DIR/themes/*.json`).
- The legacy GUI plugin relies on OpenCode's old GUI plugin API, which is not loaded by Rune desktop 2.6.3+.
- The CLI/TUI theme uses the V2 theme format documented at https://opencode.ai/docs/themes.

## License

[MIT](LICENSE)
