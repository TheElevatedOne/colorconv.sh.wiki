## Introduction

Welcome to the colorconv.sh wiki!

colorconv.sh converts colours in bash: from hex to RGB, HSL, Lab, OKLCH, terminal colours and many more, and back. It is a
single file. You load it into your script with `source`, or run it as a command.

## Sections

1. [**Installation**](https://github.com/TheElevatedOne/colorconv.sh/wiki/Installation) - what it needs and where the file goes
2. [**In a script**](https://github.com/TheElevatedOne/colorconv.sh/wiki/In-a-script) - `colorconv`, the short names and storing results in variables
3. [**As a command**](https://github.com/TheElevatedOne/colorconv.sh/wiki/As-a-command) - single colours, whole files, contrast and text colour
4. [**Formats**](https://github.com/TheElevatedOne/colorconv.sh/wiki/Formats) - every format with an example

## Information

This is the help page of the command:

```
Usage: colorconv.sh [-p DIGITS] FROM TO [COLOUR...]
       colorconv.sh contrast COLOUR COLOUR
       colorconv.sh text COLOUR [FORMAT]

Convert a colour from the format FROM ("auto" to detect it) to the format TO. Without COLOUR, every
line of standard input is converted.

Read and written:
  hex      #ff8800            hexa     #ff8800ff          int      16746496
  rgb      255 136 0          rgba     255 136 0 1        frgb     1 0.5333 0
  hsl      32 100 50          hsv      32 100 100         hwb      32 0 0
  cmyk     0 47 100 0         xyz      50.04 38.87 4.87   name     darkorange
  lab      69.4 41.7 75.66    lch      69.4 86.39 61.14   (D50, as in CSS)
  lab65    68.66 38.84 74.98  lch65    68.66 84.45 62.62  (D65)
  oklab    0.7442 0.1001 0.151                            oklch    0.7442 0.1812 56.46
  css      rgb(255, 136, 0)   x11      rgb:ff/88/00       hypr     rgb(ff8800)
  ansi256  208                ansi16   11
Written only:
  fg bg        the escape sequence for 24-bit text or background colour
  fg256 bg256  the same in the 256-colour palette
  lum          relative luminance, 0 to 1

Options:
  -p DIGITS    decimals in the result (default: 0 to 4, by format)
  -l, --list   list the formats
  -h, --help   print this help
  -V, --version

contrast prints the WCAG contrast ratio of two colours, text prints black or white, whichever reads
better on COLOUR.

In a script: source colorconv.sh, then call colorconv or a pair function such as hex2rgb or rgb2hsl.
```
