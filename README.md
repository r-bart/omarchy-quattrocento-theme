# Quattrocento

Quattrocento is a tribute to the moment Omarchy has caught.

Every technology we have, with generative AI as the cherry on top, has turned
our machines into an API wired straight into the imagination, shortening the
distance between an idea and the thing itself more than at any point in
history. A neo-Renaissance, in other words.

The name is a homage to two things at once: the Omarchy version this was built
on, *quattro*, and the centuries Leonardo da Vinci lived across, 1452 to 1519.
A decisive person in a decisive period, for humanity and for civilisation
both.

And one thing seems safe to say. If there were a da Vinci now, he would be
building on Omarchy.

![Quattrocento](palette-check.png)

*Mock-up, not a screenshot — see [PREVIEW.md](PREVIEW.md).*

And the real thing, on a running desktop:

![The desktop](preview.png)

It is not a light theme with the ramp flipped. The two palettes take their
accent from different objects on the same table. Light takes sanguine, the red
chalk. This one takes the ink: worn brass, which is where gold leaf ends up
after five hundred years on a page.

That is also how the wallpapers are built. The daylight page lays iron gall
over parchment in `multiply`, the way ink soaks in. The night page lays brass
over rag paper stained dark in `screen`, the way light comes back off metal.
Same drawing, same vector geometry, opposite physics.

The technique has a name. **Chrysography** is gold lettering laid on parchment
tinted dark, reserved for manuscripts someone wanted to be extravagant about.
The colour rule from the light theme still holds: every named colour is a
pigment a workshop could grind in 1500, lightened to clear its contrast floor
against a dark ground instead of darkened against a light one.

## Install

```bash
omarchy theme install https://github.com/r-bart/omarchy-quattrocento-theme.git
omarchy theme set quattrocento
```

Or use *Install > Style > Theme* in the Omarchy menu, then pick **Quattrocento**
under *Style > Theme* (`Super + Ctrl + Shift + Space`).

Requires Omarchy 4. The palette uses the semantic key set, which does not exist
in 2.x.

## Palette

| Key | Value | |
|-----|-------|---|
| `accent` | `#cfa05e` | worn brass |
| `background` | `#2a1e14` | walnut |
| `lighter_background` | `#352718` | |
| `foreground` | `#e6d7b2` | sand |
| `bright_foreground` | `#f7ecd2` | |
| `selection` | `#4a3822` | |
| `muted` | `#7d6e4e` | silverpoint |

The chromatics, and what each one is:

| Key | Value | Pigment |
|-----|-------|---------|
| `red` | `#e87a70` | vermilion |
| `orange` | `#d4883c` | burnt ochre |
| `yellow` | `#d5b634` | orpiment |
| `green` | `#74a880` | verdigris |
| `cyan` | `#74a3a7` | blue verditer |
| `blue` | `#8b9cc4` | indigo |
| `magenta` | `#cd7f9b` | madder lake |
| `brown` | `#b58c5e` | raw umber |

Window borders come from `hyprland_active_border`, a gradient from brass into
raw umber — the gold and the board beneath it.

### Contrast

WCAG relative luminance, against both surfaces a theme renders text on.
`lighter_background` is where tooltips, floats, status lines and Neovim's
`NormalFloat` sit — the surface most palettes forget to check.

| | on `background` | on `lighter_background` |
|---|---|---|
| `foreground` | 11.38 | 10.12 |
| `bright_foreground` | 13.82 | 12.29 |
| `accent` | 6.83 | 6.08 |
| `red` | 5.76 | 5.12 |
| `yellow` | 8.17 | 7.27 |
| `green` | 5.91 | 5.26 |
| `cyan` | 5.83 | 5.18 |
| `blue` | 5.91 | 5.26 |
| `magenta` | 5.49 | 4.88 |
| `muted` | 3.25 | 2.90 |

Every chromatic clears 4.5:1 on both. Body text clears 10:1.

`accent`, `orange` and `brown` sit within a few degrees of hue of each other,
because brass, burnt ochre and raw umber genuinely are neighbours. They are
separated by luminance instead — 6.83, 5.71 and 5.31. `accent` and `yellow`
are 13° apart in hue and a full step apart in value, which is what keeps a
link from reading as a string literal.

## What it ships

`colors.toml`, `icons.theme` and `backgrounds/`. Nothing in this repository
runs on your machine: no `neovim.lua`, no terminal config, no `vscode.json`.

Leaving them out is what makes the entire desktop fall out of the palette,
window borders included — and it is also why `shell.toml` is left to Omarchy's
template, so this theme keeps picking up shell improvements on each release
instead of pinning a snapshot.

## Backgrounds

Two, cycled with `Super + Ctrl + Space`. The same two ship with [Quattrocento](https://github.com/r-bart/omarchy-quattrocento-theme);
both open on the daylight page.

| File | Scene |
|------|-------|
| `1-codex.webp` **(default)** | The page in daylight: iron gall and sanguine on parchment, graded so a soft vignette warms the centre. |
| `2-codex-dusk.webp` | The same page at the other end of the day: worn brass on rag paper stained dark with age. Same vectors, same composition, different hour and different ink. |

### The wallpapers

![Codex](backgrounds/1-codex.webp)

![Codex Dusk](backgrounds/2-codex-dusk.webp)

Both are 2912×1632 WebP, quality 90 with sharp YUV:

```bash
magick in.jpg -strip -quality 90 -define webp:method=6 \
  -define webp:use-sharp-yuv=true out.webp
```

Chroma matters more here than on the light pair: brass on brown is a warm
stroke on a warm ground, and 4:2:0 erases exactly that edge. Lossy WebP has no
4:4:4 mode, so sharp YUV stands in — it fits the half-resolution chroma to the
luma edges instead of averaging across them, and neither plane falls below
42.8 dB. Overall the two land at 40.2 dB and 38.3 dB against the quality-95
4:4:4 JPEGs they replace, clear of the 38 dB floor Omarchy holds its own
backgrounds to, at half the weight: 4.5 MB down to 2.3 MB.

WebP, not JPEG. Omarchy draws the background and the lock screen through Qt,
which had no WebP handler until `qt6-imageformats` joined the base packages in
August 2026. That is fixed, and Omarchy's own backgrounds are WebP now.

The page is generated, not drawn: the wordmark is the real `logo.svg` geometry
with a hand-stroke treatment, and every study is computed — the polyhedra from
their vertex coordinates, the module explosion from the glyph's own
fifteen-unit grid.

Add your own in `~/.config/omarchy/backgrounds/quattrocento/`.

## Window metrics

Not part of the theme. Omarchy never reads a Hyprland config from a theme
directory; the only thing a theme sends the compositor is
`hyprland_active_border`. To match the design, paste the block below into
`~/.config/hypr/looknfeel.lua`, which is loaded after both Omarchy's defaults
and the active theme, so it wins over both.

This repository ships no Lua of its own, not even as an example file. A theme
installed from git may carry colour and images, never code, so the block lives
here instead, and this README stands on its own.

```lua
hl.config({
  decoration = {
    rounding_power = 4,

    -- The 0.05 gap is what marks the focused window.
    active_opacity = 0.90,
    inactive_opacity = 0.85,

    -- Translucency without blur makes text unreadable over these wallpapers.
    blur = {
      enabled = true,
      size = 6,
      passes = 2,
    },

    shadow = {
      enabled = true,
      range = 20,
      render_power = 4,
      color = "rgba(1a120966)",
      color_inactive = "rgba(1a120944)",
    },
  },
})
```

Omarchy 4 configures Hyprland in **Lua**, not `.conf`, and there is no
`~/.config/hypr/hyprland.conf`. Omarchy already defaults to `rounding = 0`,
`gaps_in = 5`, `gaps_out = 10` and `border_size = 2`, so the block does not
repeat them. Corner rounding is a machine-level setting that each person picks
for themselves, not something a theme has any say in.

Worth knowing if you change it: the shell mirrors Hyprland's
`decoration:rounding` into its own card corners, so rounding your windows also
rounds the menu, launcher, notifications and tooltips. And it only re-reads
that value on startup, on a theme change, and on the
`omarchy toggle window-gaps` flag — a hand-edited `looknfeel.lua` plus
`hyprctl reload` rounds the windows while the shell keeps the old radius until
you re-apply a theme or restart it.

Terminal transparency is separate: `active_opacity` applies to the window
surface, while Alacritty and Ghostty have their own background opacity. Below
roughly 0.85, code over these wallpapers stops being comfortable. This theme
ships no terminal config, so set that opacity by hand too.

## The rest of the set

The same two wallpapers, opposite palette over them.

| Theme | |
|-------|--|
| [Quattrocento Light](https://github.com/r-bart/omarchy-quattrocento-light-theme) | Parchment ground, sanguine accent. The same page in daylight. |

## License

MIT. See [LICENSE](LICENSE).
