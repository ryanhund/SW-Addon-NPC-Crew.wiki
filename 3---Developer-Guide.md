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

