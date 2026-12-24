## Introduction

The same conversions from a terminal, a key binding or another program.

## One colour

```console
$ colorconv hex hsl ff8800
32 100 50
$ colorconv auto oklch darkorange
0.7505 0.1791 58.28
$ colorconv -p 4 hex frgb '#ff8800'
1 0.5333 0
```

## Many colours

Without a colour it converts every line it reads, all in one process:

```sh
colorconv hex oklch < ~/.cache/wal/colors
grep -o '#[0-9a-f]\{6\}' style.css | colorconv hex hsl
```

## `contrast` and `text`

```console
$ colorconv contrast '#ff8800' black
8.77
$ colorconv text '#ff8800'
#000000
```

`contrast` is the WCAG number. Normal text should reach 4.5.

## `--list`

Prints the names of all formats that can be read and written.
