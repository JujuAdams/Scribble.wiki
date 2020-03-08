**This wiki is currently being populated, please excuse any missing information.**

All function information can also be found in the Scribble source code.

&nbsp;

### Core Scripts

*Initialisation*

- [`__scribble_config()`](https://github.com/JujuAdams/scribble/wiki/__scribble_config)
- [`scribble_init(fontDirectory, defaultFont, autoScan)`](https://github.com/JujuAdams/scribble/wiki/scribble_init)
- [`scribble_add_font(fontName, path)`](https://github.com/JujuAdams/scribble/wiki/scribble_add_font)
- [`scribble_add_spritefont(fontName, mapString, separation, [spaceWidth])`](https://github.com/JujuAdams/scribble/wiki/scribble_add_spritefont)
- [`scribble_add_color(name, colour, [colourIsGameMakerBGR])`](https://github.com/JujuAdams/scribble/wiki/scribble_add_color)

*Drawing*

- [`scribble_draw(x, y, content)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw)
- [`scribble_get_bbox(content, x, y, [leftPad], [topPad], [rightPad], [bottomPad])`](https://github.com/JujuAdams/scribble/wiki/scribble_get_bbox)
- [`scribble_get_quad(content, x, y, [leftPad], [topPad], [rightPad], [bottomPad])`](https://github.com/JujuAdams/scribble/wiki/scribble_get_quad)

[*Drawing Options* a.k.a. "Draw State"](https://github.com/JujuAdams/scribble/wiki/Drawing-Options)

- [`scribble_draw_set_box_align(boxHAlign, boxVAlign)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_box_align)
- [`scribble_draw_set_wrap(minLineHeight, maxBoxWidth, [maxBoxHeight], [characterWrap])`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_wrap)
- [`scribble_draw_set_transform(xscale, yscale, angle)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_transform)
- [`scribble_draw_set_blend(colour, alpha)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_blend)
- [`scribble_draw_set_animation(...)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_animation)
- [`scribble_draw_reset()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_reset)
- [`scribble_draw_set_fade(fadeIn, position, method, smoothness)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_fade) **(candidate for deprecation)**

&nbsp;

### Extra Functionality

*Typewriter* a.k.a *Autotype*

- [`scribble_autotype_fade_in(element, method, speed, smoothness)`](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_fade_in)
- [`scribble_autotype_fade_out(element, method, speed, smoothness)`](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_fade_out)
- [`scribble_autotype_skip(element)`](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_skip)
- [`scribble_autotype_get(element)`](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_get)
- [`scribble_autotype_set_sound(element, soundArray, overlap)`](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_set_sound)
- [`scribble_autotype_add_event(name, script)`](https://github.com/JujuAdams/scribble/wiki/scribble_autotype_add_event)

*Pages*

- [`scribble_page_set(element, page)`](https://github.com/JujuAdams/scribble/wiki/scribble_page_set)
- [`scribble_page_get(element)`](https://github.com/JujuAdams/scribble/wiki/scribble_page_get)
- [`scribble_page_count(element)`](https://github.com/JujuAdams/scribble/wiki/scribble_page_count)
- [`scribble_page_on_last(element)`](https://github.com/JujuAdams/scribble/wiki/scribble_page_on_last)

*Advanced Things For Serious People*

- [`scribble_draw_get_state()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_get_state)
- [`scribble_draw_set_state(stateArray)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_state)
- [`scribble_draw_set_cache_group(cacheGroup, allowDraw, freeze)`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_cache_group)
- [`scribble_cache_group_flush(cacheGroup)`](https://github.com/JujuAdams/scribble/wiki/scribble_cache_group_flush)
- [`scribble_set_glyph_property(fontName, character, property, value, [relative])`](https://github.com/JujuAdams/scribble/wiki/scribble_set_glyph_property)
- [`scribble_get_glyph_property(fontName, character, property)`](https://github.com/JujuAdams/scribble/wiki/scribble_get_glyph_property)
- [`scribble_add_shader_effect(name, index)`](https://github.com/JujuAdams/scribble/wiki/scribble_add_shader_effect)