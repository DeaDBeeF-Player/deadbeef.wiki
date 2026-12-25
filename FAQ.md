## General

### How do I contribute?

If you want to contribute to the project and make it better, your help is very welcome. Please see the [CONTRIBUTING.md](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/CONTRIBUTING.md) file for more information.

### I want to help with translation. How do I do that?

If you find an issue with translation, please submit a new issue.
At the time of writing (Dec 2026), translations are being managed by a coding agent, and the process for human contributions has not been established yet.

It is not recommended to submit pull requests, unless you find a mistake in the existing translations, and want to correct.
Your submission will go through a coding agent screening anyway, and it's not guaranteed that the change will land as-is.

### Deadbeef crashes or freezes. I want to report a bug. How do I do that?

Post a github issue. If it's easily reproducible - no other actions needed.
If it's not reproducible -- you may need to make a [GDB backtrace](https://github.com/DeaDBeeF-Player/deadbeef/wiki/Reporting-a-crash-using-gdb).

## Player

### Deadbeef takes too much CPU% when playing mp3/ogg/flac

* Try switching off the Resampler DSP plugin, if you are using it, or reconfigure it to use less CPU-intensive algorithm. Make sure to enable ALSA resampling, in ALSA plugin settings.
* If you are using PulseAudio, try to switch to ALSA output.
* If using ALSA, switch dmix to use 44100 Hz samplerate if your soundcard supports it. Read ALSA manual for the info on how to do that.
* With certain formats (DSF) you need to make sure that Resampler plugin is first in the DSP chain.

### Deadbeef takes too much CPU% when playing APE files

APE files encoded with extreme compression settings may be very CPU intensive to decode. Consider switching to WavPack or FLAC.

### Last.fm scrobbling suddenly stopped working. My username and password are correct.

Make sure your computer clock is set to correct time.
If this doesn't help, please check the [Last.fm scrobbler server status page](http://status.last.fm/)

## Project

### Where is the project's roadmap?

It's developed in free time, and doesn't really have a fixed roadmap.
People are working on whatever is important to them.

### How do I use collection manager / media library / ... ?

It's available starting with version 1.10, you will need to customize UI a bit to add media library component - use Design Mode.

### Windows port?

The windows port is available, and has its own [github repository](https://github.com/DeaDBeeF-for-Windows/deadbeef) and [web page](https://deadbeef-for-windows.github.io/).

### iOS port?

No specific plans.

### Android port?

There used to be 2 releases of Deadbeef for android -- one was simply called "Deadbeef", and the other newer one "DDB2".
Developer has lost interest in android platform, and abandoned these projects around 2017 or so.
Releases are no longer available in Google Play Store, and there's no plans to bring them back.

### I have many ideas about what Deadbeef developers should be working on

Post feature requests as github issues. If your ideas are interesting to developers - they may get added eventually.

### Why Deadbeef is not available from \<my favorite distribution\>'s official package repository? or PPA?

Too much effort needed. Have no time available for that.

### Can I donate money?

Check [here](http://deadbeef.sourceforge.net/support.html).