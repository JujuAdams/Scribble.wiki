`scribble_draw_set_animation(...)`

**Returns:** N/A (`0`)

|Argument|Name    |Purpose                           |
|--------|--------|----------------------------------|
|[0] |`waveSize`       |The maximum pixel offset of the [wave] effect.                                                                                |
|[1] |`waveFrequency`  |The frequency of the [wave] effect. Larger values will create more horizontally frequent "humps" in the text.                 |
|[2] |`waveSpeed`      |The speed of the [wave] effect.                                                                                               |
|[3] |`shakeSize`      |The maximum pixel offset of the [shake] effect.                                                                               |
|[4] |`shakeSpeed`     |The speed of the [shake] effect. Increase to make shaking faster.                                                             |
|[5] |`rainbowWeight`  |The blend weight of the [rainbow] effect. A value of 0 will not apply the effect, a value of 1 will blend with 100% weighting.|
|[6] |`rainbowSpeed`   |Cycling speed of the [rainbow] effect. Increase to make colour scrolling faster.                                              |
|[7] |`wobbleAngle`    |                                                                                                                              |
|[8] |`wobbleFrequency`|                                                                                                                              |
|[9] |`pulseScale`     |                                                                                                                              |
|[10]|`pulseSpeed`     |                                                                                                                              |

_This script sets Scribble's draw state. All text drawn with [`scribble_draw()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw) will use these settings until they're overwritten, either by calling this script again or by calling [`scribble_draw_reset()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_reset) or [`scribble_draw_set_state()`](https://github.com/JujuAdams/scribble/wiki/scribble_draw_set_state)._