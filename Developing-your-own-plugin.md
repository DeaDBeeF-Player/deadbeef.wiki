## Plugin types

There are several plugin types in DeaDBeeF. As a plugin author, you need to decide which type of plugin you want.

### Decoder

Reads source files, and converts them to PCM format for playback. The decoder is also responsible for checking the file format (probing), inserting the track (or all subtracks) into the playlist, seeking in the file, and reading and writing metadata. Some of these features are optional to implement, but all of them are highly desirable in a good decoder plugin. There is a [decoder plugin template](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/examples/decoder_template.c) in the `examples` folder of the source distribution. It might be slightly outdated, but should be very handy to start off.

### Output

Accepts PCM input, and plays it back through some sound API, for example ALSA or OSS. It also needs to handle play/pause/stop commands. It is easiest to start off from an existing plugin: the OSS and NULL output plugins are very simple.

### DSP

DSP plugins accept PCM, and do some processing on it. A good example is the EQ. There is a [DSP plugin template](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/examples/dsp_template.c) too.

### Misc

Miscellaneous plugins can do anything not directly related to audio and I/O: for example, the Last.fm scrobbler, converter, GUI extensions, visualizations, etc. Some of them run in their own thread, and exchange messages with the DeaDBeeF core, and others are purely event driven. Any plugin which doesn't fit in another category should be a Misc plugin.

To add a widget to the GTK UI, see [[Widget boilerplate]].

### VFS

VFS plugins implement access to files over a unified interface, which is similar to the stdio file API. DeaDBeeF itself supports normal local files, and ships with the `vfs_curl` (streaming over protocols provided by libcurl, such as HTTP and FTP) and `vfs_zip` (ZIP archives) plugins. This plugin type can be used to implement support for other protocols, archive formats, etc.

The API supports opening, reading, seeking and folder listing, and some extra functions for network streams, such as getting the content type and aborting a hanging connection. Writing is not supported.

### Playlist

This type of plugin is responsible for loading playlists in different formats. For example, support for the M3U and PLS formats is implemented in the playlist plugin called "m3u".

### GUI

This type of plugin is almost like the Misc plugins, with a few important differences:

* There can only be one GUI plugin running at the same time, selected using the "gui_plugin" config file option.
* The start method of the GUI plugin is executed last, after all plugins have been loaded and connected.
* It runs on the main thread, and is launched directly from the "main" function.
* Its file has to be named in a special way: `ddb_gui_NAME.so`, where NAME is the name which will be shown in the GUI plugin selector in the preferences.

## Where to start

Normally, you need to `#include <deadbeef/deadbeef.h>`, and build your plugin as a shared library, like this:

```
cc -std=c99 -shared -fPIC -O2 -o myplugin.so myplugin.c
```

The file `/usr/include/deadbeef/deadbeef.h` should have been installed with the player itself. If not, look for a package named `deadbeef-devel`, or something like this, or get the file from the source tarball. `deadbeef.h` has some important comments, so you should read it.

At the beginning of the file, there is a description of how to write your plugin entry point function.

This entry point normally should only do one thing: return a pointer to the plugin declaration structure. See the source code of other plugins to see how it works. It is a very simple concept.

To add settings to your plugin, see [[GUI Script Syntax]].

## Plugin initialization order

1. All plugins are loaded using dlopen, and their `_load` entry point is called (the GUI plugin is loaded before everything else, but please don't rely on it).
2. The optional "start" method is called for each plugin _excluding_ the GUI plugin. A plugin will be unloaded if "start" returns -1.
3. The optional "connect" method is called for each plugin _including_ the GUI plugin. A plugin will be unloaded if "connect" returns -1.
4. The `DB_EV_PLUGINSLOADED` message is sent to all plugins.
5. The "start" method of the GUI plugin is called.

### Explanation

Many plugins use functionality of other plugins.

To do this, plugins must connect with other plugins. To decide how and when to do it, you need to understand how plugins are loaded and initialized.

* The order of plugin loading and initialization is _undefined_. You must never assume that your plugin will be loaded before or after some other plugin.
* The correct place to connect to another plugin is the "connect" method of your plugin.
* Some plugins can unload if their "connect" returns an error, so sometimes it makes sense to initialize your stuff in the `DB_EV_PLUGINSLOADED` event handler. In this case you will know for sure that you have the final plugin list, and nothing will suddenly disappear.

### Use cases for start, connect and DB_EV_PLUGINSLOADED

1. start: use it for your plugin initialization, e.g. checking system requirements.
2. connect: use it for detecting if other plugins are available. For example, if you want to use the EQ plugin from your plugin, "connect" is the place to check if the EQ is available.
3. `DB_EV_PLUGINSLOADED`: use this if you must be 100% sure that all plugins are loaded and fully initialized, e.g. if you need to get a function pointer from another plugin, and store it.

## Backwards compatibility

DeaDBeeF has had a stable backwards-compatible API since version 0.5.0.

The API itself is versioned. The API version consists of 2 numbers: the major and the minor version. A change in the major version means that the API is not compatible with the previous version anymore. API versions start from 1.0 and go upwards -- 1.1, 1.2, etc. You can find the API version history in `deadbeef.h`.

It is preferred that all plugins are developed using the latest SDK (`deadbeef.h`), even if you target older DeaDBeeF releases.

To learn how to make your plugin compatible with current and future releases of DeaDBeeF, you need to understand the concepts of the target API version and the API level.

Setting the target API version is the most important (and the only critical) part, and is supported since API 1.0.

Setting the API level is supported since API 1.5, and it's not critical to do -- it just makes the developer's life easier.

You can also get warnings about deprecated functions, if needed. This is also supported since API 1.5.

### Setting the target API version

This is the minimum API version that your plugin supports. For example, if you want your plugin to work on DeaDBeeF 1.8.0 and up, the target API version is 1.10. You can find this in `deadbeef.h`.

Set it with the `DDB_REQUIRE_API_VERSION` macro in your plugin declaration structure:

```c
static DB_misc_t plugin = {
    DDB_REQUIRE_API_VERSION (1, 10)
    .plugin.type = DB_PLUGIN_MISC,
    // ...
};
```

This will tell DeaDBeeF that the plugin is compatible with DeaDBeeF 1.8.0 and up, until the API major version changes to anything other than 1.

Please don't release plugins without it, because then no version checking is done.

### Setting the API level

The API level is the number corresponding to the API minor version, which says "my plugin requires at least version X to build".

By default, it's set to the maximum API version of your `deadbeef.h`.

You can change it using the `DDB_API_LEVEL` preprocessor definition. For example, by adding `-DDDB_API_LEVEL=10` to the CFLAGS in your Makefile, you tell the SDK that your plugin requires the functions up to API version 1.10 (DeaDBeeF 1.8.0), but not higher. After you do that, any functions or data structures that appeared in later versions will not be available to your plugin.

### Getting warnings about deprecation

The deprecation warnings are disabled by default. They can be enabled by setting `DDB_WARN_DEPRECATED` to 1, e.g. by adding `-DDDB_WARN_DEPRECATED=1` to your CFLAGS.

The warnings will tell you which functions are considered deprecated on the selected API level, because better alternatives have been implemented.

## Localization

DeaDBeeF can't translate your plugin's texts for you, so your plugin needs to bring its own translations. You can embed them in the plugin with [tinytext](https://github.com/DeaDBeeF-Player/tinytext), the small library DeaDBeeF itself uses, and still ship a single file.

See [Localizing 3rd-party plugins](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/docs/LOCALIZING_3RD_PARTY_PLUGINS.md) for instructions and a sample plugin.

## What's next?

Read the source code of other plugins, come chat with the devs on [Discord](https://discord.gg/GTVvgSqZrr), and don't be afraid to ask. We are trying to be as friendly to newcomers as possible, and we are willing to help.

When your plugin is ready, you can add it to the list of [[3rd party plugins|Plugins]].
