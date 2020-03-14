`scribble_autotype_add_event(name, script)`

**Returns:** N/A (`0`)

|Argument|Name        |Purpose                                                               |
|--------|------------|----------------------------------------------------------------------|
|0       |`name`      |Name of the new formatting tag to add e.g. `rumble` adds the tag `[rumble]` for use|
|1       |`script`    |Script asset to execute|

Events are scripts that are executed during an [autotype fade in](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_fade_in) animation. As each character is revealed, Scribble will check if any events are present at that position in the text and, if so, Scribble will **immediately** execute that script. This can be used for many purposes including triggering sound effects, changing character portraits, starting movement of instances, starting weather effects, giving the player items, and so on.

Here's an example. Let's say we run this code in the Create event of an object:
```
scribble_autotype_add_event("rumble", callbackRumble);
element = scribble_draw("Here's some[rumble,2.5] screenshake!);
scribble_autotype_fade_in(element, 0.5);
```
And then in the Draw event we run:
```
scribble_draw(x, y, element);
```
The object will draw the text `Here's some screenshake!`, slowly revealling the text character by character. When the `e` of the word `some` is displayed, Scribble will automatically call the script `callbackRumble`.