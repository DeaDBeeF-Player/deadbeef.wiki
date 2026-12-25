# Introduction

The Converter plugin runs an external encoder program, and you can configure its command line in the encoder preset.

The best way to learn how to write a command line for any encoder is to look at the standard DeaDBeeF presets.

There are 3 methods of passing the audio data to the encoder: a pipe, a temporary file, and the source file itself.

These substitutions are available in the command line:

* `%o` -- the output file name, as configured in the main Converter dialog
* `%i` -- the input file name: the temporary file, or the source file, depending on the method

Both are quoted automatically, so don't put quotes around them.

# Via pipe

This is the preferred way, but not all encoders support it.

Example:

```
lame --preset cbr 320 - %o
```

In this example, `-` tells the encoder to read the input data from the standard input. Make sure to select `Method: Pipe` in the preset configuration dialog.

# Via temporary file

Example:

```
ttaenc -e -o %o %i
```

In this example, `%i` is the temporary WAV file, which is written by the Converter plugin before the encoder starts. Select `Method: Temp File` in the preset configuration dialog.

This method works with all encoders that can read WAV files, but it has a file size limit (the RIFF WAVE format is limited to 4 GB), and it's not possible to display a progress bar while encoding.

# Via source file

With `Method: Source File`, `%i` is the original file of the track. The Converter plugin doesn't decode it, so the encoder must be able to read its format, and DSP processing is not applied.
