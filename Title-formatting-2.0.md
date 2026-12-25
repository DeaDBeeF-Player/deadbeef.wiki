Title formatting is a small scripting language which describes how to display information about a track. DeaDBeeF uses it for playlist columns and grouping, the window title, converter file names, media library queries, and more.

DeaDBeeF implements the same language as foobar2000, so most scripts written for foobar2000 work without changes. It's available in DeaDBeeF 0.7.0 and newer.

## A quick taste

| Script | Example result |
| --- | --- |
| `%artist% - %title%` | Artist - Title |
| `%tracknumber%. %title%` | 01. Title |
| `%album%[ (%year%)]` | Album (1999), or just Album when the year is unknown |
| `$if2(%album artist%,Unknown)` | the album artist, or Unknown when there is none |
| `$upper(%title%)` | TITLE |

* `%name%` is replaced with the value of a field.
* `$name(...)` calls a function.
* `[...]` is only displayed when at least one field inside of it has a value.
* Text in `'single quotes'` is displayed as is.

## Reference

* [Title Formatting Reference](https://wiki.hydrogenaudio.org/index.php?title=Foobar2000:Title_Formatting_Reference) at the Hydrogenaudio wiki describes the language, with all of its fields and functions.
* [The compatibility table](https://docs.google.com/spreadsheets/d/1ZnA0sPekUrvo1zb5vNfaUfWwRP6IfzHMpRQw5Yzl904/edit#gid=0) shows which parts of it are implemented in DeaDBeeF.

If a function or a field that you need is missing, or works differently than in foobar2000, please [open an issue](https://github.com/DeaDBeeF-Player/deadbeef/issues).

## Trying it out

You can test a script from the command line, while the player is running and playing a track:

```
deadbeef --nowplaying-tf "%artist% - %title%"
```

Looking for the older syntax, such as `%a - %t`? See [[Title formatting (old syntax)|Title-formatting]].
