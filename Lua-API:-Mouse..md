All of the mouse related variables and functions are gotten from this page and documented.

# FUNCTIONS
### `mouseClicked(?key:String)`
Gets if the mouse button `key` just got pressed on the current frame, leave 'name' blank for left mouse.
Buttons: `'left'`, `'right'`, `'middle'`, `'any'`

### `mouseClicked(?key:String)`
Gets if the mouse button `key` is being held on the current frame.
Buttons: `'left'`, `'right'`, `'middle'`, `'any'`

### `setMouseVisibility(?show:Bool = true)`
Sets the visibility for the cursor.
* `show` - Whatever or not you want to show the cursor icon.

### `moveTowardsMouse(tag:String, speed:Int = 60)`
Moves the sprite to the mouse's `x` and `y` position.

* `tag` - The sprite tag.
* `speed` - What speed do you wanna use? Defaults to 60 if empty

# VARIABLES
### `mouseX` (returns int)
The Mouse's X Position

### `mouseY` (returns int)
The Mouse's Y Position

### `mouseMoved` (returns boolean)
Checks if the mouse has been moved or not.