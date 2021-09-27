# Getting Started

## Installation

Download the addon from the Steam Workshop. Create a new savegame, in any mode, making sure to select the addon under the `Workshop` tab. This addon is compatible with all of the default addons and missions.

## Spawning a vehicle

This addon comes with a number of basic vehicles that you can use right away, no coding required. 

The command to spawn a ship is `?spawnship <vehicle_name> <custom_name>`. It is recommended to give each vehicle a custom name so that more than one of each type can be spawned without namespace conflicts. A list of vehicles and their associated tasks can be found in [Section 1.2](https://github.com/ryanhund/SW-Addon-NPC-Crew/wiki/1.2---Vehicle-Reference). Try spawning a Vanguard-class patrol ship with `?spawnship Vanguard`.

> Throughout this documentation, you may see reference to commands or variables with nautical names. This is an artifact of the fact that the addon was originally designed with ships in mind, and does not exclude ground vehicles or airplanes: they will still work with this addon.

Vehicles will spawn at the closest valid spawn zone. As of beta-0.1, there are spawn zones at Harrison Airbase for rotorcraft, fixed-wing aircraft, and ground vehicles, and spawn zones for ships at the Creative Island and the Harbour Island.

## Creating a task

Tasks can be created with `<vehicle_name> <task_name> <optional_parameters>`. Try ordering the crew of Vanguard to drop anchor with `Vanguard drop anchor`.

Most tasks have crewmembers assigned to them. A crewmember can only complete one task at a time, so if they are busy with a certain task and are ordered to do something else, their current task will either pause or end prematurely, as defined by the developer. Under the hood, tasks use a priority system to ensure that critical tasks, such as navigation and damage control, will always supersede less-important tasks. 

You can end a task manually with `<ship_name> stop <task_name>`. You can also end all tasks with `<ship_name> stop all`. This will halt the task at its current stage of execution; it will NOT return states (such as button presses) to their starting positions. For instance, if a player ends the `drop anchor` task while the anchor is being lowered, the anchor will continue to play out because the task (which checks to see if the anchor is connected to the seabed before turning off the winch) is no longer running.

## Routines

Crewmembers have daily routines. You will see them take their duty stations, go to the wardroom to eat, and sleep in their bunks. Try to avoid occupying the same seats used by NPCs - this can cause them to get stuck. If this ever happens, you can reset their positions with `?resetcrew <vehicle_name>`. 

## Despawning vehicles

You can despawn a vehicle by name with the command `?despawn <vehicle_name>`. This will despawn the vehicle and all associated crewmembers. You can despawn all vehicles with the command `?despawnall`. 

## Troubleshooting

If you experience an issue that leads to an error message in the chat, please report it [here](https://github.com/ryanhund/SW-Addon-NPC-Crew/issues) or on the addon's Workshop page. Make sure to report the exact error message you received, including the line number (example shown below), otherwise it is unlikely that I will be able to fix the problem. 

![Example of an error message](https://i.imgur.com/eAcNry3.png)

It may be possible to fix the problem with the global command `?reload_scripts`. Please be aware that this command applies to all currently-running addons. **Before using this command, you must despawn all addon vehicles with `?despawnall`. If you reload scripts before despawning all addon vehicles, they will no longer  be recognized by the addon and you will be unable to control them or despawn them by any means.** 