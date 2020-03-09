`scribble_get_bbox(content, x, y, [leftPad], [topPad], [rightPad], [bottomPad])`

**Returns:** 4-element array containing the positions of the bounding box for a text element

|Argument|Name           |Purpose                                                               |
|--------|---------------|----------------------------------------------------------------------|
|0       |`content`      |The directory to look in (relative to game_save_id) for font .yy files|
|1       |`x`            |x position in the room to draw at                                     |
|2       |`y`            |y position in the room to draw at                                     |
|[3]     |`[leftPad]`    |Extra space on the left-hand side of the textbox. Positive values create more space. Defaults to 0|
|[4]     |`[topPad]`     |Extra space on the top of the textbox. Positive values create more space. Defaults to 0|
|[5]     |`[rightPad]`   |Extra space on the right-hand side of the textbox. Positive values create more space. Defaults to 0|
|[6]     |`[bottomPad]`  |Extra space on the bottom of the textbox. Positive values create more space. Defaults to 0|

The padding arguments can be given the value `undefined` to indicate that the default value should be used.