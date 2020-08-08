### `input_cursor_4dir(verbUp, verbDown, verbLeft, verbRight)`

*Returns:* N/A (`undefined`)

|Name       |Datatype                  |Purpose                                               |
|-----------|--------------------------|------------------------------------------------------|
|`verbUp`   |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor up   |
|`verbDown` |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor down |
|`verbLeft` |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor left |
|`verbRight`|[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor right|

&nbsp;

&nbsp;

### `input_cursor_axis(axisX, axisY, [playerIndex], [variant])`

*Returns:* N/A (`undefined`)

|Name           |Datatype                     |Purpose                                                                     |
|---------------|-----------------------------|----------------------------------------------------------------------------|
|`axisX`        |integer                      |[Gamepad axis](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html) that controls x-axis movement of the cursor|
|`axisY`        |integer                      |[Gamepad axis](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html) that controls y-axis movement of the cursor|
|`[playerIndex]`|integer                      |Player to target. If not specified, player 0 is used                        |
|`[variant]`    |[variant](Verbs-and-Variants)|[Variant](Verbs-and-Variants) to set. If not specified, variant `"default"` is used|

&nbsp;

&nbsp;

### `input_cursor_move(targetX, targetY, [maxSpeed], [playerIndex])`

*Returns:* N/A (`undefined`)

|Name           |Datatype|Purpose                                             |
|---------------|--------|----------------------------------------------------|
|`targetX`      |real    |Target x position for the cursor                    |
|`targetY`      |real    |Target y position for the cursor                    |
|`[maxDistance]`|real    |Maximum distance to move towards the given target   |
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

### `input_cursor_limit_circle(x, y, radius, [playerIndex])`
### `input_cursor_x([playerIndex])`
### `input_cursor_y([playerIndex])`