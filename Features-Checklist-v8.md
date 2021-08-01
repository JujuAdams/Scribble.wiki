## New

- Throw error when passing a text element into `.draw()`
- Ligatures
- Glyph pair kerning
- Lobanov wrapping
- Ignore certain characters for typewriter character sounds
- Command tag macros
- Method to set event function execution scope
- Function evaluation command tag
- Variable insertion command tag
- Scale-to-box
- Improve fit-to-box
- Faster stripped-back parser
- Justified text alignment
- Word index tracking
- Typewriter bounding box getter
- Text-for-current-page getter
- ~~Drop shadow baking shader~~
- Add `fa_justify` to documentation
- Default `.template()` to execute only on change
- Dual character delay
- Bezier curve debug draw

&nbsp;

## Text Formating

- ~~Reset formatting~~
- ~~Manual page break~~
- ~~Font setting/resetting~~
- Non-breaking space tag
- ~~Named colours~~
- ~~Hexcode colours~~
- ~~Decimal colours~~
- ~~Sprite insertion (inc. image + speed control)~~
- ~~Surface insertion~~
- ~~Sound playback~~
- ~~Horizontal font alignment (inc. newlines when swapping alignment in the middle of a string)~~
- ~~Vertical font alignment~~
- ~~"Pin" horizontal alignment~~
- ~~Horizontal justification~~
- Typewriter events
- Typewriter delay, pause, delay, speed
- ~~Glyph scale and scale stacking~~
- ~~Glyph slant~~
- ~~Animated effects:~~
    - ~~Wave~~
    - ~~Shake~~
    - ~~Wobble~~
    - ~~Pulse~~
    - ~~Wheel~~
    - ~~Jitter~~
    - ~~Blink~~
    - ~~Rainbow~~
    - ~~Colour cycle~~

&nbsp;

## `scribble()` Methods

- Basics
    - ~~Starting format~~
    - ~~Starting alignment~~
    - ~~Blend~~
    - Text reveal
- Shape, Wrapping, and Positioning
    - ~~Origin-setting~~
    - ~~Transform~~ (pre + post?)
    - Wrapping inc. pagination and character wrap
    - Fit to box
    - Scale to box
    - Line height setter
    - Bezier curve
- Pages
    - Setting/getting
- Getters
    - ~~Bounding box getter~~
    - ~~Width/height getter~~
    - Is-wrapped getter
    - Line counter inc. per page
- ~~Animation~~
    - ~~All setters~~
- Cache manager
    - ~~Build inc. freeze~~
    - ~~Flush~~
- Miscellaneous
    - ~~Events getter~~
    - ~~Template execution~~
    - ~~String overwrite~~
    - ~~Fog~~
    - ~~Ignore command tags~~

&nbsp;

## `scribble_typist()`

- ~~In~~
- ~~Out inc. backwards~~
- ~~Skip~~
- ~~Position getter~~
- ~~Easing~~
- ~~State getter~~
- ~~Pause/Unpause/Getter~~
- ~~Sound playback inc. per character~~
- ~~Function execution per character~~

&nbsp;

## Fonts

- ~~Standard fonts~~
- ~~Sprite fonts inc. custom mappings~~
- MSDF fonts
    - ~~Basic rendering~~
    - ~~Border thickness and colour~~
    - ~~Drop shadow~~
    - ~~Feather size~~
- ~~Font modification~~
    - ~~Style families~~
    - ~~Font combination~~
    - ~~Font scale~~
    - ~~Glyph property setting/getting~~
    - ~~Outline baking~~

&nbsp;

## Miscellaneous

- ~~Garbage collector inc. "flush everything"~~
- Character delay
- ~~Default template definition~~

&nbsp;

## Configuration

- ~~Hash to newline conversion~~
- ~~Escaped newline conversion~~
- ~~Sprite colorization toggle~~
- ~~Sprite origin inclusion/exclusion~~
- Spritefont left alignment
- ~~Missing character stand-in~~
- ~~BGR/RGB toggle~~
- Default sprite animation speed
- ~~Default delay duration~~
- ~~Included Files subdirectory~~
- Box alignment per page/per element
- ~~Fix for time wrapping on low accuracy GPUs~~
- ~~Tick size control~~
- ~~Slant amount~~
- ~~Default unique ID~~
- ~~Verbose option~~
- ~~Bezier curve accuracy~~
- ~~Newline left space trim~~
- Fit-to-box iterations
- ~~Command tag open/close/argument symbols~~