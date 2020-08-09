### `input_check(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is currently being activated

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates)|[Verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_check_press(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is newly activated this frame

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates)|[Verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_check_release(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is newly deactivated this frame

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |[verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates)|[Verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates) to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_value(verb, [playerIndex])`

*Returns:* Real, the analogue value of the input (after calculating the threshold). For on/off inputs, this function will return `0.0` or `1.0`

|Name              |Datatype|Purpose                                             |
|------------------|--------|----------------------------------------------------|
|`verb`            |[verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates)|[Verb](https://github.com/JujuAdams/input3/wiki/Verbs-and-Alternates) to check                                       |
|`[playerIndex]`   |integer |Player to target. If not specified, player 0 is used|