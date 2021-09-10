Tasks are one of the basic building blocks of the addon. Tasks are called when players enter specific commands in chat. This page explains how tasks are created. 

Task information is stored in a table located at `g_ships.<ship_name>.available_tasks`. Each task is an entry in the table. The index of the task is a string that players will type into chat to create the task. 

The table entry's value is a function that returns a table, the formatting of which is described below. This function can take an arbitrary number of arguments (see Custom User Input for more information).

Each task contains metadata and task components. Metadata includes information about the task, such as its priority level and the crewmembers assigned to it. Task components are the individual building blocks of the task, which are called sequentially during task execution.

# Metadata

* `name`: A string that describes the task's function. This is distinct from the index of the task, which is the actual text called by the player to start a task. This parameter is currently unused.
* `priority`: A number denoting the priority level of the task. Tasks of greater or equal priority will override tasks of lesser priority. Note that lower numbers represent higher priority; priority `0` is the greatest possible priority level.

| Priority level| Description                            |
| -----------   | -----------                            |
| 0             | Emergency                              |
| 1             | Urgent (usually for navigation)        |
| 2             | Normal                                 |
| 3             | Routine or unimportant                 |
* `required_crew`: (optional) A table denoting the crew required for a task. Crew are referred to using their identifiers created in `g_ships.<ship_name>.crew`. 
* `override_behavior`: (optional, defaults to `cancel`) What to do if the task is overridden. `cancel` ends the task immediately. `wait` pauses the task. Crew will return to it when the overriding task is complete.

# Task Components

Task components are the basic building blocks of a task. They are called sequentially until task execution is complete. One task component is called per tick. If it returns `true`, the program moves onto the next component. If it returns `false`, it is run repeatedly until it returns `true`. 

Task components are created using the `make_task_component()` function. The first argument to the function is the name of the component to be created. This is followed by an arbitrary number of optional arguments to pass to the component. The addon includes a number of built-in task component primitives, which are described below.

All values marked `optional` can be set to `nil` if they are unused.

## `assign_crew`
Attempt to assign crewmembers to the task. If the crewmembers cannot be assigned to the task, usually because they are performing a task of higher priority, return `false` and end the task. Otherwise, return `true`. Must be called before any crew-related task components.

Args:  
* none

## `set_seated`
Seat a character in the specified seat. The addon API does not return a success value, so it is possible for this component to fail silently.

Args: 
* `char_name`: (string) The name of the character to be seated
* `seat_name`: (string) The name of the seat as it appears on the vehicle. Seat names must be unique.

## `wait`
Pause task execution for a specified amount of time.

Args:
* `wait_point_name`: (string) Unique name for each wait command. 
* `wait_time`: (number) The wait time in seconds. 

## `press_button`
Press a button on the vehicle. Note that this button press only lasts for a single tick. Additionally, there is currently a bug that only allows toggle buttons to be set to `on` - they cannot be turned `off` using the addon API. Bug report: [https://geometa.co.uk/support/stormworks/269](https://geometa.co.uk/support/stormworks/269)

Args: 
* `button_name`: (string) The name of the button as it appears on the vehicle. Button names must be unique.

## `create_popup`
Create a dialogue popup over a given character. 

Args: 
* `char_name`: (string) The name of the character.
* `popup_text`: (string) The text the popup should display. Theoretically unlimited, although visual glitches occur if there are more than a dozen-ish words.
* `popup_lifespawn`: (number, optional) How long to display the popup in seconds. The default can be set with the global variable `DEFAULT_POPUP_LIFESPAN`, which is set by default at 2 seconds.

## `evaluate_conditional`
Evaluate a conditional statement. Returns true if and only if the entire function is true.

Args: Arguments to this function are variable and of arbitrary length. They must consist of alternating information to evaluate (either sensor names, boolean values, or numbers) and conditions to evaluate against. Conditions must be represented as strings.

If only one argument is passed, it is evaluated as a boolean expression. This is useful for boolean sensor values (see Creating Vehicles for details). 

Possible conditions: 
* `and`
* `or`
* `>`
* `<`
* `>=`
* `<=`
* `==`

Examples:  
`make_task_component('evaluate_conditional','engine1_rps','>',10)` - Returns true if the value of the sensor `engine1_rps` is greater than 10, false otherwise.  
`make_task_component('evaluate_conditional', 'bool_main_power')` - Returns true if `bool_main_power` is true, false otherwise.

## `if_then_else` 
Implements basic branching: execute one task component if the condition is true, a different component if false. This method will only execute once. To halt program execution until a certain condition is met, see `evaluate_conditional`. 

Args:  
* `condition`: (table or string) A table or single value to pass to `evaluate_conditional`. See above for details
* `component_if_true`: (table, optional) A task component and optional args to execute if statement evaluates to true. Note that because `if_then_else` only runs once, task components that return `false` will be treated as though they returned `true` (ie, they will not be run again).
* `component_if_false`: (table, optional) A task component and optional args to execute if statement evaluates to false. Note that because `if_then_else` only runs once, task components that return `false` will be treated as though they returned `true` (ie, they will not be run again).

## `await_user_input`
Halt task execution to wait for a specific command from a player. This task component does not notify the player that task execution has halted. It is your responsibility to notify players of the command required to proceed, _e.g._ through dialogue. Task commands are associated with the vehicle and not the task: this means that if two tasks are waiting for the same command at the same time, they will both execute when the command is given.

Args: 
* `command`: (string) The command to wait for.

## `manipulate_helm`
Set one or more values on a helm or pilot seat. If the helm is occupied by a character (player or NPC), the helm will retain the values until they are overwritten or the character leaves the seat (even if the output channel is set to 'reset'). Number inputs must be set to reset, otherwise they cannot be set to 0. Additionally, it is impossible to set a boolean value to `false` if it is in toggle mode. Bug report: [https://geometa.co.uk/support/stormworks/269](https://geometa.co.uk/support/stormworks/269)

Args:  
* `seat_name`: (string) The name of the seat as it appears on the vehicle. Seat names must be unique.
* `commands`: (table) A table of commands to send to the seat, in the form `{<name> = <value>}`

| Seat output | Data type|
| --- | ----------- |
| axis_ws | number (-1 to 1) |
| axis_da | number (-1 to 1) |
| axis_ud | number (-1 to 1) |
| axis_rl | number (-1 to 1) |
| button_1 | bool |
| button_2 | bool |
| button_3 | bool |
| button_4 | bool |
| button_5 | bool |
| button_6 | bool |
* `stop_command`: (string, optional) Continually set helm values until the player types in a specific command.

Example:  
`make_task_component('manipulate_helm', 'Helmsman', {axis_ws = 1, button_1 = true})`

## `force_end_task`
Force a task to end. 

Args: 
* none

## `give_item`
Give an item to an NPC, or take an item away from an NPC.

Args:
* `char_name`: (string) The name of the character.
* `item`: (string, optional) The name of an item. See [here](https://docs.google.com/spreadsheets/d/1DkjUjX6DwCBt8IhA43NoYhtxk42_f6JXb-dfxOX9lgg/edit#gid=2056794112&range=A49:B77) for a list of valid items. Only required if giving equipment; will not be used if `is_remove` is `true`.
* `is_remove`: (bool) Whether to remove the item. Removing items works by slot. Default is slot 1; to remove an item in another slot, use the `custom_slot` parameter.
* `is_active`: (bool, optional) Whether to set the item to active. See [API reference](https://docs.google.com/spreadsheets/d/1DkjUjX6DwCBt8IhA43NoYhtxk42_f6JXb-dfxOX9lgg/edit#gid=0&range=B190:J195) for details.
* `integer_value`: (number, optional) Depending on the item, sets integer value. See [here](https://docs.google.com/spreadsheets/d/1DkjUjX6DwCBt8IhA43NoYhtxk42_f6JXb-dfxOX9lgg/edit#gid=954681070&range=A20:D45) for details.
* `float_value`: (number, optional) Depending on the item, sets float value. See [here](https://docs.google.com/spreadsheets/d/1DkjUjX6DwCBt8IhA43NoYhtxk42_f6JXb-dfxOX9lgg/edit#gid=954681070&range=A20:D45) for details.
* `custom_slot`: (number, optional) Sets the item to a custom slot. Outfits default to slot `6` (they will not work in any other slot), and all other items default to slot 1.

## `set_keypad` 
Set the value of a keypad.

Args:
* `keypad_name`: (string) The name of the keypad as it appears on the vehicle. Keypad names must be unique.
* `keypad_value`: (number) The value to set on the keypad. 

## `spawn_task`
Spawn another task.

Args:
* `task_command`: (string) The name of the task, plus any optional commands. Uses the same syntax as spawning tasks by chat, except without the vehicle name.

# Custom User Input

It is possible for users to pass additional information when starting a task. Anything typed after the name of the task at task creation will be passed to the task as a string. Each additional word is passed as an individual argument. 

Imagine a task called `turn` where users specify whether they want the vehicle to turn left or right:
```lua
['turn'] = function(direction) return {
	name = 'Turn the ship',
	priority = 1,
	required_crew = {'Captain'},
		
	task_components = {
		make_task_component('assign_crew'),
		make_task_component('create_popup', 'Captain', 'Turning the ship to the '..direction),
		make_task_component('press_button', 'turn_'..direction),
	},
```
In this simple example, players can call the task by typing `<ship_name> turn left` or `<ship_name> turn right`, and the character will say the appropriate dialogue, then press a button named `turn_left` or `turn_right`. 

Additional arguments are discarded. `<ship_name> turn left all the way` is evaluated identically to `<ship_name> turn left`.

This task does not implement any form of error checking. If a player typed `<ship_name> turn foo`, the character would dutifully inform them that they were turning to foo, and attempt to press a (presumably nonexistent) button named `turn_foo`. 

It is possible for tasks to pass a variable number of arguments using Lua's `...` operator:
```lua 
['say'] = function(...) 
        local dialogue = table.concat({...}, ' ')

        return {
	name = 'Say a given phrase',
	priority = 2,
	required_crew = {'Captain'},
		
	task_components = {
		make_task_component('assign_crew'),
		make_task_component('create_popup', 'Captain', dialogue),
	},
} end,
```
The command `<ship_name> say Nice to meet you` would result in the a dialogue popup reading `Nice to meet you`. 

It is expected that most users of the addon will find value in creating lookup tables to translate player commands to game commands:
```lua
['right'] = function(order) 
	local orders = {
		['standard'] = 0.5,
		['full'] = 0.9,
		['emergency'] = 1,
	}
	local output, to_rudder
	
	if tonumber(order) then 
		to_rudder = (tonumber(order) / 100) * 2
		output = tostring(order)..' degrees'
	else 
		to_rudder = orders[order] or orders.standard 
		output = order..' rudder'
	end 
	
	return{
	name = 'Turn the rudder to the right',
	priority = 1,
	required_crew = {'Helmsman', 'Executive Officer'},

	task_components = {
		make_task_component('assign_crew'),
		make_task_component('wait','wait1',0.5),
		make_task_component('create_popup', 'Executive Officer', 'Right '..output),
		make_task_component('wait','wait2',1),
		make_task_component('create_popup', 'Helmsman', 'Right '..output..', aye'),
		make_task_component('manipulate_helm', 'Helmsman', {axis_da = to_rudder}),

	},
} end,
```
In this example, the command `<ship_name> right standard rudder` (which is equivalent to `<ship_name> right standard` as discussed above), would result in a helm command of `0.5` and a dialogue box ordering `Right standard rudder`. The command `<ship_name> right 15` would result in a helm command of `0.3` and a dialogue box ordering `Right 15 degrees`. Note that because parameters are always passed as strings, in order to be parsed as a number it is necessary to use Lua's built-in function `tonumber()`.

# A Note on Naming
In order to find the desired task, the addon examines the chat command word by word, and when a task is found that matches the word or word(s), creates that task, passing any additional words as arguments. This means that it is possible to block tasks if they are improperly named. For example, imagine two tasks, one called `stop` and another called `stop engines`. If a player orders `<ship_name> stop engines`, the addon will call the task `stop` with one parameter, `'engines'`. `stop engines` will not be called in this scenario, and indeed cannot be called. To avoid this, give your tasks unique names that do not run the risk of interfering with each other.

# Examples

## Basic task and syntax

```lua
--The index of the table is a string that will be used by players to call the function. This function can be called by typing <ship_name> turn on the lights into chat.
['turn on the lights'] = function() return { --Tasks consist of a function that returns a table. It is possible but not required to include other information the function.
	name = 'Turns on the lights', --A descriptive name of the task.		
        priority = 3, --Because tasks are constructed as tables, each element must be followed by a comma.
	required_crew = {'Engineer'}, --Has to be a table even if there's only one
		
	task_components = {
		make_task_component('assign_crew'),
		make_task_component('set_seated', 'Engineer', 'Electrical Control'),
		make_task_component('create_popup', 'Engineer', 'Waiting for main power', 1),
		make_task_component('evaluate_conditional', 'bool_main_power'), -- This is a special case of the evaluate_conditional primitive that evaluates a boolean expression as-is. It is equivalent to 'bool_main_power', '==', true. 
		make_task_component('create_popup', 'Engineer', 'Turning on the lights'),
		make_task_component('wait', 'pre_switch_wait', 1.5), --Wait commands must have unique names. They can be descriptive or random.
		make_task_component('press_button', 'Console Lights'), --As of Stormworks v1.2.26, toggle buttons can only be turned on and not off. 
		make_task_component('wait', 'wait_for_console_lights', 0.7),
		make_task_component('press_button', 'Exterior Lights'),
		make_task_component('wait', 'wait_end', 2.5),
		
	},
} end,
```

## High-priority tasks
This task will override any other task because it has the highest possible priority.
```lua
['emergency naptime'] = function() return {
	name = 'emergency nap',
	priority = 0,
	required_crew = {'Captain'},
		
	task_components = {
		make_task_component('assign_crew'),
		make_task_component('set_seated', 'Captain', 'bed1'),
		make_task_component('wait', 'wait1', 7.5)
	},
} end,
```

## Wait for user input
This task will end when a player types `<ship_name> wake up` into chat. Because `override_behavior` is set to `wait`, if it is overridden by a higher-priority task, it will pause and resume execution once the higher-priority task is complete. In this case, `Captain` will return to `bed1` and remain there until this task's requirements are fulfilled. 
```lua
['undefined naptime'] = function() return{
	name = 'undefined naptime',
	priority = 2,
	required_crew = {'Captain'},
	override_behavior = 'wait',

	task_components = {
		make_task_component('assign_crew'),
		make_task_component('set_seated', 'Captain', 'bed1'),
		make_task_component('await_user_input', 'wake up'),
}

} end,
```

## Tasks with extra functionality
In order to execute properly, tasks need only return a table with the required parameters. However, they can be used to do more. The following is an example of a task that stores data, and performs input processing, prior to returning a table:
```lua
['ahead'] = function(...)
	local order = table.concat({...}, ' ')
	
	local orders = {
		['dead slow'] = 6,
		['slow'] = 5,
		['half'] = 4,
		['tow mode'] = 3,
		['full'] = 2,
		['flank'] = 1,
	}

	local order = orders[order] and order or 'slow' --Check if the order is a valid phrase, otherwise, set to 'slow'

	return{
	name = 'throttle ahead',
	priority = 1,
	required_crew = {'Executive Officer', 'Helmsman'},

	task_components = {
		make_task_component('assign_crew'),
		make_task_component('wait','wait1',0.5),
		make_task_component('create_popup','Executive Officer','All ahead '..order),
		make_task_component('wait','wait2',1),
		make_task_component('create_popup','Helmsman','All ahead '..order..', aye'),
		make_task_component('set_seated', 'Helmsman', 'Helmsman'),
		make_task_component('set_keypad', 'NPC Engine Telegraph Order', orders[order]),
		make_task_component('press_button', 'Telegraph NPC Control'),
	}
} end,
```

## Give/Take Items
```lua
['fight fire'] = function() return{
	name = 'fight fire',
	priority = 0,
	required_crew = {'Engineer'},

	task_components = {
		make_task_component('assign_crew'),
		make_task_component('give_item', 'Engineer', 'fire_extinguisher', false, true), --this will set the fire extinguisher to slot 1 by default and make it active (ie, spraying fire suppressant)
		make_task_component('give_item', 'Engineer', 'firefighter'),
		make_task_component('wait', 'wait1', 5),
		make_task_component('give_item', 'Engineer', 'fire_extinguisher', true, true),
		make_task_component('give_item', 'Engineer', 'firefighter', true)
	}
} end,
```

## If/Then/Else

In this example, `if_then_else` is used to check whether a davit crane is lowered into the water, measured with the sensor value `bool_crane_lowered`. If it is, no action is taken. If it is not, the `press_button` component runs to deploy the crane.

Note that the second term (`{'bool_crane_lowered'}`) does not specify the task component, because it can only pass to `evaluate_conditional`. In the latter terms, the component (in this case `press_button`) must be specified, and arguments must be in the same order as they are in any other function call.
```lua
['prepare to retrieve RHIB'] = function() return{
	name = 'Retrieve the RHIB',
	priority = 2,
	required_crew = {'Deckhand'},

	task_components = {
		make_task_component('assign_crew'),
		make_task_component('wait','wait1', 2.5),
		make_task_component('set_seated', 'Deckhand', 'Davit Controls'),
		make_task_component('create_popup','Deckhand','Ready to retrieve RHIB on your command'),
		make_task_component('if_then_else', {'bool_crane_lowered'}, nil, {'press_button', 'Deploy Crane'}),
		make_task_component('await_user_input', 'retrieve RHIB'),
		make_task_component('wait','wait2', 2),
		make_task_component('create_popup','Deckhand','Copy, retrieving the RHIB'),
		make_task_component('evaluate_conditional', 'bool_RHIB_connected'),
		make_task_component('wait','wait3', 0.5),
		make_task_component('create_popup','Deckhand','Raising RHIB Crane'),
		make_task_component('press_button', 'Deploy Crane'),
		make_task_component('wait','wait4', 10),

	}
} end,
