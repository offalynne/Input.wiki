### `input_check(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is currently activate

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_check_press(verb, [playerIndex], [bufferDuration])`
### `input_check_p(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is newly activated this frame

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_check_release(verb, [playerIndex], [bufferDuration])`
### `input_check_r(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is newly deactivated this frame

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_value(verb, [playerIndex])`

*Returns:* Real, the analogue value of the input (after calculating the threshold)

|Name              |Datatype|Purpose                                             |
|------------------|--------|----------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to check                                       |
|`[playerIndex]`   |integer |Player to target. If not specified, player 0 is used|

For on/off inputs, this function will return `0.0` or `1.0`.

&nbsp;

&nbsp;

### `input_is_analogue(verb, [playerIndex])`

*Returns:* Boolean, if the verb was last triggered by an analogue input (a gamepad axis)

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](Verbs-and-Alternate-Bindings)|[Verb](Verbs-and-Alternate-Bindings) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|