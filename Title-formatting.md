## NOTICE

This title formatting syntax is deprecated starting with DeaDBeeF 0.7.0.

Please see the [[Title formatting 2.0]] page for the new syntax.

The old syntax is still supported for backwards compatibility. At the time of writing (Dec 2026), it's used by the "Shell commands" (shellexec) plugin, and by the `--nowplaying` command line option. For the new syntax, use `--nowplaying-tf` instead.

## Intro

Title formatting works by replacing special sequences of characters with some text.

Every conversion starts with the `%` symbol.

For example: `%a - %t [%l]` will produce something like `Artist - Title [1:23]`

## Predefined conversions

### Context-specific

* `%a` artist
* `%t` title, or the file name without extension if there is no title
* `%b` album
* `%B` band / album artist: "band", "album artist", "albumartist" or "artist", whichever exists, in this order
* `%n` track number
* `%N` number of tracks (in the album)
* `%l` length (duration)
* `%e` playback position
* `%y` year
* `%Y` original release year, or the year if there is none
* `%g` genre
* `%c` comment
* `%C` composer
* `%r` copyright
* `%T` types of tags in the file, e.g. "ID3v2.3 | APEv2"
* `%f` file name without path
* `%F` full pathname/URI
* `%d` directory without path (e.g. /home/user/file.mp3 -> user)
* `%D` directory name with full path (e.g. /home/user/file.mp3 -> /home/user)
* `%X` number of selected tracks in the current playlist
* `%L` total playback length of the selected tracks
* `%Z` channel configuration of the playing track (mono/stereo/..)

### Global

* `%V` DeaDBeeF version number
* `%/` displays nothing itself, but replaces `/` with `\` in all fields which come after it

## Direct field access

You may access any metadata field using the `%@FIELD_NAME@` syntax.

For example, `%@ALBUM@` will give the album name.

It is also possible to access read-only properties in this way. They are shown on the 2nd page of the Track Properties dialog. They all start with the ":" character. So, to get the bitrate, you should write `%@:BITRATE@`.

Field names are not case sensitive, so you may use `%@:bitrate@` as well.

Spaces are allowed in field names, so `%@album artist@` is legal syntax.

List of standard editable fields:

* artist
* disc
* title
* album
* band
* copyright
* genre
* composer
* performer
* year
* track

List of standard read-only fields:

* `:URI` - Location/filepath
* `:TRACKNUM` - subtrack index
* `:DURATION` - length of the track in seconds
* `:TAGS` - list of tags in text form, e.g. "ID3v2 | APEv2"
* `:HAS_EMBEDDED_CUESHEET` - Yes/No
* `:DECODER` - id of the currently selected input/decoder plugin

Most field names directly correspond to their names in the Track Properties dialog.
