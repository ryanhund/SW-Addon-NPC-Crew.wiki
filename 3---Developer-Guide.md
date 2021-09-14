This reference is for users who want to develop their own vehicles to be fully compatible with the addon.

## How this works

* In order to create an addon-compatible vehicle, you will create a copy of the main addon and modify it by adding your vehicle and associated code.
* You can then publish this addon to the workshop as an independent creation; however, you are responsible for keeping it up to date with the base version by copy-pasting updated code and pushing the updates to the workshop.
* Vehicle spawn zones are included in the main addon, which means the base addon is required to be loaded alongside any custom version. Later in the development process, spawn zones will be spun off into their own addon.

## Creating a copy of the addon

* Open Stormworks, load a game in custom mode, and create a new addon. For consistency, please add the tag [FNPC] to the title of the addon as it appears on the workshop. 
* From this github repository, copy the code from the file named <!!!>. Open it in your preferred text editor.

> Note: It is _highly recommended_ that you not use the Stormworks in-game IDE. I recommend [VSCode](https://code.visualstudio.com/) with the Lua extension. 

* The file is separated into two parts. The first part of the file consists of code to be edited by the user. The second part of the code is boilerplate code that should not be modified. The beginning of the boilerplate section is denoted with a comment block. 
* In order to test your build, copy the code into the in-game IDE, and save the addon. Then create a new savegame, making sure to select your addon from the list. Once you have loaded into the game, type ``?reload_scripts``. If you see a copyright notice, you're ready to start building.

## Adding a vehicle

* Open the addon editor and create a new location. Use an empty ocean tile regardless of the vehicle type. 
* Add your vehicle to the empty tile. If it is a boat, move it so that the ocean intersects with the vehicle's waterline. Do not rotate the vehicle from its default orientation.
* Add the appropriate tags: <!!!> 
* Next, go to the script file and create a new entry in `g_ships`, following the provided example. The index of the table entry should be the name you want players to use to spawn the vehicle. Please be careful to keep these names unique to prevent conflicts.

> Throughout this documentation, you may see reference to variables with nautical names. This is an artifact of the fact that the addon was originally designed with ships in mind, and does not exclude ground vehicles or airplanes: they will still work with this addon.

* The table's value is an empty function that returns another table; this is to allow players to spawn multiple instances of each ship without conflicts. This means that each entry in `g_ships` must take this form:
```lua
g_ships = {
  Example = function() return {
    name = 'Example',
    --etc
  }
}
```
If the table is not formatted in this way it will not work.

* Add the following parameters to your vehicle: 
  * `name`: (string) The name of the class of vehicle. Should be the same as the table index.
  * `sensors`: (table of strings) Descriptive names of the onboard instruments the vehicle can read. These names are for use inside the script only; they do not correspond to in-game names of dials or other instruments. For more information, see the section on sensors below. You will likely return to this list and update it frequently as you expand your vehicle's capabilities.
  * `size`: (string) `small`, `medium`, or `large`. Used to determine which zones your vehicle can spawn in. In general, small vehicles are capable of fitting into small workbenches, large vehicles are roughly the length or width of large (unmodded) workbenches, and medium vehicles are somewhere in between.
  * `vehicle_type`: (string) `boat`, `fixed_wing`, `rotorcraft`, or `ground`. Likewise used to determine which zones your vehicle can spawn in.
  * `speed`: (number) Used to determine how fast the vehicle travels when it is unloaded, in kilometers per hour. This feature is not yet implemented as of beta-0.1. 
  * `crew`: (table) The crew of your vehicle. See the section on crewmembers below.
  * `location`: (function) needs to take this exact form, where <YOUR_SHIP_NAME> is the table index, without quotation marks: 
```lua
location = function() return g_savedata.valid_ships.YOUR_SHIP_NAME end,
```
  * `available_tasks`: (table) A list of tasks the vehicle can perform. See [Section 3.2](https://github.com/ryanhund/SW-Addon-NPC-Crew/wiki/3.2---Tasks) for how to create tasks.