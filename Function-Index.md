### [System](Functions-(System))

- [`__input_config()`](Functions-(System)#__input_config)
- [`input_tick()`](Functions-(System)#input_tick)

### [Players](Functions-(Players))

- [`input_player_source_set(source, [playerIndex])`](Functions-(Players)#input_player_source_setsource-playerindex)
- [`input_player_source_get([playerIndex])`](Functions-(Players)#input_player_source_getplayerindex)
- [`input_player_gamepad_set(gamepad, [playerIndex])`](Functions-(Players)#input_player_gamepad_setgamepad-playerindex)
- [`input_player_gamepad_get([playerIndex])`](Functions-(Players)#input_player_gamepad_getplayerindex)
- [`input_player_connected([playerIndex])`](Functions-(Players)#input_player_connectedplayerindex)
- [`input_players_connected()`](Functions-(Players)#input_players_connected)

### [Default Bindings](Functions-(Default-Bindings))

- [`input_default_key(key, verb, [alternate])`](Functions-(Default-Bindings)#input_default_keykey-verb-alternate)
- [`input_default_mouse_button(button, verb, [alternate])`](Functions-(Default-Bindings)#input_default_mouse_buttonbutton-verb-alternate)
- [`input_default_mouse_wheel_up(verb, [alternate])`](Functions-(Default-Bindings)#input_default_mouse_wheel_upverb-alternate)
- [`input_default_mouse_wheel_down(verb, [alternate])`](Functions-(Default-Bindings)#input_default_mouse_wheel_downverb-alternate)
- [`input_default_gamepad_button(button, verb, [alternate])`](Functions-(Default-Bindings)#input_default_gamepad_buttonbutton-verb-alternate)
- [`input_default_gamepad_axis(axis, negative, verb, [alternate])`](Functions-(Default-Bindings)#input_default_gamepad_axisaxis-negative-verb-alternate)
- [`input_default_gamepad_swap_ab(state)`](Functions-(Default-Bindings)#input_default_gamepad_swap_abstate)

### [Checkers](Functions-(Checkers))

- [`input_check(verb, [playerIndex], [bufferDuration])`](Functions-(Checkers)#input_checkverb-playerindex-bufferduration)
- [`input_check_pressed(verb, [playerIndex], [bufferDuration])`](Functions-(Checkers)#input_check_pressedverb-playerindex-bufferduration)
- [`input_check_released(verb, [playerIndex], [bufferDuration])`](Functions-(Checkers)#input_check_releasedverb-playerindex-bufferduration)
- [`input_check_double(verb, [playerIndex], [bufferDuration])`](Functions-(Checkers)#input_check_doubleverb-playerindex-bufferduration)
- [`input_check_double_pressed(verb, [playerIndex], [bufferDuration])`](Functions-(Checkers)#input_check_double_pressedverb-playerindex-bufferduration)
- [`input_check_double_released(verb, [playerIndex], [bufferDuration])`](Functions-(Checkers)#input_check_double_releasedverb-playerindex-bufferduration)
- [`input_value(verb, [playerIndex])`](Functions-(Checkers)#input_valueverb-playerindex)
- [`input_x(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(Checkers)#input_xverbleft-verbright-verbup-verbdown-playerindex)
- [`input_y(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(Checkers)#input_xverbleft-verbright-verbup-verbdown-playerindex)
- [`input_xy(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(Checkers)#input_yverbleft-verbright-verbup-verbdown-playerindex)
- [`input_direction(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(Checkers)#input_directionverbleft-verbright-verbup-verbdown-playerindex)
- [`input_distance(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(Checkers)#input_distanceverbleft-verbright-verbup-verbdown-playerindex)
- [`input_is_analogue(verb, [playerIndex])`](Functions-(Checkers)#input_is_analogueverb-playerindex)
- [`input_check_press_most_recent([array], [playerIndex])`](Functions-(Checkers)#input_check_press_most_recentarray-playerindex)

### [2D Checkers](Functions-(2D-Checkers))

- [`input_x(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(2D-Checkers)#input_xverbleft-verbright-verbup-verbdown-playerindex)
- [`input_y(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(2D-Checkers)#input_xverbleft-verbright-verbup-verbdown-playerindex)
- [`input_xy(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(2D-Checkers)#input_yverbleft-verbright-verbup-verbdown-playerindex)
- [`input_direction(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(2D-Checkers)#input_directionverbleft-verbright-verbup-verbdown-playerindex)
- [`input_distance(verbLeft, verbRight, verbUp, verbDown, [playerIndex])`](Functions-(2D-Checkers)#input_distanceverbleft-verbright-verbup-verbdown-playerindex)

### [Binding Management](Functions-(Binding-Management))

- [`input_value_is_binding(value)`](Functions-(Binding-Management)#input_value_is_bindingvalue)
- [`input_binding_scan_tick([source], [playerIndex])`](Functions-(Binding-Management)#input_binding_scan_ticksource-playerindex)
- [`input_binding_set(verb, binding, [playerIndex], [alternate])`](Functions-(Binding-Management)#input_binding_setverb-binding-playerindex-alternate)
- [`input_binding_set_safe(verb, binding, [playerIndex], [alternate])`](Functions-(Binding-Management)#input_binding_set_safeverb-binding-playerindex-alternate)
- [`input_binding_get(verb, [source], [playerIndex], [alternate])`](Functions-(Binding-Management)#input_binding_getverb-source-playerindex-alternate)
- [`input_binding_get_collisions(binding, [playerIndex])`](Functions-(Binding-Management)#input_binding_get_collisionsbinding-playerindex)
- [`input_binding_swap(verbA, alternateA, verbB, alternateB, [source], [playerIndex])`](Functions-(Binding-Management)#input_binding_swapverba-alternatea-verbb-alternateb-source-playerindex)
- [`input_binding_get_name(binding)`](Functions-(Binding-Management)#input_binding_get_namebinding)
- [`input_bindings_reset([source], [playerIndex])`](Functions-(Binding-Management)#input_bindings_resetsource-playerindex)
- [`input_bindings_write([playerIndex])`](Functions-(Binding-Management)#input_bindings_writeplayerindex)
- [`input_bindings_read(string, [playerIndex])`](Functions-(Binding-Management)#input_bindings_readstring-playerindex)
- [`input_bindings_copy(source, destination)`](Functions-(Binding-Management)#input_bindings_copysource-destination)

### [Source Assignment](Functions-(Source-Assignment))

- [`input_assignment_tick(minPlayers, maxPlayers, leaveVerb)`](Functions-(Source-Assignment)#input_assignment_tickminplayers-maxplayers-leaveverb)
- [`input_hotswap_tick([playerIndex])`](https://github.com/JujuAdams/input3/wiki/Functions-(Source-Assignment)#input_hotswap_tickplayerindex)
- [`input_source_get_name(source)`](https://github.com/JujuAdams/input3/wiki/Functions-(Source-Assignment)#input_source_get_namesource)

### [Cursor](Functions-(Cursor))

- [`input_cursor_verbs(verbUp, verbDown, verbLeft, verbRight, speed)`](Functions-(Cursor)#input_cursor_verbsverbup-verbdown-verbleft-verbright-speed)
- [`input_cursor_move(targetX, targetY, [maxDistance], [playerIndex])`](Functions-(Cursor)#input_cursor_movetargetx-targety-maxspeed-playerindex)
- [`input_cursor_limit_box(left, top, right, bottom, [playerIndex])`](Functions-(Cursor)#input_cursor_limit_boxleft-top-right-bottom-playerindex)
- [`input_cursor_limit_circle(centreX, centreY, radius, [playerIndex])`](Functions-(Cursor)#input_cursor_limit_circlecentrex-centrey-radius-playerindex)
- [`input_cursor_follow_camera(camerea, [playerIndex])`](Functions-(Cursor)#input_cursor_follow_cameracamera-playerindex)
- [`input_cursor_x([playerIndex])`](Functions-(Cursor)#input_cursor_xplayerindex)
- [`input_cursor_y([playerIndex])`](Functions-(Cursor)#input_cursor_yplayerindex)
- [`input_cursor_prev_x([playerIndex])`](Functions-(Cursor)#input_cursor_prev_xplayerindex)
- [`input_cursor_prev_y([playerIndex])`](Functions-(Cursor)#input_cursor_prev_yplayerindex)
- [`input_cursor_moved([playerIndex], [bufferDuration])`](Functions-(Cursor)#input_cursor_prev_yplayerindex-bufferduration)

### [History](Functions-(History))

- [`input_history_global_include(verb, ...)`](Functions-(History)#input_history_global_includeverb)
- [`input_history_start([playerIndex])`](Functions-(History)#input_history_startplayerindex)
- [`input_history_clear([playerIndex])`](Functions-(History)#input_history_clearplayerindex)
- [`input_history_get([playerIndex])`](Functions-(History)#input_history_getplayerindex)
- [`input_history_end([playerIndex])`](Functions-(History)#input_history_endplayerindex)

### [Gamepad (Direct)](Functions-(Gamepad))

**Please note** that Gamepad functions are provided for convenience if you want to implement your own features using Input's SDL implementation. In general, [Player functions](Function-Index#players) are the intended way to use Input and are preferred.

- [`input_gamepad_check(gamepadIndex, GMconstant)`](Functions-(Gamepad)#input_gamepad_checkgamepadindex-gmconstant)
- [`input_gamepad_check_press(gamepadIndex, GMconstant)`](Functions-(Gamepad)#input_gamepad_check_pressgamepadindex-gmconstant)
- [`input_gamepad_check_release(gamepadIndex, GMconstant)`](Functions-(Gamepad)#input_gamepad_check_releasegamepadindex-gmconstant)
- [`input_gamepad_value(gamepadIndex, GMconstant)`](Functions-(Gamepad)#input_gamepad_valuegamepadindex-gmconstant)
- [`input_gamepad_is_axis(gamepadIndex, GMconstant)`](Functions-(Gamepad)#input_gamepad_is_axisgamepadindex-gmconstant)
- [`input_gamepad_get_description(gamepadIndex)`](Functions-(Gamepad)#input_gamepad_get_descriptiongamepadindex)
- [`input_gamepad_get_type(gamepadIndex)`](Functions-(Gamepad)#input_gamepad_get_typegamepadindex)

### [Other](Functions-(Other))

- [`input_axis_threshold_set(axis, min, max, [playerIndex])`](Functions-(Other)#input_axis_threshold_setaxis-min-max-playerindex)
- [`input_axis_threshold_get(axis, [playerIndex])`](Functions-(Other)#input_axis_threshold_getaxis-playerindex)
- [`input_consume(verb, [playerIndex])`](Functions-(Other)#input_consumeverb-playerindex)
- [`input_verb_set(verb, value, [playerIndex])`](Functions-(Other)#input_verb_setverb-value-playerindex)