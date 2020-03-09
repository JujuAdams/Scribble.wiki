`scribble_draw_set_wrap(minLineHeight, maxBoxWidth, [maxBoxHeight], [characterWrap])`

**Returns:** N/A (`0`)

|Argument|Name           |Purpose                                                               |
|--------|---------------|----------------------------------------------------------------------|
|0       |`content`      |Either:<br>1. A string<br>2. A previously created text element|
|1       |`x`            |x position in the room                                     |
|2       |`y`            |y position in the room                                     |
|[3]     |`[leftPad]`    |Extra space on the left-hand side of the textbox. Positive values create more space. Defaults to 0|
|[4]     |`[topPad]`     |Extra space on the top of the textbox. Positive values create more space. Defaults to 0|
|[5]     |`[rightPad]`   |Extra space on the right-hand side of the textbox. Positive values create more space. Defaults to 0|
|[6]     |`[bottomPad]`  |Extra space on the bottom of the textbox. Positive values create more space. Defaults to 0|


```
@param minLineHeight    The minimum line height for each line of text. Use a negative number (the default) for the height of a space character of the default font
@param maxBoxWidth      The maximum width for the whole textbox. Use a negative number (the default) for no limit
@param [maxBoxHeight]   The maximum height for the whole textbox. Use a negative number (the default) for no limit
@param [characterWrap]  Whether to wrap text per character (rather than per word). Defaults to <false>. This is useful for very tight textboxes and some East Asian languages

This operates in a very similar way to GameMaker's native draw_text_ext() function ("sep" is minLineHeight and "w" is maxBoxWidth).
```

This script sets Scribble's draw state. All text drawn with [`scribble_draw()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw) will use these settings until they're overwritten, either by calling this script again or by calling [`scribble_draw_reset()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_reset) or [`scribble_draw_set_state()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_state).