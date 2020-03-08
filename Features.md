Scribble is a comprehensive text rendering library designed to replace GameMaker's native [`draw_text()` functions](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/text/). Scribble improves upon GameMaker's text rendering and has a lot of very useful features:
- In-line Text Formatting & Sprite Insertion
- Text Wrapping & Pages (including CJK-compatible wrapping)
- Typewriter & Script Execution (per-character and per-line)
- High Performance: Vertex Buffers & Caching

Scribble is supported for all GameMaker export modules, including consoles, with the exception that **HTML5 is not supported** due to [bugs in GameMaker's JavaScript runner](https://github.com/JujuAdams/scribble/issues/18).

Scroll down to read more about each feature.

&nbsp;

**In-line Text Formatting & Sprite Insertion**

One of the biggest problems with GameMaker's native [`draw_text()` function](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/text/) is the clumsy and limited text formatting options. Draw state can only ever be applied to entire strings and splitting strings up to apply certain effects to specific parts is tedious and, more importantly, hard to do efficiently.

Scribble offers flexible in-line formatting. Using a BBCode-like syntax for its in-line formatting, Scribble allows you to change colour, alignment, and font easily. In addition to in-line formatting, Scribble also has selection of GameMaker-like [drawing options](https://github.com/JujuAdams/scribble/wiki/Drawing-Options) that affect the entire textbox.

Sometimes instead of using words to describe something using an in-line sprite does the job much more clearly. Scribble lets you insert sprites into the middle of strings with a single formatting tag: you just type the name of the sprite enclosed with brackets e.g. `[sprCoin]`. The relevant sprite will be drawn right there in the text and even animates automatically. I've seen this used as a way to handle button prompts on console, for emojis, and to indicate resources e.g. for a strategy game.

You can read more about [text formatting here](https://github.com/JujuAdams/scribble/wiki/Text-Formatting).

&nbsp;

**Text Wrapping & Pages**

Text wrapping is a standard feature for lots of text renders, and Scribble is no different. The [`scribble_draw_set_wrap()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_wrap) function allows you to set the maximum width and height of your textbox. If Scribble sees that your text is going off the end of a line, it'll simply wrap around the text to the next line down.

East Asian languages (Chinese, Japanese, Korean etc.) sometimes use different text wrapping rules to Latin and Cyrillic languages. Scribble supports this too - just set the `characterWrap` argument to `true` when using [`scribble_draw_set_wrap()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_wrap) to allow Scribble to wrap text per character rather than per word.

Scribble also features automatic page breaks as well as automatic line breaks. Page breaks are useful for lots of situations - when dealing with localised text where you don't know how many extra words will be needed, textboxes that might not always be the same size due to different device sizes, simplifying your writing process to totally remove needing to check where to split up text to fit into textboxes.

Pages can be created two ways. Most people will want to let Scribble handle page breaks automatically: [`scribble_draw_set_wrap()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_wrap) has an optional `maxBoxHeight` argument. Any text that would be drawn outside the textbox is instead pushed onto a new page. For those looking for a little more control, the text formatting command `[/page]` can be used to manually create a new page. Manual page breaks with `[/page]` are useful when localising to help language feel more natural.

&nbsp;

**Typewriter a.k.a _Autotype_**

&nbsp;

**High Performance: Vertex Buffers & Caching**

At its core, Scribble uses cached vertex buffers to render text for high performance across all platforms.