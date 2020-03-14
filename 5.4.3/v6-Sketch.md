**You found the secret v6 planning page :O**

&nbsp;

### Core Scripts

*Initialisation*

- __scribble_config()
- scribble_init(fontDirectory, defaultFont, autoScan)
- **scribble_add_font(fontName, [yyPath], [pngPath])**
- scribble_add_spritefont(fontName, mapString, separation, [spaceWidth])
- **+ scribble_add_outline_font(newName, sourceFontName, outlineSize, [padding], [textureSize])**
- scribble_add_color(name, color, [colorIsGameMakerBGR])

*Drawing*

- scribble_draw(x, y, content)
- **+ scribble_cache(string, [cacheGroup], [freeze])**
- **scribble_get_bbox(x, y, content, [leftPad], [topPad], [rightPad], [bottomPad])**
- **- ~~scribble_get_quad(...)~~**   moved to _Advanced Things For Serious People_
- **+ scribble_state_reset()**
- **+ scribble_state_copy()**
- **+ scribble_state_replace(stateStruct)**

~~*Drawing Options* a.k.a. "Draw State"~~

- **- ~~scribble_draw_set_box_align(boxHAlign, boxVAlign)~~**
- **- ~~scribble_draw_set_wrap(minLineHeight, maxBoxWidth, [maxBoxHeight], [characterWrap])~~**
- **- ~~scribble_draw_set_transform(xscale, yscale, angle)~~**
- **- ~~scribble_draw_set_blend(colour, alpha)~~**
- **- ~~scribble_draw_set_animation(...)~~**
- **- ~~scribble_draw_reset()~~**
- **- ~~scribble_draw_set_fade(fadeIn, position, method, smoothness)~~**

&nbsp;

### Draw State Struct

- **+ __scribble_default_state()** _for configuring the default draw state_
- **+ `global.scribble_state_struct_default`**
- **+ `global.scribble_state_struct`**
- **+ `#macro scribble_state global.scribble_state_struct`**
- **+ `global.scribble_state_struct.fallback_character = "?"`**
- **+ `#macro scribble_state_box_halign ((scribble_state).box_halign`**<br>_etc._

&nbsp;

### Extra Functionality

*Typewriter*

- **scribble_type_get(element)**
- **scribble_type_in(element, [speed], [smoothness], [perLine])**
- **scribble_type_out(element, [speed], [smoothness], [perLine])**
- **scribble_type_skip(element)**
- **scribble_type_set_sound(element, soundArray, overlap, [pitchMin], [pitchMax])**
- **scribble_type_add_event(tagName, script)**

*Pages*

- scribble_page_set(element, page)
- scribble_page_get(element)
- scribble_page_count(element)
- scribble_page_on_last(element)

*Advanced Things For Serious People*

- **- ~~scribble_draw_get_state()~~**
- **- ~~scribble_draw_set_state(stateArray)~~**
- **- ~~scribble_draw_set_cache_group(cacheGroup, allowDraw, freeze)~~**
- **- ~~scribble_cache_group_flush(cacheGroup)~~**
- **+ scribble_get_quad(x, y, content, [leftPad], [topPad], [rightPad], [bottomPad])**
- **+ scribble_whitelist_sprite(sprite)**
- **+ scribble_flush(cacheGroup)**
- **+ scribble_type_set_raw(element, position, [fadeOut], [smoothness], [perLine])**
- **+ scribble_type_get_raw(element)**
- **+ scribble_get_length(content, [lines])**
- scribble_set_glyph_property(fontName, character, property, value, [relative])
- scribble_get_glyph_property(fontName, character, property)
- **+ scribble_shader_add_uniform(uniformName, structName)**
- **scribble_shader_add_tag(tagName, index)**