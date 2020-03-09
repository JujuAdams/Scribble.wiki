`scribble_draw_set_cache_group(cacheGroup, allowDraw, freeze)`

**Returns:** N/A (`0`)

|Argument|Name        |Purpose                                                               |
|--------|------------|----------------------------------------------------------------------|
|0       |`cacheGroup`|Directory to look in (relative to GameMaker's file sandbox) for font .yy files  |
|1       |`allowDraw` |Name of the default Scribble font to use, as a string             |
|2       |`freeze`    |Whether or not to automatically find normal font .yy files in the font directory.|

```
Sets Scribble's current cache group

@param cacheGroup   The cache group that stores the Scribble data. If this argument is <undefined>, the default cache group will be used instead.
@param allowDraw    Whether to draw the text. Defaults to <true>. Set this optional arugment to <false> to pre-cache text.
@param freeze       Whether to freeze the vertex buffers or not. Substantially increase up-front caching cost but makes drawing faster
```

Scribble uses cache groups to help manage memory. Scribble text that has been added to a cache group will be automatically destroyed if one of two things happens:
1.`scribble_cache_group_flush()` has been called targetting the text's cache group
2. The text has not been drawn for a period of time (`SCRIBBLE_CACHE_TIMEOUT` milliseconds)

By default, all Scribble data is put into the same cache group, defined by the macro `SCRIBBLE_DEFAULT_CACHE_GROUP`. Using `scribble_draw_set_cache_group`, you can specify a different cache group to manage memory more easily (e.g. one cache group for dialogue, another for an inventory screen).

Setting the macro `SCRIBBLE_CACHE_TIMEOUT` to `0` stops text from being flushed if it hasn't been drawn for a while; instead, you'll need to manually call `scribble_cache_group_flush()`, targetting the relevant cache group.

If you're manually creating text elements by calling `scribble_draw()` directly, you can choose to opt out of using the cache. By setting the "cacheGroup" argument to <undefined>, Scribble will skip adding the data to the cache. However, this means that the data you create *will not be automatically destroyed*. To free memory you will have to call `scribble_cache_group_flush()` manually, using the Scribble text element as the argument.

To track how many text element exist at any one time, call `ds_map_size(global.scribble_alive)`.