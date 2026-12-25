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
If this doesn't help, check whether [Last.fm](https://www.last.fm/) itself is working.

### How do I use the collection manager / media library / ... ?

The media library is available starting with version 1.10. You may need to customize the UI to add the media library widget: turn on Design Mode, and insert it where you like.

See also [[Customizing Media Library Queries]].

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

It takes too much effort, and we have no time available for that.

### Can I donate money?

Yes, please see [the support page](https://deadbeef.sourceforge.io/support.html).
