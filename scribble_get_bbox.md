```
Gets the position of the bounding box for a text element.

Returns: a 4-element array containing the positions of the bounding box for a text element
@param string(orElement)   The text to get the bounding box for. Alternatively, you can pass a text element into this argument from a previous call to scribble_draw().
@param x                   The x position in the room to draw at. Defaults to 0
@param y                   The y position in the room to draw at. Defaults to 0
@param [leftMargin]        The additional space to add to the left-hand side of the box. Positive values create more space. Defaults to 0
@param [topMargin]         The additional space to add to the top of the box. Positive values create more space. Defaults to 0
@param [rightMargin]       The additional space to add to the right-hand side of the box. Positive values create more space. Defaults to 0
@param [bottomMargin]      The additional space to add to the bottom of the box. Positive values create more space. Defaults to 0

All optional arguments accept <undefined> to indicate that the default value should be used.
```