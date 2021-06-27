# Modifications


### What's required to make modifications?
You only need for now [Godot Engine](https://godotengine.org) and SDK (will be downloadable later).  
There is also plugin that helps you with creating .cfg files for the game. More information is shown below.  
[Download plugin here](https://github.com/NewDEV-github/FoxyAdventureModCreator/)

***

### Exporting the modification
In the Editor in opened project go to `Project` menu in Godot's context menu and select the `Export...` option.
Now select any platform and click `Export PCK/ZIP` and save file with the .pck extension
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
This is script that's being executed by game after loading all .pick files of the modification.
It has its own syntax with 2 MUST-HAVE functions. If you won't include them, mod will crash and game will do also. If you have those functions you can code that script as you want to
```gdscript
extends Node
func add_characters():
    FoxyAdventureSDK.Characters.register_character("chname")
func add_stages():
    FoxyAdventureSDK.Worlds.register_world("lel")
```

***

### Main Script file syntax

##### 1. Adding an new character to character's list in the game:

`FoxyAdventureSDK.Characters.register_character("chname")` tells game to add file at: `res://Scenes/Characters/chname.tscn` to the characters list so the character will be able to be selected from menu while starting new game.

That means, in modification's file tree you will need to really place the file **in the** `res://Scenes/Characters/` directory.

Path has `res://Scenes/Characters/` prefix and argument in the `FoxyAdventureSDK.Characters.register_character()` must match base file name and it will be displayed as an character's name in the list while creating new save.

**Note: If you will try to load save that uses character from the modification and you have that modification uninstalled or disabled, game will crash**

    

##### 2. Adding an new world to their list in the game:

`FoxyAdventureSDK.Worlds.register_world("lel")` tells game to add file at: `res://Scenes/Stages/lel.tscn` to the stages list so the stage will be able to be selected from menu while starting new game, but you will be able to skip that and continue playing a new game.

That means, in modification's file tree you will need to really place the file **in the** `res://Scenes/Stages/` directory.

Path has `res://Scenes/Stages/` prefix and argument in the `FoxyAdventureSDK.Worlds.register_world()` must match base file name and it will be displayed as an stage's name in the list while selecting start-up world.

**Note: If you will try to load save that was saved last time on stage from the modification and you have that modification uninstalled or disabled, game will crash**

***

### Examples
Soon....