# About the SDK
## Downloading and installation
Download newest version of SDK [there](https://github.com/NewDEV-github/Foxy-Adventure/archive/refs/heads/sdk.zip) and put it into the game.   
It's as simple as It says
## Initializing SDK
For future use in a modification, and to load a modification, our SDK must be initialized in each script where it will be used,   
also in the script that initiates the modification (aka `main_script_file`) if it will be used to create a modification.   
This is what the function `init (init_flag:int)` is used for, the argument of which is the SDK initialization flag.   
Initialization flags and their descriptions are listed in the table below

Dont't forget that SDK's `init_sdk` function returns some values after initialization process is finished   
Take a look about them [there](#init_sdk-return-list)
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
```
### Initialization flags
| Initialization flag | Description                                                                                    |
|---------------------|------------------------------------------------------------------------------------------------|
| 0                   | Initializes the SDK by default, with no debugger. Provides all the features of the SDK for use |
| 1                   | Initializes the SDK with all avaliable functions and with debugger                             |

### `init_sdk` return list
| Event                                 | Type   | Description                                                 | Value      |
|---------------------------------------|--------|-------------------------------------------------------------|------------|
| Core<br>Initialization successful     | String | SDK was initialized properly<br>everything should work good | "init"     |
| Core<br>Initialization failed         | String | SDK wasn't initialized<br>anything won't work               | "n_init"   |
| Debugger<br>Initialization successful | String | SDK is able to work with debugger                           | "init_d"   |
| Debugger<br>Initialization failed     | String | SDK is able to work<br>even if this shit happen             | "n_init_d" |
# Examples
## Lifes
### 1. Getting lifes
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	var current_lifes = FoxyAdventureSDK.get_lifes() #get_lifes() returns anmount of lifes in the moment of game, when It was executed
        ptinr(str(current_lifes))
```

### 2. Adding lifes
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.add_lifes(5) #adds 5 lives
```

### 3. Removing lifes
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.remove_lifes(5) #removes 5 lives
```

### 4. Setting lifes
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.set_lifes(5) #sets anmount of lifes to 5
```

## Coins
### 1. Getting coins
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	var current_coins = FoxyAdventureSDK.get_coins() #get_lifes() returns anmout of coins in the moment of game, when It was executed
        ptinr(str(current_coins))
```

### 2. Adding coins
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.add_coins(5) #adds 5 coins
```

### 3. Removing coins
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.remove_coins(5) #removes 5 coins
```

### 4. Setting coins
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.set_coins(5) #sets anmount of coins to 5
```

## Worlds
### 1. Registering world
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(1) #we need to initialize our SDK
	FoxyAdventureSDK.register_world("name", "res://path/to/your/world") #world with name 'name' will be registered and game will load it from given path
```

## Characters
### 1. Registering character
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(1) #we need to initialize our SDK
	FoxyAdventureSDK.register_character("name", "res://path/to/your/character") #character with name 'name' will be registered and game will load it from given path
```

# Scenes
### 1. Changing scene
```gdscript
extends Node

func _ready():
	FoxyAdventureSDK.init_sdk(0) #we need to initialize our SDK
	FoxyAdventureSDK.change_scene_to("res://path/to/scene.tscn") #will change scene to given path
```
# Functions

### add_coins   
Adds given as an argument anmount of coins
```gdscript
add_coins(anmount:int)
```

### add_lifes   
Adds given as an argument anmount of lifes
```gdscript
add_lifes(anmount:int)
```

### add_stage_to_list
Adds stage to stages list with given path and stage name
```gdscript
add_stage_to_list(stage_path:String, stage_name:String)
```

### change_scene_to
Changes scene to scene from given in argument path
```gdscript
change_scene_to(scene:String)
```

### change_stage
Changes stage by given `id`
```gdscript
change_stage(id:String)
```

### change_stage_to_next
Changes stage to next in stage list
```gdscript
change_stage_to_next()
```

### get_current_character_instance* 
Returns instance of currently used character
```gdscript
get_current_character_instance()
```

### get_current_character_name*   
Returns name of the root node of currently used character
```gdscript
get_current_character_name()
```

### get_current_character_path   
Returns path to the scene file of currently used character
```gdscript
get_current_character_path()
```

### get_coins   
Returns current anmount of coins in the game
```gdscript
get_coins()
```

### get_lifes   
Returns current anmount of lifes in the game
```gdscript
get_lifes()
```

### get_version
Returns number of the SDK version as int.
```gdscript
get_version()
```

### get_version_string
Returns number of the SDK version as String.
```gdscript
get_version_string()
```

### init*   
Initializes SDK with given init flag
```gdscript
init(init_flag:init)
```

### init_sdk   
Initializes SDK with given init flag
```gdscript
init_sdk(init_flag:init)
```

### register_character   
Registers character with given name and file path in the game
```gdscript
register_character(name:String, path:String)
```

### register_world  
Registers world with given name and file path in the game
```gdscript
register_world(name:String, path:String)
```

### remove_coins   
Removes given as an argument anmount of coins
```gdscript
remove_coins(anmount:int)
```

### remove_lifes   
Removes given as an argument anmount of lifes
```gdscript
remove_lifes(anmount:int)
```

### replace_stage_in_list
Replaces stage in stage list at given `id`
```gdscript
replace_stage_in_list(id:String, stage_path:String, stage_name:String)
```

### run_rpc*
Sets in-game status in Discord
```gdscript
run_rpc(stage:String, character:String)
```

### set_coins   
Sets current anmount of coins
```gdscript
set_coins(anmount:int)
```

### set_current_character_path   
Sets path to the scene file of currently used character
```gdscript
set_current_character_path(path:String)
```

### set_lifes   
Sets current anmount of lifes
```gdscript
set_lifes(anmount:int)
```

### set_stage_list
Sets new stage list from given dictionary
```gdscript
set_stage_list(list:Dictionary)
```

### set_stage_name
Sets stage name for stage at given id
```gdscript
set_stage_name(id:String, stage_name:String)
```




***

## Depreactions
(*) - Only in SDK version 106 and lower versions