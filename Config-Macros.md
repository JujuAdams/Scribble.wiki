```
#macro SCRIBBLE_HASH_NEWLINE        true   //Replaces hashes (#) with newlines (ASCII chr10) to emulate GMS1's newline behaviour
#macro SCRIBBLE_COLOURISE_SPRITES   true   //Whether to apply the text colour to non-animated sprites (animated sprites are always blended white)
#macro SCRIBBLE_VERBOSE             false  //Enables verbose console output to aid with debugging
#macro SCRIBBLE_ADD_SPRITE_ORIGINS  false  //Whether to use sprite origins. Setting this to <false> will vertically centre sprites on the line of text

//Starting format
#macro SCRIBBLE_DEFAULT_TEXT_COLOUR   c_white  //The default (vertex) colour of text.
#macro SCRIBBLE_DEFAULT_HALIGN        fa_left
#macro SCRIBBLE_DEFAULT_SPRITE_SPEED  0.1      //The default animation speed for sprites inserted into text.

//Box alignment
#macro SCRIBBLE_DEFAULT_BOX_HALIGN  fa_left    //The default alignment of the textbox. fa_left places the left-hand side of the box at the draw coordinate when using scribble_draw().
#macro SCRIBBLE_DEFAULT_BOX_VALIGN  fa_top     //The default alignment of the textbox. fa_top places the top of the box at the draw coordinate when using scribble_draw().

//Text wrapping
#macro SCRIBBLE_DEFAULT_LINE_MIN_HEIGHT  -1    //The default minimum height of each line of text. Set to a negative value to use the height of a space character of the default font.
#macro SCRIBBLE_DEFAULT_MAX_WIDTH        -1    //The default maximum horizontal size of the textbox. Set to a negative value for no limit.
#macro SCRIBBLE_DEFAULT_MAX_HEIGHT       -1    //The default maximum vertical size of the textbox. Set to a negative value for no limit.

//Transform
#macro SCRIBBLE_DEFAULT_XSCALE  1              //The default x-scale of the textbox.
#macro SCRIBBLE_DEFAULT_YSCALE  1              //The default y-scale of the textbox.
#macro SCRIBBLE_DEFAULT_ANGLE   0              //The default rotation of the textbox.

//Colour blending
#macro SCRIBBLE_DEFAULT_BLEND_COLOUR  c_white  //The default blend colour.
#macro SCRIBBLE_DEFAULT_BLEND_ALPHA   1.0      //The default alpha.
```