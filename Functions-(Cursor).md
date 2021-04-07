### `input_check(verb, [playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb is currently activate

|Name              |Datatype                                  |Purpose                                                                                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)              |
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                         |
|`[bufferDuration]`|frames/milliseconds                       |Input buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs are currently active for the player.

&nbsp;

&nbsp;

### `input_check_pressed(verb, [playerIndex], [bufferDuration])`
### `input_check_p(verb, [playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb is newly activated this frame

|Name              |Datatype                                  |Purpose                                                                                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)              |
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                         |
|`[bufferDuration]`|frames/milliseconds                       |Input buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs are newly activated this frame for the player.

&nbsp;

&nbsp;

### `input_check_released(verb, [playerIndex], [bufferDuration])`
### `input_check_r(verb, [playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb is newly deactivated this frame

|Name              |Datatype                                  |Purpose                                                                                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)              |
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                         |
|`[bufferDuration]`|frames/milliseconds                       |Input buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs are newly deactivated this frame for the player.

&nbsp;

&nbsp;

### `input_check_double(verb, [playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb is currently activate

|Name              |Datatype                                  |Purpose                                                                                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)              |
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                         |
|`[bufferDuration]`|frames/milliseconds                       |Input buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs are currently active for the player. The maximum delay between button presses to activate this function is given by [`INPUT_DOUBLE_DELAY`](Functions-(System)#__input_config).

&nbsp;

&nbsp;

### `input_check_double_pressed(verb, [playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb is newly activated this frame

|Name              |Datatype                                  |Purpose                                                                                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)              |
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                         |
|`[bufferDuration]`|frames/milliseconds                       |Input buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs are newly activated this frame for the player. The maximum delay between button presses to activate this function is given by [`INPUT_DOUBLE_DELAY`](Functions-(System)#__input_config).

&nbsp;

&nbsp;

### `input_check_double_released(verb, [playerIndex], [bufferDuration])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb is newly deactivated this frame

|Name              |Datatype                                  |Purpose                                                                                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)              |
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                         |
|`[bufferDuration]`|frames/milliseconds                       |Input buffering duration, the units of which are determined by [`INPUT_TIMER_MILLISECONDS`](Functions-(System)#__input_config)|

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs are newly deactivated this frame for the player. The maximum delay between button presses to activate this function is given by [`INPUT_DOUBLE_DELAY`](Functions-(System)#__input_config).

&nbsp;

&nbsp;

### `input_value(verb, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real, the analogue value of the input (after calculating the threshold)

|Name              |Datatype                                  |Purpose                                                                                                        |
|------------------|------------------------------------------|---------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)|
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                           |

For on/off inputs, this function will return `0.0` or `1.0`.

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return the **sum** of the verb values for the player.

&nbsp;

&nbsp;

### `input_direction(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real or `undefined` - the direction represented by the sum of the verb values, or `undefined` if none of the verbs are active

|Name           |Datatype                  |Purpose                                                     |
|---------------|--------------------------|------------------------------------------------------------|
|`verbUp`       |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim up   |
|`verbDown`     |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim down |
|`verbLeft`     |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim left |
|`verbRight`    |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim right|
|`[playerIndex]`|integer                   |Player to target. If not specified, player 0 is used        |

If the point of aim is at `0, 0` (i.e. there is no input on any of the verbs and the length of the aiming vector is 0) then this function will return `undefined`.

&nbsp;

&nbsp;

### `input_distance(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Real, the length of the vector represented by the sum of the verb values

|Name           |Datatype                  |Purpose                                                     |
|---------------|--------------------------|------------------------------------------------------------|
|`verbUp`       |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim up   |
|`verbDown`     |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim down |
|`verbLeft`     |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim left |
|`verbRight`    |[verb](Alternate-Bindings)|[Verb](Alternate-Bindings) that moves the point of aim right|
|`[playerIndex]`|integer                   |Player to target. If not specified, player 0 is used        |

&nbsp;

&nbsp;

### `input_is_analogue(verb, [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Boolean, if the verb was last triggered by an analogue input (a gamepad axis)

|Name              |Datatype                                  |Purpose                                                                                                        |
|------------------|------------------------------------------|---------------------------------------------------------------------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)/array|[Verb](Verbs-and-Alternate-Bindings) to check, or an array of [verbs](Verbs-and-Alternate-Bindings) (see below)|
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                           |

If an array of [verbs](Verbs-and-Alternate-Bindings) is provided for the `verb` parameter, this function will return `true` if **any** of the verbs was last triggered by an analogue input.

&nbsp;

&nbsp;

### `input_check_press_most_recent([array], [playerIndex])`

**This function has been deprecated and will be removed in a future release.**

*Returns:* Most recent [verb](Verbs-and-Alternate-Bindings) pressed in the specified array, or `undefined` if no verb is active

|Name              |Datatype                                  |Purpose                                                                                                                                                        |
|------------------|------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`[array]`         |[verb](Verbs-and-Alternate-Bindings) array|Array of [verbs](Verbs-and-Alternate-Bindings) to check. If keyword `all` is used, or this argument is not specified, then all verbs for the player are checked|
|`[playerIndex]`   |integer                                   |Player to target. If not specified, player 0 is used                                                                                                           |