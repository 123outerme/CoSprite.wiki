CoSprite's miscellaneous utility functions. Most will not see too much use, but if you are going to use them, they will prove helpful. As well, defines the standard CoSprite defines like the `bool` type, `boolToString`, and `NULL`.

## Functions
#### `randInt(int low, int high, bool inclusive)` - `int`
Gives you a random integer from `low` to `high`. You can set whether or not bounds are `inclusive` or not.

#### `digits(int num)` - `int`
Likely the most useful function here, given an integer, it spits out how many digits that integer takes up.

#### `freeThisMem(void* x)` - `void*`
Note: Nothing appears to be wrong with this function, but usage isn't advised. It just free()s your memory then returns NULL so you can do `myMem = freeThisMem(myMem);` one smooth line for free()ing, but at the same time you're old enough to set your own memory to NULL (or choose not to).

#### `removeNewline(char* stuff, char replacement, int maxLength)` - `char*`
Replaces newline characters with `replacement`, spitting out a string of at most `maxLength`.

#### `getDistance(double x1, double y1, double x2, double y2)` - `double`
Does the Pythagorean Formula or Distance Formula calculation between two points.