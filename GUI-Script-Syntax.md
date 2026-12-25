## Introduction

This page is the manual and reference for the GUI definition language, which many DeaDBeeF plugins use to define their settings UI.

A good way to learn more, and see some real-world usage, is to look at the source code for examples of how to do various things.

The most important feature of the scripted UI is that the same plugin works on all supported platforms -- even in 3rd party GUI plugins, if they implement the scripting support.

At the time of writing (Dec 2026), the scripted UI works in the GTK UI and in CocoaUI.

There are 3 main use cases for it:

### Defining the plugin settings dialog

This is done by assigning a string constant to the `configdialog` field of the `DB_plugin_t` structure. The dialog can be presented in various ways, and lets the user change the values of the text fields, sliders, etc. Then the result will be applied to the specified config variables.

### DSP plugin instance configuration

This is done almost the same way as for plugin settings, but each value is read and written using the plugin's instance API, by index, instead of the config file.

### Running custom dialogs, usually via menus

This is done by calling the `run_dialog` function of the current GUI plugin.

`run_dialog` is optional, so make sure to check that it's not NULL before using it.

It will return the pressed button code, and will use the provided API for getting and setting values.

## The script syntax

The syntax is very simple.

Each script defines 1 dialog. The dialog consists of items. Each item ends with a semicolon.

Strings must be quoted if they contain spaces.

General syntax of an item:

```
property LABEL TYPE[ADDITIONAL_PARAMETERS] KEY DEFAULT_VALUE ADDITIONAL_ARGUMENTS;
```

Example:

```
property "A Check Box" checkbox myplugin.checkbox 1;
property "A Text Field" entry myplugin.textfield Hello;
```

This will define a dialog which contains a checkbox and a text field, labelled "A Check Box" and "A Text Field", respectively.

Their values will be written to the configuration file under the "myplugin.checkbox" and "myplugin.textfield" keys, and will have default values of "1" and "Hello", respectively.

## Widely supported item types

| Type | Description | Example |
| --- | --- | --- |
| `entry` | Text entry | `property "Playlist name, for adding files from other apps" entry cli_add_playlist_name Default;` |
| `password` | Text entry for passwords | `property Password password lastfm.password "";` |
| `file` | File path with a browse button | `property "Songlengths.txt (from HVSC)" file hvsc_path "";` |
| `checkbox` | Checkbox with 2 states (on/off) | `property "Mono synth" checkbox sid.mono 0;` |
| `hscale[min,max,step]` | Horizontal slider, with minimum and maximum values, and step size | `property "Left mix:" hscale[0,1,0.001] leftmix 1;` |
| `vscale[min,max,step]` | Same as `hscale`, but vertical (e.g. used in the EQ). You may need to use this in combination with `hbox`. | `property "Preamp" vscale[20,-20,0.5] vert 0 0;` |
| `spinbtn[min,max,step]` | Same as `hscale`, but the GTK UI displays it as a number with buttons to change it. CocoaUI displays a slider. | |
| `select[count]` | Dropdown list with `count` items, which go after the default value. The value is the index of the selected item. | `property "ReplayGain mode" select[3] replaygain_mode 0 Disable Track Album;` |
| `label` | Text without a value. Instead of the key, it has the alignment: `l` (left), `c` (center) or `r` (right). | `property "Misc:" label l;` |

## Layout

```
property box hbox[count] [hmg] [fill] [expand] [border=X] [spacing=X] [height=X];
property box vbox[count] [hmg] [fill] [expand] [border=X] [spacing=X] [height=X];
```

`hbox` is a horizontal stack, and `vbox` is a vertical one. The `count` items which come after it are placed inside of it. The label (`box` here) is not displayed.

For example, this places 2 checkboxes side by side:

```
property box hbox[2];
property "First" checkbox myplugin.first 0;
property "Second" checkbox myplugin.second 0;
```

The other parameters are optional, and named after the properties of GTK boxes: `hmg` means homogeneous. A GUI plugin may ignore the layout parameters.

## Item types which don't work everywhere

These are supported by CocoaUI, but not by the GTK UI, so don't rely on them:

* `dir` -- same as `file`, but for selecting a folder
* `itemselect<type>` -- dropdown list, with items provided by the player

## Some real-life examples in DeaDBeeF sources

[GTK UI configuration](https://github.com/DeaDBeeF-Player/deadbeef/blob/83031886d0dbf46a57cae0d544e094c3c4f1985d/plugins/gtkui/gtkui.c#L2313) -- the most common use case, for the plugin configuration dialog

[mono2stereo DSP configuration](https://github.com/DeaDBeeF-Player/deadbeef/blob/83031886d0dbf46a57cae0d544e094c3c4f1985d/plugins/mono2stereo/mono2stereo.c#L152) -- the DSP plugin case

[Drive selection in CDDA](https://github.com/DeaDBeeF-Player/deadbeef/blob/83031886d0dbf46a57cae0d544e094c3c4f1985d/plugins/cdda/cdda.c#L893) -- a custom procedural dialog
