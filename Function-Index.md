### [System](Functions-(System))

- [`__input_config()`](Functions-(System)#__input_config)
- [`input_update()`](Functions-(System)#input_update)
- [`input_async_system_event()`](Functions-(System)#input_async_system_event)

### [Players](Functions-(Players))

- [`input_player_source_set(source, [playerIndex])`](Functions-(Players)#input_player_source_set)
- [`input_player_source_get([playerIndex])`](Functions-(Players)#input_player_source_get)
- [`input_player_gamepad_set(gamepad, [playerIndex])`](Functions-(Players)#input_player_gamepad_set)
- [`input_player_gamepad_get([playerIndex])`](Functions-(Players)#input_player_gamepad_get)

### [Getters](Functions-(Getters))

- [`input_check(verb, [playerIndex], [bufferDuration])`](Functions-(Getters)#input_check)
- [`input_check_press(verb, [playerIndex], [bufferDuration])`](Functions-(Getters)#input_check_press)
- [`input_check_release(verb, [playerIndex], [bufferDuration])`](Functions-(Getters)#input_check_release)
- [`input_value(verb, [playerIndex])`](Functions-(Getters)#input_value)

### [Bindings](Functions-(Bindings))

- [`input_default_key(key, verb, [variant])`](input_default_key)
- [`input_default_gp_button(button, verb, [variant])`](input_default_gp_button)
- [`input_default_gp_axis(axis, verb, [variant])`](input_default_gp_axis)
- [`input_default_mouse_button(button, verb, [variant])`](input_default_mouse_button)
- [`input_default_mouse_wheel_up(verb, [variant])`](input_default_mouse_wheel_up)
- [`input_default_mouse_wheel_down(verb, [variant])`](input_default_mouse_wheel_down)

### [Binding Management](Functions-(Binding-Management))

- [`input_binding_get(source, verb, [playerIndex], [variant])`](input_binding_get)
- [`input_binding_reset(source, verb, [playerIndex], [variant])`](input_binding_reset)
- [`input_bindings_write(pretty, [playerIndex])`](input_bindings_write)
- [`input_bindings_read(string, [playerIndex])`](input_bindings_read)
- [`input_bindings_copy(sourcePlayerIndex, destinationPlayerIndex)`](input_bindings_copy)
- [`input_bindings_reset([playerIndex])`](input_bindings_reset)

### [Rebinding](Functions-(Rebinding))

- [`input_rebind_start(verb, [playerIndex], [variant])`](input_rebind_start)
- [`input_rebind_end()`](input_rebind_end)
- [`input_rebind_is_started()`](input_rebind_is_started)

### [Controller Assignment](Functions-(Controller-Assignment))

- [`input_assignment_start(joinVerb, leaveVerb, maxPlayers)`](input_assignment_start)
- [`input_assignment_end()`](input_assignment_end)
- [`input_assignment_is_aborted()`](input_assignment_is_aborted)

### [Cursor](Functions-(Cursor))

- [`input_cursor_4dir(verbUp, verbDown, verbLeft, verbRight, [playerIndex])`](input_cursor_4dir)
- [`input_cursor_axis(axisX, axisY, [playerIndex])`](input_cursor_axis)
- [`input_cursor_move(x, y, [maxSpeed], [playerIndex])`](input_cursor_move)
- [`input_cursor_limit_box(left, top, right, bottom, [playerIndex])`](input_cursor_limit_box)
- [`input_cursor_limit_circle(x, y, radius, [playerIndex])`](input_cursor_limit_circle)
- [`input_cursor_x([playerIndex])`](input_cursor_x)
- [`input_cursor_y([playerIndex])`](input_cursor_y)

### [Other](Functions-(Other))

- [`input_axis_threshold(axis, min, max, [playerIndex])`](input_axis_threshold)
- [`input_consume(verb, [playerIndex])`](input_consume)
- [`input_hotswap_start(playerIndex)`](input_hotswap_start)
- [`input_hotswap_end()`](input_hotswap_end)
- [`input_key_to_name(key)`](input_key_to_name)
- [`input_name_to_key(key)`](input_name_to_key)