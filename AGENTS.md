# Building RIPPS2 themes: rules for agents

You are helping make themes for **RIPPS2** (gitlab.com/akilluminati247/RIPPS2), a PS2 front end on
RiptOPL's theme engine. Read these before changing anything.

1. **A theme is a folder** `themes/thm_<Name>/` with `conf_theme.cfg` and its own images, fonts and
   optional `sound/`. Every theme carries its own copies of shared assets: the PS2 reads one folder.
2. **Know the keys.** [docs/THEME_KEYS.md](docs/THEME_KEYS.md) (RIPPS2's additions) and
   [docs/THEME_ENGINE_RiptOPL.md](docs/THEME_ENGINE_RiptOPL.md) (everything else). Never invent a key:
   the engine ignores what it does not know, silently.
3. **Numbering.** `main` and `info` run 0, 1, 2... with no gap; the engine stops at the first missing
   number. Other families (`appsMain`, `appsInfo`, `vcdMain`...) *replace* the element of the same
   number in their base family, so renumbering `main` moves every override with it. Re-check them.
4. **Always run** `python3 tools/check_theme.py themes/<folder>` (no errors) before you call a theme
   done, then look at it running: PCSX2 (System > Start File, RIPPS2.elf, the theme on its virtual drive)
   or a PS2. Layout, motion, tilt and fades only show there. Commit no screenshots or mock previews.
5. **Left / right variants**: `tools/mirror_theme.py` drafts the mirrored layout; then fix by hand
   anything that should not simply flip (left-aligned text inside a panel, directional art).
6. **If a look needs something the keys cannot express**, it is an engine change in RIPPS2
   (`elf/patches/` there), not a theme hack. Add the key to THEME_KEYS.md with the build it lands in,
   teach `tools/check_theme.py` about it, and keep the theme working on builds without it where you can.
7. **The Adapt themes** (Adapt, Adapt Rx) are written by `tools/gen_adapt_family.py`: change the layout
   there and run it, never their `conf_theme.cfg` by hand. When they change, set its `EDITION_DATE` (and
   `EDITION_BUILD`) to the day and build: that date is the theme pack's release date in every header.
   RIPGRID and RIPFLOW are built into RIPPS2 (`<RIPGRID>`, `<RIPFLOW>`), so their layouts live in RIPPS2's
   `elf/patches`, not here.
8. **Every `conf_theme.cfg` opens with its creation header**: the theme's name, its maker, the date it was
   created and the date it was last updated, and every asset's maker (credit them in `themes/README.md`
   too). Then the **key glossary**, [docs/key_glossary.cfg](docs/key_glossary.cfg), all `#` comments; then
   the theme. A new key goes into THEME_KEYS.md, the glossary and the checker together.
9. **Everything is a theme key, not a rebuild.** [docs/THEME_KEYS.md](docs/THEME_KEYS.md) lists all a
   folder can do: fonts and RIPPS2's font slots, effects, replacing RIPPS2's own images by name, the 15
   sound events and `sound/bgm.ogg`, and a theme's own Colors and More (`color_theme`, `category_bar`,
   `button_hints`, `dpad_glyphs`, `category_order`, `source_name`, `page_buttons`). Those are defaults: the user's own
   settings always win, so never rely on one to make a theme readable.
10. Images: PNG, 640x480 for full-screen pieces, and **every PNG 8-bit palette**: RIPPS2 keeps those as
   8-bit textures (a quarter of the VRAM of RGBA, quicker to load; the frosted glass reads them fine).
   `python3 tools/png8.py themes/<folder>` converts the rest, alpha kept; the checker warns on any left.
   Fonts: TTF.
