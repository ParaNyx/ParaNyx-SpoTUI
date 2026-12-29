ParaNyx-SpoTUI v3.0.2 — patch release on top of v3.0.1 (GPLv2, based on upstream SpoTUI 3.0.0 by SkenS; red look based on Kurapika by Daviihhh).

New in 3.0.2:
- ALL panels now draw over the lyrics panel instead of closing it: search, playlist/list, help, about, queue, add2list, theme, plugins. Lyrics stays open underneath (no close/reopen flicker like the Auto Lyrics plugin).
- Layered Esc: first Esc closes the foreground panel, second Esc closes lyrics.
- Standby, onboarding and the DJ pane still close lyrics explicitly (upstream behaviour).

Install: unzip ParaNyx-SpoTUI-v3.0.2.zip into %APPDATA%\spicetify\Themes\ (folder ParaNyx-SpoTUI), then:
  spicetify config current_theme ParaNyx-SpoTUI color_scheme "SpoTUI - SkenS" inject_theme_js 1 inject_css 1 replace_colors 1
  spicetify apply
Fully restart Spotify. Full details in README.md. Also discoverable in Spicetify Marketplace (topic spicetify-themes).
