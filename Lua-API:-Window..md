All of the window functions can be viewed here, and then you can start messing around with the window!

# Functions
### `setWindowSize(?width:Int = 1280, ?height:Int = 720)`
Sets the window size for you

* `width` - Width by pixels
* `height` - Height by pixels

### `sendPopup(?title:String = "", desc:String = "")`
Sends a window popup from the engine.

`title` - Title for your window popup, leave empty for `modName`.
`desc` - Description for your window popup, will be an error if nothing is set.

### `cleanMemory()`
Uses garbage collect to clean memory.

**WARNING:**
Doing this multiple amount of times can cause lag spikes, so be careful and do not make it trigger every frame! You should put it on `create` function.

# Variables.
### `width` (returns int)
Gets the width of the window.

### `height` (returns int)
Gets the height of the window.

### `fps` (returns int)
Gets the FPS that it's been set.