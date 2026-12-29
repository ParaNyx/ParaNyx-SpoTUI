# ParaNyx-SpoTUI

A modified build of [SpoTUI](https://github.com/SkenSMasteR/SpoTUI) 3.0.0 by **SkenS**, maintained by **ParaNyx**.

SpoTUI is a terminal-inspired theme for Spotify, built for Spicetify. This fork keeps everything upstream and adds the changes below.

> **Baseline look:** the red colour scheme used here (`#e82e51` family, custom bar on, native bar off, logo off) is based on the **Kurapika** preset from SpoTUI's built-in theme browser, created by **Daviihhh**. All credit for that look goes to Daviihhh — ParaNyx just started from it and tweaked the settings (panel/progress colours, lyrics animation, no wallpaper) to taste.

## What's different from upstream SpoTUI 3.0.0

### Code changes (in `theme.js` / `src/`)

- **All panels draw over lyrics instead of closing it** (`search`, `playlist`/`list`, `help`, `about`, `queue`, `add2list`, `theme`, `plugins`)
  - `closeActivePanel()` in `src/panels.js` now leaves lyrics open underneath by default; pass `{ closeLyrics: true }` only for explicit full closes (second `Esc`, `standby`, onboarding, DJ pane).
  - CSS in `src/styles.js`: when lyrics and any of those panels are both open, the lyrics panel goes `position:absolute; inset:0; z-index:0` behind the foreground panel, so panels keep their exact normal in-flow geometry (33vh top, 5vw sides, 8px above the footer input) instead of being squeezed or shifted.
  - Layered `Esc` (`handleGlobalEsc`): `Esc` closes the foreground panel first and leaves lyrics open; a second `Esc` then closes lyrics.
  - Unlike the upstream **Auto Lyrics** plugin (which just reopens lyrics after a panel closes, with a flicker), this keeps lyrics continuously open underneath — no close/reopen cycle.

  > Note: full-screen panels (`theme`, `plugins`) simply cover lyrics while open; lyrics state is preserved behind them and reappears unchanged on close.

- **Expandable search results** (`src/search.js`, `src/state.js`, `src/terminal.js`)
  - Playlist/album results can be expanded with `→` or a click to browse their tracks inline (`←` / `Esc` collapses), then played with `Enter`.
  - Tracks are fetched via PlaylistAPI / albums API and normalised with `normalizeTrackItem`.

- **Shuffle / repeat toggles + origin fallbacks** (`src/appearance.js`, `src/commands.js`)
  - The custom TUI bar gets shuffle (`⇄`) and repeat (`↻` / `↻¹`) buttons that reflect state and disable gracefully when the context forbids toggling (`jamSay` feedback).
  - `shuffle` / `loop` / `superloop` commands try `Player.origin` first, falling back to the standard API.
  - Visual polish: `Title - Artist` separator in the custom bar; larger lyrics font (20px).

### Colour preset

- **ParaNyx red look** — the `tui` command preset below (see *Optional: ParaNyx red look*). This is just settings, identical in kind to any upstream community theme.

### Switching SpoTUI presets (theme tab / `tui -t pull`)

Picking a different preset from SpoTUI's built-in theme tab only resets colour/wallpaper/logo *settings* and runs that preset's `tui` commands (`resetAllSettings()` + `execute(...)` in `src/themes.js`). It does **not** replace `theme.js`, so **all code changes above carry over** — search/playlist-over-lyrics, expandable results, and the bar toggles keep working under any preset. They only go away if you reinstall stock SpoTUI as your Spicetify theme.

## Install (Spicetify)

Requires Spotify + [Spicetify](https://spicetify.app/) already installed and applied once (`spicetify backup apply`).

1. Copy `theme.js`, `user.css` and `color.ini` from this repo into:

   ```
   %APPDATA%\spicetify\Themes\ParaNyx-SpoTUI\
   ```

2. In a terminal:

   ```
   spicetify config current_theme ParaNyx-SpoTUI color_scheme "SpoTUI - SkenS" inject_theme_js 1 inject_css 1 replace_colors 1
   spicetify apply
   ```

3. Fully restart Spotify (quit it completely, then reopen). A plain restart without `apply` will not pick up a new theme.

To update later: overwrite the three files, run `spicetify apply`, restart Spotify.

## Optional: ParaNyx red look (based on Kurapika by Daviihhh)

The bundle ships with upstream colours by default. To get the red look used here — based on the **Kurapika** preset by **Daviihhh** (SpoTUI built-in theme browser), with ParaNyx's tweaks — run these in the SpoTUI command bar:

```
tui -bar -bg #000000 -border #e82e51 -text #ffffff
tui -bar -v off
tui -bar -c on
tui -ly -cp -active #e82e51 -inactive #4a4a4a -near #949494
tui -panel -bg #000000 -border #e82e51 -text #ffffff
tui -inputs -bg #000000 -bg-hover #ff1444bf -text #ffffff -border #e82e51
tui -progress -bg #000000 -fg #e82e51
tui -viz -color #e82e51
tui -l off
lyrics on
```

(Or just tweak to taste — these are ordinary SpoTUI `tui` commands.)

## Building from source

The readable source lives in `src/` (ES modules). Bundle it the same way upstream CI does:

```
npx rollup src/main.js --file theme.js --format iife
```

Then copy the refreshed `theme.js` over your installed copy and run `spicetify apply`.

## Credits & license

- Original SpoTUI theme and codebase: **SkenS** — https://github.com/SkenSMasteR/SpoTUI
- Baseline red look (Kurapika preset): **Daviihhh** — via SpoTUI's built-in theme browser
- This modified build: **ParaNyx**
- Licensed under the **GNU GPL v2** (see `LICENSE`), inherited from upstream. SpoTUI is free software with no warranty; redistributions must carry the license and credit the original authors.
