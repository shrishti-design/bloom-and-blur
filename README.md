# Bloom & Blur

A gradient and pattern generator for designers. It makes twelve backgrounds at a
time, lets you keep the ones you like, and exports each one as PNG or SVG at the
size you choose.

Everything runs in the browser from a single `index.html`. There is no build
step, no server and no dependencies beyond two web fonts.

## Features

- 11 gradient styles: mesh, aurora, orb, dream blur, liquid, halftone, warp
  grid, glow, linear, radial and steps.
- 27 pattern styles, organic (flowers, wobbly stripes, sparkles, contours, flow
  lines and more) and geometric (Bauhaus, dot fade, honeycomb, truchet and more).
- Curated palettes, or lock your own five colours across a whole batch.
- Export presets from 1200 x 630 up to 4K, plus custom sizes, with optional grain.
- Favourites saved in the browser, a large preview with hex codes, "Copy SVG
  code" and "More like this".
- Light and dark themes.

## Run it

Open `index.html` in a browser. That is all.

To host it, serve the file from any static host. On GitHub Pages: push this
repository, then in Settings > Pages choose "Deploy from a branch" and select
the `main` branch and the root folder.

## How it works

Each swatch is a small spec: `{ t: style, s: seed, pal: [five hex colours] }`.
`render(spec, width, height, grain)` turns a spec into an SVG string using a
seeded random number generator, so the same spec always draws the same image at
any size. Previews, SVG exports and PNG exports all come from that one function;
PNGs are the SVG drawn onto a canvas.

To add a style:

1. Add a function to `DRAW` that returns `{ d: defs, b: body }` SVG markup.
2. Add its key to `G` (gradients), `PO` (organic patterns) or `PG` (geometric
   patterns), and a display name to `NAME`.

Sizes inside a style should be relative to `m` (the shorter side) so the preview
matches the export.

## Notes

- Liquid, halftone, dream blur, warp grid, aurora, orb and the grain finish use
  SVG filters. Their PNGs match the preview; some design tools flatten or ignore
  those filters when importing the SVG.
- Downloads use a normal browser download. When the page runs inside a Claude
  artifact it uses that viewer's download prompt instead; the code falls back
  automatically.
- Fonts (Inter, Mona Sans) load from Google Fonts and fall back to system fonts.

## License

MIT. See [LICENSE](LICENSE). Images you generate are yours to use for any purpose.
