mpv.net was designed to work and look like mpv but because of technical reasons there are limitations.

### Window implementation

mpv.net implements an own main window and because of that all window related feature are not available unless mpv.net has an own implementation. Find mpv's window related features here:

<https://mpv.io/manual/master/#window>

mpv.net has currently implemented the following window related features:

[screen](https://mpv.io/manual/master/#options-screen)

[fullscreen](https://mpv.io/manual/master/#options-fullscreen)

[ontop](https://mpv.io/manual/master/#options-ontop)

[border](https://mpv.io/manual/master/#options-border)

[autofit](https://mpv.io/manual/master/#options-autofit) (only single percent numbers are implemented like so: autofit = 70%)

Some features have default values in mpv.net or are hard coded.

### Input editor

The input editor supports no characters that use 'alt gr', such characters require editing input.conf manually.

If you think that mpv.net misses important features consider making a [feature request](https://github.com/stax76/mpv.net/issues).