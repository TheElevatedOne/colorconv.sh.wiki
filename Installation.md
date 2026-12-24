## Introduction

You need bash 4.3 or newer, and any awk (gawk, mawk or busybox) for the formats with fractions.

## Next to your script

Copy [`colorconv.sh`](https://github.com/TheElevatedOne/colorconv.sh/blob/main/colorconv.sh) into your project and load it:

```bash
source "$(dirname "$0")/colorconv.sh"
```

## For the whole system

```sh
sudo make install                 # /usr/local
sudo make install PREFIX=/usr     # /usr
```

This installs the file, a `colorconv` command and completions for bash, zsh and fish. Any script can then load it by name:

```bash
source colorconv.sh
```

## Checking it

`./test` compares 111 conversions with known values.
