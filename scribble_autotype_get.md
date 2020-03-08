```
Returns: The text element's autotype state (see below)
@param textElement   A text element returned by scribble_draw()

The autotype state is a real value as follows:
    state < 0   Autotype not set
    state = 0   Not yet faded in, invisible
0 < state < 1   Fading in
    state = 1   Fully visible
1 < state < 2   Fading out
    state = 2   Fully faded out, invisible
```