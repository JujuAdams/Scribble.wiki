```
Modifies a particular value for a character in a font previously added to Scribble.

Returns: The new value of the property that was modified.
@param fontName     The font name (as a string) of the font to modify.
@param character    The character (as a string) to modify.
@param property     The property to modify. See below for more details.
 @param value        The value to set.
@param [relative]   Whether to add the new value to the existing value, or to overwrite the existing value. Defaults to <false>, overwriting the existing value. Skip this argument or use <undefined> to use the default value.
```

Fonts can often be tricky to render correctly, and this script allows you to change certain properties. Properties can be adjusted at any time, but existing/cached Scribble text elements will not be updated to match new properties.

Three properties are available for getting:
1. `SCRIBBLE_GLYPH_X_OFFSET`: x coordinate offset to draw the glyph
2. `SCRIBBLE_GLYPH_Y_OFFSET`: y coordinate offset to draw the glyph
3. `SCRIBBLE_GLYPH_SEPARATION`: Effective width of the glyph, the distance between this glyph's right edge and the left edge of the next glyph. This can be a negative value!