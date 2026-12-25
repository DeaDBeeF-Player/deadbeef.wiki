This page is about Linux, BSD and similar systems. For macOS and Windows, see [README.md](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/README.md#building-deadbeef-from-source).

## Summary

* Install Git, the Clang toolchain, Meson (0.61 or newer) and Ninja. GCC is not supported.
* Clone the DeaDBeeF git repository, and get the submodules:

```
git clone https://github.com/DeaDBeeF-Player/deadbeef.git
cd deadbeef
git submodule update --init
```

* Install the dependencies: see below for Debian and Ubuntu, or the full list in the [README](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/README) file.
* Configure, build and install:

```
CC=clang CXX=clang++ OBJC=clang meson setup build
meson compile -C build
sudo meson install -C build
```

`meson setup` ends with a "Plugin Summary". Plugins with missing dependencies are disabled automatically, so check that everything you need has "YES" there. In particular, you need a GTK UI and an output plugin, such as ALSA. After installing missing dependencies, run `meson setup --reconfigure build`.

The build options are described in the [README](https://github.com/DeaDBeeF-Player/deadbeef/blob/master/README) file, and `meson configure build` lists all of them.

To uninstall, run `sudo ninja -C build uninstall`.

## Debian and Ubuntu

### Required dependencies

```
sudo apt-get install -y build-essential git clang meson ninja-build nasm python3 pkg-config gettext libjansson-dev libblocksruntime-dev
```

If your distribution has an older Meson than 0.61, install it with `pip3 install meson ninja`.

You also need libdispatch. Ubuntu 22.04 has it as a package: `sudo apt-get install -y libdispatch-dev`. Debian and newer Ubuntu versions don't, so there you need to [build it](#building-libdispatch).

### Optional dependencies

```
sudo apt-get install -y libsamplerate0-dev libgtk2.0-dev libgtk-3-dev libasound2-dev libvorbis-dev libcurl4-openssl-dev libjpeg-dev libpng-dev libmad0-dev libmpg123-dev libflac-dev libwavpack-dev libsndfile1-dev libavformat-dev libpulse-dev libfaad-dev zlib1g-dev libzip-dev libpipewire-0.3-dev libnotify-dev libopusfile-dev libcdio-dev libcddb2-dev
```

| Package | Needed for |
| --- | --- |
| libsamplerate0-dev | Resampler |
| libgtk2.0-dev | GTK2 interface |
| libgtk-3-dev | GTK3 interface |
| libasound2-dev | ALSA output |
| libvorbis-dev | Ogg Vorbis |
| libcurl4-openssl-dev | Last.fm, network streaming |
| libjpeg-dev | JPEG cover art |
| libpng-dev | PNG cover art |
| libmad0-dev | MP3 via libmad |
| libmpg123-dev | MP3 via mpg123 |
| libflac-dev | FLAC |
| libwavpack-dev | WavPack |
| libsndfile1-dev | WAV, AIFF |
| libavformat-dev | FFmpeg codecs |
| libpulse-dev | PulseAudio output |
| libfaad-dev | AAC via FAAD2 |
| zlib1g-dev | PSF, PSF2, VGZ |
| libzip-dev | Playing from ZIP archives |
| libpipewire-0.3-dev | PipeWire output |
| libnotify-dev | Notification popups |
| libopusfile-dev | Opus |
| libcdio-dev, libcddb2-dev | Audio CD |

### Building libdispatch

Clone [the code](https://github.com/swiftlang/swift-corelibs-libdispatch), and build it using CMake and Ninja:

```
sudo apt-get install -y git cmake ninja-build clang
git clone https://github.com/swiftlang/swift-corelibs-libdispatch.git
cd swift-corelibs-libdispatch
cmake -G Ninja -B build -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local
ninja -C build
sudo ninja -C build install
sudo ldconfig
```
