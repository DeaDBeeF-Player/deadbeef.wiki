## TL;DR

1. Make or download a debug build of DeaDBeeF.
1. Run DeaDBeeF in GDB: `gdb deadbeef`.
1. In the GDB command prompt, type `r` and press `Return`.
1. Make DeaDBeeF crash, and go back to the GDB command prompt.
1. Type `thread apply all backtrace` and press `Return`.
1. Copy and paste the complete output into your bug report (it may be multiple pages).

## Introduction

A backtrace is the chain of function calls in the program at a given moment.

It allows developers to investigate crashes or hangs that they can't reproduce on their computers.

To make a good backtrace, you need a build which contains debug information. With it, the backtrace shows function names and line numbers. Without it, the backtrace may only contain memory addresses, which are different for each build, and useless to the developers.

Even if you're not a programmer, you can make a backtrace, and help to get the bug fixed. Just follow the instructions.

You need to know how to run a terminal application, and how to execute a few commands in it. There are two ways to get a debug build: download it (section 1), which is easier, or make your own (section 2).

## 1. Downloading a debug build

Debug builds contain debug information, and are compiled with optimizations turned off.

Get the latest one from the [nightly Linux builds](https://sourceforge.net/projects/deadbeef/files/Builds/master/linux/): the name of the file starts with `deadbeef-static-debug`. Choose the one for your CPU, usually `x86_64`.

<img width="428" alt="The debug build in the list of downloads" src="https://github.com/user-attachments/assets/bf76348a-4622-4b69-ba50-916053d9f415" />

Unpack it, and use the `deadbeef` file from the unpacked folder in section 3.

## 2. Making your own debug build

Skip this section if you have downloaded a debug build.

Follow the [[Detailed Build Instructions|Detailed-Build-Instructions]], but add `--buildtype=debug` when configuring:

```
CC=clang CXX=clang++ OBJC=clang meson setup build --buildtype=debug
meson compile -C build
sudo meson install -C build
```

Builds made without this option have debug information too, and are often good enough for a backtrace. But they are optimized, so the values of some variables and function arguments will be unavailable.

Packages from Linux distributions are usually stripped, which means that the debug information was removed from them.

## 3. Generating the backtrace

* install GDB, e.g. `sudo apt install gdb`;
* quit DeaDBeeF, if it's already running;
* run `gdb deadbeef` (or `gdb ./deadbeef` in the folder of the downloaded build), and execute the `r` command in the GDB shell -- the player should start;
* reproduce the crash, or press Ctrl+C in GDB after the hang occurs;
* in GDB, execute the `thread apply all backtrace` command;
* copy the complete output into [your bug report](https://github.com/DeaDBeeF-Player/deadbeef/issues), or attach it as a text file.

## 4. After you've got the backtrace

Please keep the debug build until the developers respond. They may need additional information, which you can get from the build you have, and that would significantly speed up fixing the problem.

When the bug is fixed, and you don't need the debug build anymore, you can remove your own build by running `sudo ninja -C build uninstall` in the source folder, or install a newer version over it.

Thanks for helping!
