For arguments it accepts the values `type`, `name`, `default`, `required`.

## Required

If `required` is `false` the argument isn't required to complete the command and the default value will be used in place of it.

## Name

`name` is what shows up in game as well as the variable name in the Konstruct field.

## Default

`default` is a string that contains what should go to the command by default.

## Type

`type` can be any of these types:

| Type (Case sensitive) |
| ----- |
| brigadier:bool |
| brigadier:float |
| brigadier:double |
| brigadier:integer |
| brigadier:long |
| string |
| greedy |
| block_pos |
| column_pos |
| vec3 |
| vec2 |
| block_state |
| item_stack |
| objective |
| angle |
| rotation |
| scoreboard_slot |
| team |
| item_slot |
| item_enchantment |
| entity_summon |
| dimension |
| time |
| uuid |