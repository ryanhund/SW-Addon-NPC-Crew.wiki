This reference is for users who want to develop their own vehicles to be fully compatible with the addon.

## How this works

* In order to create an addon-compatible vehicle, you will create a copy of the main addon and modify it by adding your vehicle and associated code.
* You can then publish this addon to the workshop as an independent creation; however, you are responsible for keeping it up to date with the base version by copy-pasting updated code and pushing the updates to the workshop.
* Vehicle spawn zones are included in the main addon, which means the base addon is required to be loaded alongside any custom version. Later in the development process, spawn zones will be spun off into their own addon.
* It is recommended to download this [vehicle-building toolkit](https://steamcommunity.com/sharedfiles/filedetails/?id=2602853760) from the workshop. It provides a number of helpful pre-built items to help the script interface with the vehicle.

## Creating a copy of the addon

* Open Stormworks, load a game in custom mode, and create a new addon. For consistency, please add the tag [FNPC] to the title of the addon if you plan to upload it to the workshop. 
* From this github repository, copy the code from the file named [developer_template.lua](https://github.com/ryanhund/SW-Addon-NPC-Crew/blob/main/developer_template.lua). Open it in your preferred text editor. If you are familiar with Github, you may also fork the repository, which will help with merging upstream changes. 

> Note: It is _highly recommended_ that you not use the Stormworks in-game IDE to edit code. I recommend [VSCode](https://code.visualstudio.com/), a free and open-source text editor, with the Lua extension. 

* The file is separated into two parts. The first part of the file consists of code to be edited by the user. The second part of the code is boilerplate code that should not be modified. The beginning of the boilerplate section is denoted with a comment block. 
* In order to test your build, copy the code into the in-game IDE, and save the addon. Then create a new savegame, making sure to select your addon from the list. Once you have loaded into the game, type ``?reload_scripts``. If you see a copyright notice, you're ready to start building.

## Adding a vehicle

* Open your addon in the addon editor and create a new mission location. Use an empty ocean tile regardless of the vehicle type. 
* Add your vehicle to the empty tile. If it is a boat, move it up or down so that the ocean intersects with the vehicle's waterline. Do not rotate the vehicle from its default orientation.
* Add the appropriate tags: `type=npc_ship,ship_name=YOUR_VEHICLE_NAME`.
* The vehicle options should be false by default; they do not need to change.
* Next, go to the script file and create a new entry in `g_ships`, following the provided example. The index of the table entry should be the name you want players to use to spawn the vehicle. Please be careful to keep these names unique to prevent conflicts.

> Throughout this documentation, you may see reference to variables with nautical names. This is an artifact of the fact that the addon was originally designed with ships in mind, and does not exclude ground vehicles or airplanes: they will still work with this addon.

* The table's value is an empty function that returns another table; this is to allow players to spawn multiple instances of each ship without conflicts. This means that each entry in `g_ships` must take this form:
```lua
g_ships = {
  Example = function() return {
    name = 'Example',
    --etc
  } end,
}
```
If the table is not formatted in this way it will not work.

* Add the following parameters to your vehicle: 
  * `name`: (string) The name of the class of vehicle. Should be the same as the table index.
  * `sensors`: (table of strings) Descriptive names of the onboard instruments the vehicle can read. These names are for use inside the script only; they do not correspond to in-game names of dials or other instruments. For more information, see the section on sensors below. You will likely return to this list and update it frequently as you expand your vehicle's capabilities.
  * `size`: (string) `small`, `medium`, or `large`. Used to determine which zones your vehicle can spawn in. In general, small vehicles are capable of fitting into small workbenches, large vehicles are roughly the length or width of large (unmodded) workbenches, and medium vehicles are somewhere in between.
  * `vehicle_type`: (string) `boat`, `fixed_wing`, `rotorcraft`, or `ground`. Likewise used to determine which zones your vehicle can spawn in.
  * `speed`: (number) Used to determine how fast the vehicle travels when it is unloaded, in kilometers per hour. This feature is not yet implemented as of beta-0.1. 
  * `crew`: (table) The crew of your vehicle. See [Section 3.1](https://github.com/ryanhund/SW-Addon-NPC-Crew/wiki/3.1---Crewmembers) on crewmembers.
  * `location`: (function) needs to take this exact form, where `YOUR_SHIP_NAME` is the table index, without quotation marks: 
    * `location = function() return g_savedata.valid_ships.YOUR_SHIP_NAME end,`
  * `available_tasks`: (table) A list of tasks the vehicle can perform. See [Section 3.2](https://github.com/ryanhund/SW-Addon-NPC-Crew/wiki/3.2---Tasks) for how to create tasks.
* Players will spawn your vehicle using the command `?spawnship <vehicle_name>`. Make sure it is memorable and easy to type.
* You can have multiple vehicles in one addon file. They will be completely independent of each other - there will be no shared tasks or other attributes. The only features common to both vehicles are the routines listed in `g_crew_routines`, which can be shared across vehicles. 

## Data input and sensors

It is likely that you will need to access certain information from the vehicle in your script: either some aspect of the vehicle's internal state (such as whether a door is open or closed) or some data about the world (such as the vehicle's heading or current speed). This addon provides an interface that allows for numerical and boolean (on/off) information to be passed into the script via a system of named dials. 

* In order to read data, first create an entry for the variable you want to read in `g_ships.<ship_name>.sensors`. Give it a descriptive name, because you will use this name to refer to the sensor when you are creating tasks. If your variable will be a boolean value, preface it with `bool_`. 
* The addon will read from a series of dials, sequentially named `sensor1`, `sensor2`, and so on. A group of 30 dials can be copy-pasted from the vehicle building toolkit, [downloadable from the workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2602853760). 
* Order matters: the first entry in `g_ships.<ship_name>.sensors` will be read from `sensor1`. 
* If the variable is a number value, simply connect its output to the input on the dial. Don't worry about changing the dial's properties; the script reads the value regardless of whether it is out of balance. 
* If the variable is a boolean value, it will return `true` if the numerical input equals 1 and `false` otherwise. The vehicle building toolkit includes a microcontroller that converts boolean values into appropriate number values to output to the dial. 
> Yes, this is actually the most efficient way to read boolean values into an addon script. If you want this to change, open a feature request with the devs! 
* Tasks will now be able to read the gathered values. For more information, see [Section 3.2](https://github.com/ryanhund/SW-Addon-NPC-Crew/wiki/3.2---Tasks). 
* Variable values are updated once per tick while the vehicle is loaded.

## Documentation

Your vehicle is only as useful as its documentation. This wiki provides examples of the documentation for compatible vehicles. At a minimum, I recommend including a list of all tasks with short descriptions of the task and its parameters. 

## Notes on the development process

* In the process of testing your vehicle, you will frequently find yourself changing some element of the vehicle or code, spawning the vehicle, then returning to the addon editor to further tweak your changes. There is a bug that causes a crash to desktop when the addon editor is closed and there is a spawned vehicle controlled by that addon, so in order to safely test your code, make sure to run `?despawn <vehicle>` or `?despawnall` _before you open the addon editor_. Once you have made your changes, save the addon, close the addon editor, and run `?reload_scripts` to ensure that the changes are reflected in the game world. 