# Modifications


### What's required to make modifications?
You only need for now [Godot Engine](https://godotengine.org) and [SDK](https://github.com/NewDEV-github/Foxy-Adventure/tree/sdk).  
There is also plugin that helps you with creating .cfg files for the game and it comes with the SDK as a Foxy Adventure Mod Creator. More information is shown below.  


***

### Exporting the modification
In the Editor in opened project go to `Project` menu in Godot's context menu and select the `Export...` option.
Now select any platform and cl ck `Export PCK/ZIP` and save file with the .pck extension
If you don't have any platform just simply create one :3

***

### How do they work?
Simply. Modifications for Foxy Adventure contains at least 2 files in structure like that:
```
<Mod name>.cfg
(some or only one .pck files)
```
Where the .cfg file is an Configuration file that tells game some required information about the modification. There will be tool maybe that will generate that file while exporting the modification from Godot Engine

.pck files contains mod data like scripts, scenes and other assets.

### Modification's Configuration files

The .cfg file structure looks like this:
```
[mod_info]
author="JezSonic"
description="eeee"
name="My first modification"
pck_files=["mod.pck", "mod2.pck"]
enabled="False"
main_script_file="res://myfirstmod.gd"
```

So... Let's explain that.
* `author` key contains value that explain who created the modification. That will be displayed in mod management menu
* `description` simply contains the Modification's description
* `name` contains Modification's name
* `pck_files` contains array of path('s) to .pck file(s) where any path is relative to the location of the .cfg file, but the .pck files MUST be inside same folder as the .cfg file is, but they can be placed in subfolders. If you wanna place them in subfolders write something like that:
```
pck_files=["data1/data1.pck", "maindata.pck"]
```
* `enabled` this value is set by game and means that whether mod is enabled or not. If not, mod content won't be loaded
* `main_script_file` contains information about path to main script file of the modification. That file tells game that modification adds new characters/stages etc.

If you have plugin for creating files, just enable that and in the `MOD Info` (near to the file system tab) tab fill all fields.
Godot will automatically copy file when exporting mod to the directory where the .pck file will be placed

Also if you will leave the `PCK Files` field empty, godot will fill it while exporting the .pck file

***

### Main Script file - what's that?!
This is script that's being executed by game after loading all .pck files of the modification.
It has its own syntax with one MUST-HAVE function. If you won't include that one, mod will crash and game will do also. If you have that function you can code that script as you want to
```gdscript
func init_mod():
    pass #write code there
```


### Creating custom stages
Well You can also create custom stages and append them to te game using the SDK.
All you need to do is by refering to the [SDK documentation](https://github.com/NewDEV-github/Foxy-Adventure/wiki/SDK)   
append path to your stage to the stage list inside the game.
Foxy Adventure is always running stages by the stage list so you can modify basically everything with that.   
For creating levels use [Godot Engine](https://godotengine.org)


For functions documentations and examples of their usage (e.g. how to add character or world, refer to [SDK documentation](https://github.com/NewDEV-github/Foxy-Adventure/wiki/SDK)), please