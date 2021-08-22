Nimdow's bar allows users to easy add text on the right-hand side - this is the `status` section.

The status is the text read from the root window's name property, which can be set with `xsetroot -name "My status"`.
This is the exact same way `dwm` manages its status. I recommend [reading their page](https://dwm.suckless.org/status_monitor/) about setting statuses.

The status supports plaintext, emojis, and colors (via ANSI escape codes).

### Example with emojis

`xsetroot -name "Hello, world 🙂"`

### Example with colors

`xsetroot -name "$(echo "Hello, \e[31mworld\e[0m")"`

If writing a shell script, it may be easier to set variables for these colors.

```bash
red=$'\e[31m'
green=$'\e[32m'
blue=$'\e[34m'
magenta=$'\e[35m'
cyan=$'\e[36m'
white=$'\e[0m'

xsetroot -name "Hello, ${red}world"
```

We support up to 24-bit color.
See [this page](https://en.wikipedia.org/wiki/ANSI_escape_code#24-bit) detailing how custom colors can be defined.

### Setting status for individual monitors

Use the following syntax to set the status of individual monitors:

`xsetroot -name "NIMDOW_MONITOR_INDEX=0 First Monitor NIMDOW_MONITOR_INDEX=1 Second Monitor"`