`scribble_autotype_fade_in(element, method, speed, smoothness)`

**Returns:** N/A (`0`)

|Argument|Name        |Purpose                                                               |
|--------|------------|----------------------------------------------------------------------|
|0       |`element`   |Text element to target. This element must have been created previously by [`scribble_draw()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw)|
|1       |`method`    |Typewriter method to use to fade in, either per-character or per-line. See below |
|2       |`speed`     |Amount of text to reveal per tick (1 tick is usually 1 frame). This is character or lines depending on the method defined above|
|3       |`smoothness`|How much text fades in. Higher numbers will allow more text to be visible as it fades in|
