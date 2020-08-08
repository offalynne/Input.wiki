### [System](Functions-(System))

- [`__input_config()`](Functions-(System)#__input_config)
- [`input_update()`](Functions-(System)#input_update)
- [`input_async_system_event()`](Functions-(System)#input_async_system_event)

### [Players](Functions-(Players))

- [`input_player_source_set(source, [playerIndex])`](Functions-(Players)#input_player_source_set)
- [`input_player_source_get([playerIndex])`](Functions-(Players)#input_player_source_get)
- [`input_player_gamepad_set(gamepad, [playerIndex])`](Functions-(Players)#input_player_gamepad_set)
- [`input_player_gamepad_get([playerIndex])`](Functions-(Players)#input_player_gamepad_get)
- [`input_player_connected([playerIndex])`](Functions-(Players)#input_player_connected)
- [`input_players_connected()`](Functions-(Controller-Assignment)#input_players_connected)

### [Getters](Functions-(Getters))

- [`input_check(verb, [playerIndex], [bufferDuration])`](Functions-(Getters)#input_check)
- [`input_check_press(verb, [playerIndex], [bufferDuration])`](Functions-(Getters)#input_check_press)
- [`input_check_release(verb, [playerIndex], [bufferDuration])`](Functions-(Getters)#input_check_release)
- [`input_value(verb, [playerIndex])`](Functions-(Getters)#input_value)

### [Default Bindings](Functions-(Default-Bindings))

- [`input_default_key(key, verb, [variant])`](Functions-(Default-Bindings)#input_default_key)
- [`input_default_gp_button(button, verb, [variant])`](Functions-(Default-Bindings)#input_default_gp_button)
- [`input_default_gp_axis(axis, verb, [variant])`](Functions-(Default-Bindings)#input_default_gp_axis)
- [`input_default_mouse_button(button, verb, [variant])`](Functions-(Default-Bindings)#input_default_mouse_button)
- [`input_default_mouse_wheel_up(verb, [variant])`](Functions-(Default-Bindings)#input_default_mouse_wheel_up)
- [`input_default_mouse_wheel_down(verb, [variant])`](Functions-(Default-Bindings)#input_default_mouse_wheel_down)

### [Binding Management](Functions-(Binding-Management))

- [`input_binding_get(verb, [playerIndex], [variant], [source])`](Functions-(Binding-Management)#input_binding_get)
- [`input_bindings_reset([playerIndex], [source])`](Functions-(Binding-Management)#input_bindings_reset)
- [`input_bindings_write(pretty, [playerIndex])`](Functions-(Binding-Management)#input_bindings_write)
- [`input_bindings_read(string, [playerIndex])`](Functions-(Binding-Management)#input_bindings_read)
- [`input_bindings_copy(sourcePlayerIndex, destinationPlayerIndex)`](Functions-(Binding-Management)#input_bindings_copy)

### [Rebinding](Functions-(Rebinding))

- [`input_rebind_start(verb, [playerIndex], [variant])`](Functions-(Rebinding)#input_rebind_start)
- [`input_rebind_result()`](Functions-(Rebinding)#input_rebind_result)
- [`input_rebind_end()`](Functions-(Rebinding)#input_rebind_end)

### [Controller Assignment](Functions-(Controller-Assignment))

- [`input_assignment_start(joinVerb, leaveVerb, maxPlayers)`](Functions-(Controller-Assignment)#input_assignment_start)
- [`input_assignment_result()`](Functions-(Controller-Assignment)#input_assignment_result)
- [`input_assignment_end()`](Functions-(Controller-Assignment)#input_assignment_end)

### [Cursor](Functions-(Cursor))

- [`input_cursor_4dir(verbUp, verbDown, verbLeft, verbRight)`](Functions-(Cursor)#input_cursor_4dir)
- [`input_cursor_axis(axisX, axisY, [playerIndex], [variant])`](Functions-(Cursor)#input_cursor_axis)
- [`input_cursor_move(targetX, targetY, [maxDistance], [playerIndex])`](Functions-(Cursor)#input_cursor_move)
- [`input_cursor_limit_box(left, top, right, bottom, [playerIndex])`](Functions-(Cursor)#input_cursor_limit_box)
- [`input_cursor_limit_circle(centreX, centreY, radius, [playerIndex])`](Functions-(Cursor)#input_cursor_limit_circle)
- [`input_cursor_x([playerIndex])`](Functions-(Cursor)#input_cursor_x)
- [`input_cursor_y([playerIndex])`](Functions-(Cursor)#input_cursor_y)

### [Other](Functions-(Other))

- [`input_axis_threshold_set(axis, min, max, [playerIndex])`](Functions-(Other)#input_axis_threshold_set)
- [`input_axis_threshold_get(axis, [playerIndex])`](Functions-(Other)#input_axis_threshold_get)
- [`input_consume(verb, [playerIndex])`](Functions-(Other)#input_consume)
- [`input_hotswap(playerIndex)`](Functions-(Other)#input_hotswap)
- [`input_key_to_name(key)`](Functions-(Other)#input_key_to_name)