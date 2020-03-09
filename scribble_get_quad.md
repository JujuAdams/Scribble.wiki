`scribble_get_quad(content, x, y, [leftPad], [topPad], [rightPad], [bottomPad])`

**Returns:** 8-element array containing the positions of each corner of the text element's box (use the `SCRIBBLE_QUAD` enum to get each coordinate pair)

|Argument|Name           |Purpose                                                               |
|--------|---------------|----------------------------------------------------------------------|
|0       |`content`      |Either:<br>1. A string to be drawn<br>2. A previously created text element|
|1       |`x`            |x position in the room to draw at                                     |
|2       |`y`            |y position in the room to draw at                                     |
|[3]     |`[leftPad]`    |Extra space on the left-hand side of the textbox. Positive values create more space. Defaults to 0|
|[4]     |`[topPad]`     |Extra space on the top of the textbox. Positive values create more space. Defaults to 0|
|[5]     |`[rightPad]`   |Extra space on the right-hand side of the textbox. Positive values create more space. Defaults to 0|
|[6]     |`[bottomPad]`  |Extra space on the bottom of the textbox. Positive values create more space. Defaults to 0|

The padding arguments can be given the value `undefined` to indicate that the default value should be used.