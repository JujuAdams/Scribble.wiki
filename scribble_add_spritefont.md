Scribble requires that you explicitly initialise fonts for use with Scribble. This is a three-step process:

1) Add a normal GameMaker font resource through the IDE
2) Add the font's .yy file as an Included File (found in the font's folder in the project directory)
3) Call `scribble_add_spritefont()` targeting the font

Scribble needs to access information that GameMaker generates. All this information is contained in a single .yy file in the font's folder on disk inside the project directory. This file can sometimes be frustrating to locate, but fortunately there's a shortcut we can take. In the IDE, Navigate to the font resource you wish to add and right click on it. From the drop-down menu, select "Show In Explorer". A window will open showing various files for the font resource. You can drag-and-drop the .yy file into the GameMaker IDE to add it as an Included File.

***Please note** that if you change any font properties then the associated .yy file in Included Files will need to be updated too.*

```
Adds a spritefont for use with Scribble.

@param fontName       String name of the spritefont to add.
@param mapString      String from which sprite sub-image order is taken. (Same behaviour as GameMaker's native font_add_sprite_ext())
@param separation     The space to leave between each letter. (Same behaviour as GameMaker's native font_add_sprite_ext())
@param [spaceWidth]   Pixel width of the space character. Defaults to emulating GameMaker's behaviour.

Scribble's spritefonts emulate GameMaker's native behaviour. Spritefonts otherwise behave indentically to normal fonts within Scribble.
All Scribble spritefonts are proportional as per GameMaker's font_add_sprite_ext() function.
```

For more information on the behaviour of [`font_add_sprite_ext()`](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/fonts/font_add_sprite_ext.html), please refer to the GameMaker Studio 2 documentation.