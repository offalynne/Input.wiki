### `input_cursor_verbs(verbUp, verbDown, verbLeft, verbRight)`

*Returns:* N/A (`undefined`)

|Name       |Datatype                  |Purpose                                               |
|-----------|--------------------------|------------------------------------------------------|
|`verbUp`   |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor up   |
|`verbDown` |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor down |
|`verbLeft` |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor left |
|`verbRight`|[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the cursor right|

&nbsp;

&nbsp;

### `input_cursor_move(targetX, targetY, [maxSpeed], [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`targetX`      |real    |Target x position for the cursor                    |
|`targetY`      |real    |Target y position for the cursor                    |
|`[maxDistance]`|real    |Maximum distance to move towards the given target. If not specified, the cursor will jump to the target position instantly|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_cursor_limit_box(left, top, right, bottom, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`left`         |real    |Left-hand limit of the cursor                       |
|`top`          |real    |Top limit of the cursor                             |
|`right`        |real    |Right-hand limit of the cursor                      |
|`bottom`       |real    |Bottom limit of the cursor                          |
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used|

&nbsp;

&nbsp;

### `input_cursor_limit_circle(centerX, centerY, radius, [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                                         |
|---------------|--------|----------------------------------------------------------------|
|`centerX`      |real    |x-position of the center of the circular boundary for the cursor|
|`centerY`      |real    |y-position of the center of the circular boundary for the cursor|
|`radius`       |real    |Radius of the cursor's circular boundary                        |
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used            |

&nbsp;

&nbsp;

### `input_cursor_x([playerIndex])`

*Returns:* Real, the x-position of the cursor for the given player

|Name           |Datatype|Purpose                                                         |
|---------------|--------|----------------------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used            |

&nbsp;

&nbsp;

### `input_cursor_y([playerIndex])`

*Returns:* Real, the y-position of the cursor for the given player

|Name           |Datatype|Purpose                                                         |
|---------------|--------|----------------------------------------------------------------|
|`[playerIndex]`|integer |Player to target. If not specified, player 0 is used            |