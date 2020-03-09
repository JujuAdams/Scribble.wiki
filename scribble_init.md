`scribble_init(fontDirectory, defaultFont, autoScan)`

**Returns:** N/A (`0`)

|Argument|Name           |Purpose                                                               |
|--------|---------------|----------------------------------------------------------------------|
|0       |`fontDirectory`|The directory to look in (relative to game_save_id) for font .yy files|
|1       |`defaultFont`  |The name of the default Scribble font to use, as a string             |
|2       |`autoScan`     |Whether or not to automatically find normal font .yy files in the font directory.|

_**N.B.** The `autoScane` feature only works for normal fonts (non-spritefont), and only on desktop platforms._