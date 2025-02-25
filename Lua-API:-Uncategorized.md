Most functions or variables that are not categorized are putted here.

# Functions
### `stringStartsWith(str:String, start:String)`
Checks if `str` starts with `start`

### `stringSplit(str:String, split:String)`
Splits string with `split` delimeter to array of strings

### `stringEndsWith(str:String, end:String)`
Checks if `str` ends with `end`

### `stringTrim(str:String)`
Removes empty characters from the beginning and end of `string`

### `randomInt(?min:Int = 1, ?max:Int = 10)`
Gets min and max, randomizes the integer and returns the result.

* `min` - Minimum for the integer. Default is 1.
* `max` - Maximum for the integer. Default is 10.

### `randomFloat(?min:Int = 0, ?max:Int = 1)`
Same as `randomInt` but it's returning a random float.

* `min` - Minimum for the float. Default is 0.
* `max` - Maximum for the float. Default is 1.

### `randomBool(?chance:Float = 50)`
Returns true or false depending on how high your chance is and how large the number is.

* `chance` - How low or high you want the chances, can be 0 - 100. Default is 50.