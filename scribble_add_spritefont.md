Spritefonts work similarly to standard fonts and they are interchangeable when drawing text. They do, however, have some key differences during setup:

1) Spritefonts use a sprite asset rather than a font asset
2) Spritefonts do not require a .yy file to be added as an included file
3) Spritefonts will not be found using the autoscan feature of `scribble_init()` and must be added manually in code
4) Use `scribble_add_spritefont()` instead of `scribble_add_font()`

***Please note** that a sprite used for a spritefont must have its collision type set to "Precise Per Frame"*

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