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

|Name       |Datatype                  |Purpose                                               |
|-----------|--------------------------|------------------------------------------------------|
|`axisX`   |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor up   |
|`axisY` |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor down |
|`[playerIndex]` |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that moves the cursor left |
|`[variant]`|[variant](Verbs-and-Variants)|[Variant](Verbs-and-Variants). If not specified, variant "default" is used|

&nbsp;

&nbsp;

### `input_cursor_move(x, y, [maxSpeed], [playerIndex])`
### `input_cursor_limit_box(left, top, right, bottom, [playerIndex])`
### `input_cursor_limit_circle(x, y, radius, [playerIndex])`
### `input_cursor_x([playerIndex])`
### `input_cursor_y([playerIndex])`