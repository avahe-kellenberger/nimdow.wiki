Nimdow's bar allows users to easy add text on the right-hand side - this is the `status` section.

The status supports plaintext, emojis, and colors (via ANSI escape codes).

### Example with emojis

`xsetroot -name "Hello, world! 🙂"`

### Example with colors

`xsetroot -name "$(echo "Hello, \e[1;31mworld!\e[0m")"`

If writing a shell script, it may be easier to set variables for these colors.

```bash
red=$'\e[1;31m'
green=$'\e[1;32m'
blue=$'\e[1;34m'
magenta=$'\e[1;35m'
cyan=$'\e[1;36m'
white=$'\e[0m'

xsetroot -name "Hello, ${red}world!"
```
