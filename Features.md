Scribble is a comprehensive text rendering library designed to replace GameMaker's native [`draw_text()` functions](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/drawing/text/).

Scribble features:
- In-line Text Formatting
- Text Wrapping (including CJK-compatible wrapping)
- Animated Effects
- Typewriter (both per-character and per-line)
- Pages
- High Performance: Vertex Buffers & Caching
- Glyph & Shader Customisation

Scribble has been tested on the following export targets:
- Windows 10
- MacOS
- Ubuntu Linux
- Nintendo Switch
- PlayStation 4
- Xbox One
- iOS
- Android

Please note that Scribble is *not supported on HTML5*. Despite my best efforts, I've not been able to work around HTML5 bug in GameMaker.

&nbsp;

### In-line Text Formatting

&nbsp;

### Text Wrapping

&nbsp;

### Animated Effects

&nbsp;

### Typewriter a.k.a _Autotype_

&nbsp;

### Pages

A lot of the time when dealing with text-heavy games you end up spending your time doing things that the game should be doing for you. Scribble has always supported text wrapping to avoid having to manually insert [line breaks](https://en.wikipedia.org/wiki/Line_wrap_and_word_wrap), but this new update introduces automatic page breaks as well.

Automatic page breaks are useful for lots of situations - when dealing with localised text where you don't know how many extra words will be needed, textboxes that might not always be the same size due to different device sizes, simplifying your writing process to totally remove needing to check where to split up text to fit into textboxes.

Scribble offers a few new functions to display pages. Firstly, you can set the current page for your text element with [`scribble_page_set()`](https://github.com/JujuAdams/scribble/wiki/scribble_page_set) and you can get the current page with [`scribble_page_get()`](https://github.com/JujuAdams/scribble/wiki/scribble_page_get). You can get the total number of pages for a text element using [`scribble_page_count()`](https://github.com/JujuAdams/scribble/wiki/scribble_page_count). Additionally, [`scribble_page_on_last()`](https://github.com/JujuAdams/scribble/wiki/scribble_page_on_last) has been added to make it easier to detect when you're on the last page.

Pages can be created two ways. Most people will want to let Scribble handle page breaks automatically: [`scribble_draw_set_wrap()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_wrap) now has a `maxLineHeight` optional argument. This is used to specify the maximum height of the textbox. Any text that would be drawn outside the textbox is instead pushed onto a new page. For those looking for a little more control, the text formatting command `[/page]` can be used to manually create a new page. Manual page breaks with `[/page]` are useful when localising to help language feel more natural.

&nbsp;

### High Performance: Vertex Buffers & Caching

&nbsp;

### Glyph & Shader Customisation