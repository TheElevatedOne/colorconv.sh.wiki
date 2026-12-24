## Introduction

After `source colorconv.sh` there is one function for everything, `colorconv`, and a short name for every pair of formats.

## `colorconv`

```bash
colorconv [-v VAR] [-p DIGITS] FROM TO [COLOUR...]
```

```bash
colorconv hex hsl '#ff8800'            # 32 100 50
colorconv auto hex 'rgb(255, 136, 0)'  # #ff8800
colorconv -p 2 hex hsl '#ff8801'       # with up to 2 decimals
```

- `FROM` can be `auto`. Then the colour has to say what it is: with a `#`, as a CSS function or by name. Three plain
  numbers are read as `rgb`.
- `-v VAR` stores the result in a variable and starts no other process, which makes it quick enough for a prompt:

  ```bash
  colorconv -v rgb hex rgb '#ff8800'
  echo "$rgb"                            # 255 136 0
  ```

- The result is 0 if it worked, 1 for a colour it can't read and 2 for a wrong call.

## Short names

```bash
hex2rgb '#ff8800'          # 255 136 0
rgb2hex 255 136 0          # #ff8800
name2hex darkorange        # #ff8c00
hex2oklch '#ff8800'
```

They exist for all formats whose name doesn't end in a digit. Set `COLORCONV_NO_PAIRS=1` before `source` if you don't want
them.

## Coloured output

```bash
echo "$(hex2fg '#ff8800')orange text$COLORCONV_RESET"
echo "$(hex2bg '#202020')$(hex2fg '#ffffff') white on grey $COLORCONV_RESET"
```

`fg256` and `bg256` do the same for terminals with 256 colours: `colorconv hex fg256 '#ff8800'`.

## Readable text

```bash
colorconv_text '#ff8800'                 # black or white, whichever reads better on it
colorconv_contrast '#ff8800' black       # contrast from 1 to 21
```

## Scripts for version 1

The six old functions still work the same way. `rgb2hex` now prints lower case, and `bc` is no longer needed.
