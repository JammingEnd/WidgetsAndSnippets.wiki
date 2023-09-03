# Information about the Generic folder contents

## controls

### Playercamera
a script i once picked up a long time ago. 
makes your camera rotatoin smooth and you can lock in rotation so that you dont look completely up for example. 
!! the scripts **needs** to be in a seperate head object since the field 'player' is the body.

## Extentions

### Isbetween
Returns a bool between the min and the max param. i use it to shorten if's and switches

### Safe<T>
a generic function that is used to check weather a list has Nulls in them. since destroyed object by unity are converted to nulls instead of being removed. even when removeAll is used.
use ```.RemoveAll(x => !x);```to remove all nulls in a list.

### RemoveWord
remove a specific word(s) in a string. 