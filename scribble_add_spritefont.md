`scribble_add_spritefont(fontName, mapString, separation, [spaceWidth])`

**Returns:** N/A (`0`)

|Argument|Name           |Purpose                                                               |
|--------|---------------|----------------------------------------------------------------------|
|0       |`fontName`     |String name of the spritefont to add|
|1       |`mapString`    |String from which sprite sub-image order is taken (Same behaviour as GameMaker's native [`font_add_sprite_ext()`](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/fonts/font_add_sprite_ext.html))|
|2       |`separation`   |The space to leave between each letter (Same behaviour as GameMaker's native [`font_add_sprite_ext()`](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/fonts/font_add_sprite_ext.html))|
|[3]     |`[spaceWidth]` |Pixel width of the space character. Defaults to emulating GameMaker's behaviour|

Spritefonts are proportional as per GameMaker's [`font_add_sprite_ext()`](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/fonts/font_add_sprite_ext.html) function.

Sprites used for spritefonts have specific requirements that must be met for Scribble to render them properly:
1) Collision mask mode set to **Automatic**
2) Colllision mask type set to **Precise Per Frame (Slow)**
3) "Separate Texture Page" set to **off**
4) The sprite must have at least a 1 pixel transparent border around the edge

Unlike [standard fonts](https://github.com/JujuAdams/scribble/wiki/scribble_add_font), spritefonts do **not** need to have any files added as Included Files.

Spritefonts will **not** be added by using the `autoScan` feature of [`scribble_init()`](https://github.com/JujuAdams/scribble/wiki/scribble_init). Each spritefont must be added manually by calling `scribble_add_spritefont()`.

`scribble_add_spritefont()` emulates the behaviour of [`font_add_sprite_ext()`](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/fonts/font_add_sprite_ext.html). For more information on the behaviour of [`font_add_sprite_ext()`](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/fonts/font_add_sprite_ext.html), please refer to the GameMaker Studio 2 documentation.