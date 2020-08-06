```GML
#macro INPUT_DEFAULT  -1  //Special constant for use with input_bind_*()
                          //functions to set the default bindings

//Source constants
#macro INPUT_DISCONNECTED        0
#macro INPUT_KEYBOARD            1
#macro INPUT_MOUSE               2
#macro INPUT_KEYBOARD_AND_MOUSE  3
#macro INPUT_GAMEPAD             4
```

*System*

- [`input_update()`](https://github.com/JujuAdams/input3/wiki/input_update)
- [`input_async_system_event()`](https://github.com/JujuAdams/input3/wiki/input_async_system_event)

*Player Setup*

- [`input_player_source_set(source, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/player_source_set)
- [`input_player_source_get(playerIndex)`](https://github.com/JujuAdams/input3/wiki/player_source_get)
- [`input_player_gamepad_set(playerIndex, gamepad)`](https://github.com/JujuAdams/input3/wiki/player_gamepad_set)
- [`input_player_gamepad_get(playerIndex)`](https://github.com/JujuAdams/input3/wiki/player_gamepad_get)
- [`input_max_players_set(number)`](https://github.com/JujuAdams/input3/wiki/input_max_players_set)
- [`input_max_players_get()`](https://github.com/JujuAdams/input3/wiki/input_max_players_get)

*Getters*

- [`input_check(verb, [playerIndex], [bufferDuration])`](https://github.com/JujuAdams/input3/wiki/input_check)
- [`input_check_press(verb, [playerIndex], [bufferDuration])`](https://github.com/JujuAdams/input3/wiki/input_check_press)
- [`input_check_release(verb, [playerIndex], [bufferDuration])`](https://github.com/JujuAdams/input3/wiki/input_check_release)
- [`input_value(verb, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_value)
- [`input_raw(verb, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_raw)

*Bindings*

- [`input_bind_keyboard(key, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_keyboard)
- [`input_bind_gp_button(button, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_gp_button)
- [`input_bind_axis(axis, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_axis)
- [`input_bind_mouse_button(button, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_mouse_button)
- [`input_bind_mouse_wheel_up(verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_mouse_wheel_up)
- [`input_bind_mouse_wheel_down(verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_mouse_wheel_down)

*Gamepad Axes*

- [`input_axis_threshold(axis, min, max, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_axis_threshold)
- [`input_axis_direction(axisX, axisY, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_axis_direction)
- [`input_axis_distance(axisX, axisY, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_axis_distance)

*Binding Management*

- [`input_binding_get(source, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_bind_get)
- [`input_binding_reset(source, verb, [playerIndex], [variant])`](https://github.com/JujuAdams/input3/wiki/input_binding_clear)
- [`input_bindings_write(pretty, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_bindings_write)
- [`input_bindings_read(string, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_bindings_read)
- [`input_bindings_copy(sourcePlayerIndex, destinationPlayerIndex)`](https://github.com/JujuAdams/input3/wiki/input_bindings_copy)
- [`input_bindings_reset([playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_bindings_reset)

*Cursor*

- [`input_cursor_boolean(verbUp, verbDown, verbLeft, verbRight, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_boolean)
- [`input_cursor_axis(axisX, axisY, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_cursor_axis)
- [`input_cursor_set(x, y, [maxTravel])`](https://github.com/JujuAdams/input3/wiki/cursor_set)
- [`input_cursor_limit_box(left, top, right, bottom)`](https://github.com/JujuAdams/input3/wiki/input_cursor_limit_box)
- [`input_cursor_limit_circle(x, y, radius)`](https://github.com/JujuAdams/input3/wiki/input_cursor_limit_circle)
- [`input_cursor_x([playerIndex])`](https://github.com/JujuAdams/input3/wiki/cursor_x)
- [`input_cursor_y([playerIndex])`](https://github.com/JujuAdams/input3/wiki/cursor_y)

*Other*

- [`input_consume(verb, [playerIndex])`](https://github.com/JujuAdams/input3/wiki/input_consume)
- [`input_hotswap_start(playerIndex)`](https://github.com/JujuAdams/input3/wiki/input_hotswap_start)
- [`input_hotswap_end()`](https://github.com/JujuAdams/input3/wiki/input_hotswap_end)
- [`input_assignment_start(joinVerb, leaveVerb)`](https://github.com/JujuAdams/input3/wiki/input_assignment_start)
- [`input_assignment_end()`](https://github.com/JujuAdams/input3/wiki/input_assignment_end)
- [`input_assignment_is_aborted()`](https://github.com/JujuAdams/input3/wiki/input_assignment_is_aborted)