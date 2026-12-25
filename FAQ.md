## General

### How do I contribute?

If you want to contribute to the project and make it better, your help is very welcome. Please see the [CONTRIBUTING.md](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/CONTRIBUTING.md) file for more information.

### I want to help with translation. How do I do that?

If you find an issue with a translation, please submit a new issue.
At the time of writing (Dec 2026), translations are being managed by a coding agent, and the process for human contributions has not been established yet.

It is not recommended to submit pull requests, unless you find a mistake in the existing translations, and want to correct it.
Your submission will go through a coding agent screening anyway, and it's not guaranteed that the change will land as-is.

### DeaDBeeF crashes or freezes. I want to report a bug. How do I do that?

Post a [GitHub issue](https://github.com/DeaDBeeF-Player/deadbeef/issues). If the problem is easy to reproduce, describe the steps -- no other actions are needed.
If it's not, you may need to make a [[GDB backtrace|Reporting a crash using gdb]].

## Player

### DeaDBeeF uses too much CPU when playing MP3/Ogg/FLAC

* Try switching off the Resampler DSP plugin, if you are using it, or reconfigure it to use a less CPU-intensive algorithm. Make sure to enable ALSA resampling in the ALSA plugin settings.
* If you are using PulseAudio, try switching to the ALSA output.
* If you are using ALSA, switch dmix to the 44100 Hz sample rate, if your sound card supports it. Read the ALSA manual to find out how to do that.
* With certain formats (DSF), you need to make sure that the Resampler plugin is first in the DSP chain.

### DeaDBeeF uses too much CPU when playing APE files

APE files encoded with extreme compression settings may be very CPU-intensive to decode. Consider switching to WavPack or FLAC.

### Last.fm scrobbling suddenly stopped working. My username and password are correct.

Make sure your computer clock is set to the correct time.
If this doesn't help, check whether Last.fm has an outage: see the official status account on [Mastodon](https://mastodon.world/@lastfmstatus) or [Bluesky](https://bsky.app/profile/lastfmstatus.bsky.social), or the [Last.fm support forums](https://support.last.fm/).

### How do I use the collection manager / media library / ... ?

The media library is available starting with version 1.10. It finds the music in the folders you choose, and displays it as a tree. How to open it depends on the user interface.

**CocoaUI** (the default on macOS and in the nightly Windows builds)

The media library is in the sidebar of the main window.

1. If you don't see the sidebar, select `View` → `Show Sidebar`.
2. Click `Configure` at the top of the sidebar. You can also open these settings from the menu: `Media Library Settings…` is in the application menu on macOS, and in the `Edit` menu on other systems.
3. Make sure that `Enable media library` is checked, and click `+` to add your music folders. Scanning starts right away.

**GTK UI** (the default on Linux)

1. Turn on `View` → `Design Mode`.
2. Right-click the place where you want the media library, and insert the `Media Library Viewer` widget. Then turn Design Mode off.
3. Click `Configure` in the widget, and add your music folders.

**Playing music from the media library**

* Double-click a track, or a whole album, artist or folder, to play it. NOTE: this replaces the contents of the playlist named "Default".
* Middle-click to add it to the end of that playlist instead, without replacing anything.
* You can also drag items to any playlist.
* Use the search field above the tree to find something quickly.
* Use the dropdown above the tree to switch between views, such as "Albums" or "Folders". To create your own, see [[Customizing Media Library Queries]].

## Project

### Where is the project's roadmap?

DeaDBeeF is developed in free time, and doesn't really have a fixed roadmap.
People are working on whatever is important to them.

### Is there a Windows version?

Yes. Builds for Windows (x86_64) are made from the main repository: see the [nightly Windows builds](https://sourceforge.net/projects/deadbeef/files/Builds/master/windows/).

There is also the separate DeaDBeeF for Windows project, with its own [GitHub repository](https://github.com/DeaDBeeF-for-Windows/deadbeef) and [web page](https://deadbeef-for-windows.github.io/).

The following plugins are not available in the Windows builds, because they depend on features of other systems: ALSA, OSS, PulseAudio and PipeWire outputs, Audio CD, MMS streaming, MPRIS, and desktop notifications.

### Is there an iOS version?

There are no specific plans.

### Is there an Android version?

There used to be 2 releases of DeaDBeeF for Android -- one was simply called "DeaDBeeF", and the other, newer one was called "DDB2".
The developer has lost interest in the Android platform, and abandoned these projects around 2017.
The releases are no longer available in the Google Play Store, and there are no plans to bring them back.

### I have many ideas about what DeaDBeeF developers should be working on

Post feature requests as [GitHub issues](https://github.com/DeaDBeeF-Player/deadbeef/issues). If your ideas are interesting to the developers, they may get added eventually.

### Why is DeaDBeeF not available from \<my favorite distribution\>'s official package repository, or a PPA?

Because of the packaging rules of most Linux distributions. They require programs to use the libraries which the distribution itself provides, and don't accept programs that bring their own.

This can't work for DeaDBeeF. It's a cross-platform player, and it has to work equally well on all systems, so it depends on:

* **Custom libraries**, made or adapted specifically to make DeaDBeeF work on all supported platforms.
* **Patched libraries.** Some libraries need fixes to work correctly, or to be fast enough. The versions packaged by distributions don't have these fixes, and are often out of date.
* **Libraries which many distributions don't have at all**, such as libdispatch, which is missing from Debian and recent Ubuntu versions.

Removing all this to satisfy the packaging rules would make the player worse for everyone. Changing the rules is up to the distributions, so if you'd like to see DeaDBeeF in yours, please ask its maintainers.

Meanwhile, you can get DeaDBeeF from [the official website](https://deadbeef.sourceforge.io/download.html). The builds there include everything they need, and there are also packages for Debian/Ubuntu and Arch Linux.

### Can I donate money?

Yes, thank you! DeaDBeeF is free, and it's developed in free time, so every donation is appreciated. You can find the ways to donate on [the support page](https://deadbeef.sourceforge.io/support.html).

Donations are voluntary: they don't unlock any features, and don't buy priority for bug reports or feature requests.

If you'd rather help in another way, you can [report bugs](https://github.com/DeaDBeeF-Player/deadbeef/issues), [contribute code](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/CONTRIBUTING.md), or tell your friends about the player.
