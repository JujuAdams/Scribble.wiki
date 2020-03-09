`scribble_init(fontDirectory, defaultFont, autoScan)`

**Returns:** N/A (`0`)

|Argument|Name           |Purpose                                                               |
|--------|---------------|----------------------------------------------------------------------|
|0       |`fontDirectory`|The directory to look in (relative to game_save_id) for font .yy files|
|1       |`defaultFont`  |The name of the default Scribble font to use, as a string|
|2       |`autoScan`     |Whether or not to automatically find normal font .yy files in the font directory. N.B. This only works for normal fonts, and on desktop platforms|





```
Prepares Scribble for use.
This script should be called before any other Scribble script.

@param fontDirectory    The directory to look in (relative to game_save_id) for font .yy files.
@param defaultFont      The name of the default Scribble font to use, as a string.
@param autoScan         Whether or not to automatically find normal font .yy files in the font directory.
                        N.B. This only works for normal fonts, and on desktop platforms.

This script achieves the following things:
1) Define the default font directory to pull font .yy files from
2) Create global text elements to store data and state
3) Define custom colours analogues for GM's native colour constants
4) Define names for default effects - wave, shake, rainbow
5) Creates a vertex format
6) Cache uniform indexes for the shd_scribble shader
7) Build a lookup table for decoding hexcode colours in scribble_draw()
8) Automatically scans Included Files for fonts (if enabled)
```