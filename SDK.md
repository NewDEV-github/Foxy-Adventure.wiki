# About the SDK
some text
# Examples
## Lifes
### 1. Getting lifes
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	var current_lifes = sdk.get_lifes() #get_lifes() returns anmount of lifes in the moment of game, when It was executed
        ptinr(str(current_lifes))
```

### 2. Adding lifes
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.add_lifes(5) #adds 5 lives
```

### 3. Removing lifes
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.remove_lifes(5) #removes 5 lives
```

### 4. Setting lifes
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.set_lifes(5) #sets anmount of lifes to 5
```

## Coins
### 1. Getting coins
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	var current_coins = sdk.get_coins() #get_lifes() returns anmout of coins in the moment of game, when It was executed
        ptinr(str(current_coins))
```

### 2. Adding coins
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.add_coins(5) #adds 5 coins
```

### 3. Removing coins
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.remove_coins(5) #removes 5 coins
```

### 4. Setting coins
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.set_coins(5) #sets anmount of coins to 5
```

## Worlds
### 1. Registering world
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.register_world("name", "res://path/to/your/world") #world with name 'name' will be registered and game will load it from given path
```

## Characters
### 1. Registering character
```gdscript
extends Node

onready var sdk = FoxyAdventureSDK.new()

func _ready():
	sdk.init(sdk.INIT_FLAGS.INIT_DEBUG) #we need to initialize our SDK
	sdk.register_character("name", "res://path/to/your/character") #character with name 'name' will be registered and game will load it from given path
```
# Functions
`get_lifes()`   
`add_lifes(anmount:int)`   
`set_lifes(anmount:int)`   
`remove_lifes(anmount:int)`  
`get_coins()`   
`add_coins(anmount:int)`   
`set_coins(anmount:int)`   
`remove_coins(anmount:int)`   
`register_character(name:String, path:String)`   
`register_world(name:String, path:String)`   