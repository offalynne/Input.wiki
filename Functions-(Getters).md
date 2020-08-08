### `input_check(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is currently being activated

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |string/numeric     |Verb to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_check_press(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is newly activated this frame

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |string/numeric     |Verb to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_check_release(verb, [playerIndex], [bufferDuration])`

*Returns:* Boolean, if the verb is newly deactivated this frame

|Name              |Datatype           |Purpose                                             |
|------------------|-------------------|----------------------------------------------------|
|`verb`            |string/numeric     |Verb to check                                       |
|`[playerIndex]`   |integer            |Player to target. If not specified, player 0 is used|
|`[bufferDuration]`|frames/milliseconds|Input buffering duration, the units of which are determined by [`INPUT_BUFFERED_REALTIME`](Functions-(System)#__input_config)|

&nbsp;

&nbsp;

### `input_value(verb, [playerIndex])`