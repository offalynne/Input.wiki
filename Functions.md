```GML
#macro INPUT_MAX_PLAYERS  4

#macro INPUT_DEFAULT_MIN_THRESHOLD  0.3
#macro INPUT_DEFAULT_MAX_THRESHOLD  1.0

#macro INPUT_BINDINGS_PER_GAMEPAD_TYPE  false

#macro INPUT_BUFFERED_REALTIME  false  //Set to <true> to use milliseconds instead
                                       //of frames for input_check_*() functions

//Source constants
#macro INPUT_DISCONNECTED        0
#macro INPUT_KEYBOARD            1
#macro INPUT_MOUSE               2
#macro INPUT_KEYBOARD_AND_MOUSE  3
#macro INPUT_GAMEPAD             4
```

<details><summary>Classes</summary>

[`input_update()`](input_update)

Text

Text

</details>

*System*

- [`input_update()`](https://github.com/JujuAdams/input3/wiki/input_update)
- [`input_async_system_event()`](https://github.com/JujuAdams/input3/wiki/input_async_system_event)

*Player Setup*

- [`input_player_source_set(source, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/player_source_set)
- [`input_player_source_get([playerIndex])`](https://github.com/JujuAdams/input3/wiki/player_source_get)
- [`input_player_gamepad_set(gamepad, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/player_gamepad_set)
- [`input_player_gamepad_get([playerIndex])`](https://github.com/JujuAdams/input3/wiki/player_gamepad_get)

*Getters*

- [`input_check(verb, [playerIndex], [bufferDuration])`](https://github.com/JujuAdams/input3/wiki/input_check)
- [`input_check_press(verb, [playerIndex], [bufferDuration])`](https://github.com/JujuAdams/input3/wiki/input_check_press)
- [`input_check_release(verb, [playerIndex], [bufferDuration])`](https://github.com/JujuAdams/input3/wiki/input_check_release)
- [`input_value(verb, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_value)

*Bindings*

- [`input_default_key(key, verb, [variant])`](https://github.com/JujuAdams/input3/wiki/input_default_key)
- [`input_default_button(button, verb, [variant])`](https://github.com/JujuAdams/input3/wiki/input_default_button)
- [`input_default_axis(axis, verb, [variant])`](https://github.com/JujuAdams/input3/wiki/input_default_axis)
- [`input_default_mouse_button(button, verb, [variant])`](https://github.com/JujuAdams/input3/wiki/input_default_mouse_button)
- [`input_default_mouse_wheel_up(verb, [variant])`](https://github.com/JujuAdams/input3/wiki/input_default_mouse_wheel_up)
- [`input_default_mouse_wheel_down(verb, [variant])`](https://github.com/JujuAdams/input3/wiki/input_default_mouse_wheel_down)

*Binding Management*

- [`input_binding_get(source, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_get)
- [`input_binding_reset(source, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_binding_clear)
- [`input_bindings_write(pretty, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_bindings_write)
- [`input_bindings_read(string, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_bindings_read)
- [`input_bindings_copy(sourcePlayerIndex, destinationPlayerIndex)`](https://github.com/JujuAdams/input3/wiki/input_bindings_copy)
- [`input_bindings_reset([playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_bindings_reset)

*Rebinding*

- [`input_rebind_start(verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_rebind_start)
- [`input_rebind_end()`](https://github.com/JujuAdams/input3/wiki/input_assignment_end)
- [`input_rebind_is_started()`](https://github.com/JujuAdams/input3/wiki/input_rebind_is_started)

*Cursor*

- [`input_cursor_4dir(verbUp, verbDown, verbLeft, verbRight, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_boolean)
- [`input_cursor_axis(axisX, axisY, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_axis)
- [`input_cursor_move(x, y, [maxSpeed], [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_move)
- [`input_cursor_limit_box(left, top, right, bottom, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_limit_box)
- [`input_cursor_limit_circle(x, y, radius, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_limit_circle)
- [`input_cursor_x([playerIndex])`](https://github.com/JujuAdams/input3/wiki/cursor_x)
- [`input_cursor_y([playerIndex])`](https://github.com/JujuAdams/input3/wiki/cursor_y)

*Other*

- [`input_axis_threshold(axis, min, max, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_axis_threshold)
- [`input_consume(verb, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_consume)
- [`input_hotswap_start(playerIndex)`](https://github.com/JujuAdams/input3/wiki/input_hotswap_start)
- [`input_hotswap_end()`](https://github.com/JujuAdams/input3/wiki/input_hotswap_end)
- [`input_assignment_start(joinVerb, leaveVerb, maxPlayers)`](https://github.com/JujuAdams/input3/wiki/input_assignment_start)
- [`input_assignment_end()`](https://github.com/JujuAdams/input3/wiki/input_assignment_end)
- [`input_assignment_is_aborted()`](https://github.com/JujuAdams/input3/wiki/input_assignment_is_aborted)
- [`input_key_to_name(key)`](https://github.com/JujuAdams/input3/wiki/input_key_to_name)
- [`input_name_to_key(key)`](https://github.com/JujuAdams/input3/wiki/input_name_to_key)