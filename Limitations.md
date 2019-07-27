mpv.net was designed to work like mpv but because of technical reasons there are limitations.

### Window implementation

mpv.net implements an own main window and because of that all window related features of mpv are not available unless mpv.net has an own implementation. Find the documentation of mpv's window related features here:

<https://mpv.io/manual/master/#window>

mpv.net has currently implemented the following window related features:

[screen](https://mpv.io/manual/master/#options-screen)

[fullscreen](https://mpv.io/manual/master/#options-fullscreen)

[ontop](https://mpv.io/manual/master/#options-ontop)

[border](https://mpv.io/manual/master/#options-border)

[autofit](https://mpv.io/manual/master/#options-autofit) (only partly implemented)

[autofit-smaller](https://mpv.io/manual/master/#options-autofit-smaller) (only partly implemented)

[autofit-larger](https://mpv.io/manual/master/#options-autofit-larger) (only partly implemented)

### Input editor

The input editor supports no characters that use 'alt gr', such characters require editing input.conf manually.

### Terminal

When mpv.net is started from a terminal (use PowerShell!) it will output status and debug messages. Input keys are not handled by the terminal. mpv.net implements a command line parser that supports setting mpv and mpv.net properties, other mpv switches are not supported.

Following info switches have a wiki page:

- [--input-cmdlist](https://github.com/stax76/mpv.net/wiki/mpv-input-commands)
- [--input-keylist](https://github.com/stax76/mpv.net/wiki/mpv-input-keys)
- [--list-options](https://github.com/stax76/mpv.net/wiki/mpv-options)
- [--list-properties](https://github.com/stax76/mpv.net/wiki/mpv-properties)
- [--list-protocols](https://github.com/stax76/mpv.net/wiki/mpv-protocols)