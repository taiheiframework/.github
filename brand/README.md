# Taihei Framework brand

The crest is **Mitsu** (三つ), three interlocking rings inside an open, brushed ensō, drawn in the
tradition of Edo-period family crests (*kamon*). Three rings that share one centre: the libraries
of the family, linked to one another, around a common core. The teal dot is where all three meet.

## Source

These files are copies. The one source of the crest is `design/generate.py` in
[taiheiframework/website](https://github.com/taiheiframework/website), with `design/render-icons.sh`
for the PNG and ICO files; `design/README.md` there says how to run them. They write every file
below to the website's `assets/brand/`. To change the crest, change the generator there; to refresh
the copies here, copy `assets/brand/` from the website's `main` as it is, byte for byte, and change
nothing in these files by hand.

## Files

| File | Use |
|---|---|
| `taihei-framework-crest.svg` | The crest on light backgrounds (espresso, teal centre), transparent |
| `taihei-framework-crest-on-dark.svg` | The crest on dark backgrounds (cream, light teal centre), transparent |
| `taihei-framework-crest-mono.svg` | One colour, for print, stamps and embossing |
| `taihei-framework-crest-1024.png` | The crest as a large PNG, transparent |
| `avatar.svg`, `avatar.png` | Square, on cream, 512 px: GitHub, Maven Central, social profiles |
| `favicon.svg` | Browser icon, simplified: the ensō and the teal dot; follows the light or dark colour scheme |
| `favicon-16.svg`, `favicon-16.png` | The simplified icon in its light colours, 16 px |
| `favicon-32.png`, `favicon.ico` | Browser icon (the .ico holds 16, 32 and 48 px) |
| `apple-touch-icon.svg`, `apple-touch-icon.png` | iOS home screen, 180 px on cream |

## Colours

The Taihei Framework shares Innovenso's palette.

| Name | Hex | Use |
|---|---|---|
| Espresso | `#251A06` | The crest, text, dark backgrounds |
| Cream | `#F4E9D7` | Backgrounds, the crest on dark |
| Teal | `#08888C` | The single accent: the centre of the crest, links |
| Light teal | `#6FBEC1` | The accent on dark backgrounds |
| Olive | `#8C834F` | Rules and separators, rarely |

## Type

**Playfair Display** for the wordmark "Taihei Framework" and display text, **Montserrat** for body
text, **Shippori Mincho** for Japanese (天下泰平).

## Tagline

*Prosperity through clarity.* 天下泰平 (*tenka taihei*, "great peace under heaven": the Edo
peace).

## Rules

- Keep clear space around the crest of at least a quarter of its diameter.
- Never stretch, rotate, outline or recolour the crest outside the palette above; never put it on
  a busy photograph.
- Below 24 px use `favicon-16`, the simplified crest.
- The crest is Innovenso BV's mark for the Taihei Framework. Everything in `brand/` is all rights
  reserved and excluded from the repository's Apache 2.0 and CC BY 4.0 licences; see `LICENSE`.
