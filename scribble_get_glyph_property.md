`scribble_get_glyph_property(fontName, character, property)`

**Returns:** N/A (`0`)

|Argument|Name       |Purpose                                                                 |
|--------|-----------|------------------------------------------------------------------------|
|0       |`fontName` |Font name, as a string                                               |
|1       |`character`|Target character, as a string|
|2       |`property` |Property to return, either:<br>1. `SCRIBBLE_GLYPH_X_OFFSET`<br>`SCRIBBLE_GLYPH_Y_OFFSET`<br>`SCRIBBLE_GLYPH_SEPARATION`|

```
Returns a property value for a character in a font previously added to Scribble

@param fontName    The font name (as a string) of the font.
@param character   The character (as a string) to access.
@param property    The property to return. See below for more details.

Three properties are available:
SCRIBBLE_GLYPH_X_OFFSET:   The relative x-position to display the glyph
SCRIBBLE_GLYPH_Y_OFFSET:   The relative y-position to display the glyph
SCRIBBLE_GLYPH_SEPARATION: The effective width of the glyph
```