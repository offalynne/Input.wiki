### `input_cursor_verbs(verbUp, verbDown, verbLeft, verbRight, speed)`

**This function has been deprecated and will be removed in a future release.**

*Returns:* N/A (`undefined`)

|Name       |Datatype                  |Purpose                                               |
|-----------|--------------------------|------------------------------------------------------|
|`verbUp`   |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor up   |
|`verbDown` |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor down |
|`verbLeft` |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor left |
|`verbRight`|[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor right|
|`speed`    |real                      |Speed of cursor movement                              |

&nbsp;

&nbsp;

### `input_cursor_move(targetX, targetY, [maxSpeed], [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`targetX`      |real    |Target x position for the cursor                    |
|`targetY`      |real    |Target y position for the cursor                    |
|`[maxDistance]`|real    |Maximum distance to move towards the given target. If not specified, the cursor will jump to the target position instantly|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

If a cursor is following a camera (by using [`input_cursor_follow_camera()`](Functions-(Cursor)#input_cursor_follow_cameracamera-playerindex)) then `targetX` and `targetY` are relative to the camera.

&nbsp;

&nbsp;

### `input_cursor_limit_box(left, top, right, bottom, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`left`         |real    |Left-hand limit of the cursor                       |
|`top`          |real    |Top limit of the cursor                             |
|`right`        |real    |Right-hand limit of the cursor                      |
|`bottom`       |real    |Bottom limit of the cursor                          |
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

If a cursor is following a camera (by using [`input_cursor_follow_camera()`](Functions-(Cursor)#input_cursor_follow_cameracamera-playerindex)) then the boundary is relative to the camera.

&nbsp;

&nbsp;

### `input_cursor_limit_circle(centreX, centreY, radius, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                                         |
|---------------|--------|----------------------------------------------------------------|
|`centreX`      |real    |x-position of the centre of the circular boundary for the cursor|
|`centreY`      |real    |y-position of the centre of the circular boundary for the cursor|
|`radius`       |real    |Radius of the cursor's circular boundary                        |
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used            |

If a cursor is following a camera (by using [`input_cursor_follow_camera()`](Functions-(Cursor)#input_cursor_follow_cameracamera-playerindex)) then the boundary is relative to the camera.

&nbsp;

&nbsp;

### `input_cursor_follow_camera(camera, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`camera`       |integer |[GameMaker camera](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/cameras%20and%20display/cameras/index.html) to target|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

Use a negative value or `undefined` to un-follow a camera.

&nbsp;

&nbsp;

### `input_cursor_x([playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real, the x-position of the cursor for the given player

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_cursor_y([playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real, the y-position of the cursor for the given player

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_cursor_prev_x([playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real, the x-position of the cursor for the given player for the previous frame

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_cursor_prev_y([playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real, the y-position of the cursor for the given player for the previous frame

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_cursor_moved([playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, whether the cursor has been moved within the given buffer duration

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If no value is provided for `bufferDuration` then this function will return if the cursor has been moved over the last frame.