# Quattrocento Dusk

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

Quattrocento Dusk is the dark version of
[Quattrocento](https://github.com/r-bart/omarchy-quattrocento-theme).

![Quattrocento Dusk](palette-check.png)

*Mock-up, not a screenshot — see [PREVIEW.md](PREVIEW.md).*

It is not the light theme with the ramp flipped. The two palettes take their
accent from different objects on the same table. Quattrocento takes sanguine,
the red chalk. Dusk takes the ink: worn brass, which is where gold leaf ends up
after five hundred years on a page.

That is also how the wallpapers are built. The light ones lay iron gall over
parchment in `multiply`, the way ink soaks into paper. These lay brass over
dark vellum in `screen`, the way light comes off metal. Same drawing, same
vector geometry, opposite physics.

The technique has a name. **Chrysography** is gold lettering laid on parchment
tinted dark, reserved for manuscripts someone wanted to be extravagant about.
The colour rule from the light theme still holds: every named colour is a
pigment a workshop could grind in 1500, lightened to clear its contrast floor
against a dark ground instead of darkened against a light one.

## Install

```bash
omarchy theme install https://github.com/r-bart/omarchy-quattrocento-dusk-theme.git
omarchy theme set quattrocento-dusk
```

Or use *Install > Style > Theme* in the Omarchy menu, then pick **Quattrocento
Dusk** under *Style > Theme* (`Super + Ctrl + Shift + Space`).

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
| `red` | `#e4795d` | vermilion |
| `orange` | `#d4883c` | burnt ochre |
| `yellow` | `#d5b634` | orpiment |
| `green` | `#74a880` | verdigris |
| `cyan` | `#5aa8b0` | blue verditer |
| `blue` | `#7d97d6` | ultramarine, ground lapis |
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
| `red` | 5.56 | 4.94 |
| `yellow` | 8.17 | 7.27 |
| `green` | 5.91 | 5.26 |
| `cyan` | 5.92 | 5.27 |
| `blue` | 5.62 | 5.00 |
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

`hyprland-extra.lua` is documentation, not a theme file.

## Backgrounds

Four, cycled with `Super + Ctrl + Space`. The same four ship with
Quattrocento; only the order differs.

The default here is the **daylight** page, not a night one. That is
deliberate. A walnut panel sitting on bright parchment is the strongest look
in the set — the terminal reads as an object put down on the page rather than
a window cut into a dark field, and the drawing stays legible around it
instead of competing with the UI for the same few stops of brightness. The
brass pages are still here, second and third.

| File | Scene |
|------|-------|
| `1-codex.jpg` **(default)** | The daylight page, graded. Dark panels land on it like instruments on a desk. |
| `2-vigil.jpg` | Brass on dark vellum. Even illumination, no hot spot under the bar. |
| `3-taper.jpg` | The same, on a warmer and redder skin. |
| `4-folio.jpg` | The daylight page, flat — no vignette, no warming. |

All 2912×1632, JPEG at quality 95 with no chroma subsampling, built with
`cjpeg -quality 95 -sample 1x1 -optimize`. Full chroma matters more here than
on the light pair: brass on brown is a warm stroke on a warm ground, and 4:2:0
erases exactly that edge.

JPEG, not WebP. A stock Omarchy 4 install has no Qt WebP decoder, and a WebP
wallpaper fails at decode time, leaving a black desktop and blank thumbnails.

The page is generated, not drawn: the wordmark is the real `logo.svg` geometry
with a hand-stroke treatment, and every study is computed — the polyhedra from
their vertex coordinates, the module explosion from the glyph's own
fifteen-unit grid.

Add your own in `~/.config/omarchy/backgrounds/quattrocento-dusk/`.

## Window metrics

Not part of the theme. Omarchy never reads a Hyprland config from a theme
directory; the only thing a theme sends the compositor is
`hyprland_active_border`. To match the design, paste `hyprland-extra.lua` into
`~/.config/hypr/looknfeel.lua`.

## The rest of the set

The same four wallpapers, opposite palette over them.

| Theme | |
|-------|--|
| [Quattrocento](https://github.com/r-bart/omarchy-quattrocento-theme) | Parchment ground, sanguine accent. The same page in daylight. |

## License

MIT. See [LICENSE](LICENSE).
