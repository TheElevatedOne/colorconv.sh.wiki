## Introduction

23 formats can be read, and 28 can be written. The examples are all the same orange.

## Read and written

| Format | Example | Notes |
|---|---|---|
| `hex` | `#ff8800` | Also reads `#f80`, `ff8800`, `0xff8800` and forms with alpha |
| `hexa` | `#ff8800ff` | With alpha |
| `int` | `16746496` | One decimal number |
| `rgb` | `255 136 0` | Also reads commas, `rgb(…)` and percent |
| `rgba` | `255 136 0 1` | Alpha from 0 to 1 |
| `frgb` | `1 0.5333 0` | From 0 to 1 |
| `hsl` | `32 100 50` | |
| `hsv` | `32 100 100` | `hsb` is the same |
| `hwb` | `32 0 0` | |
| `cmyk` | `0 47 100 0` | Without a colour profile |
| `xyz` | `50.04 38.87 4.87` | D65 |
| `lab`, `lch` | `69.4 41.7 75.66` | D50, as in CSS |
| `lab65`, `lch65` | `68.66 38.84 74.98` | D65, as in most other programs |
| `oklab`, `oklch` | `0.7442 0.1812 56.46` | |
| `css` | `rgb(255, 136, 0)` | Reads every CSS colour function above |
| `x11` | `rgb:ff/88/00` | What terminals answer when asked for a colour |
| `hypr` | `rgb(ff8800)` | Hyprland, with alpha `rgba(ff880080)` |
| `name` | `darkorange` | Writes the nearest CSS name |
| `ansi256` | `208` | Writes the nearest of the 256 colours |
| `ansi16` | `11` | Writes the nearest of the 16 basic colours |

## Only written

| Format | Result |
|---|---|
| `fg`, `bg` | The code that switches the text or background colour of a terminal |
| `fg256`, `bg256` | The same with 256 colours |
| `lum` | Brightness from 0 to 1 |

A colour that a screen can't show, which Lab and OKLCH can describe, is moved to the nearest edge.
