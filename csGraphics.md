CoSprite's Graphics handling. Also for the most part, the "central" hub of the engine; holds the current version number, initializes SDL2 and a window, and more.

## Structs
* [[coSprite (struct)]]
* [[cDoubleRect]]
* [[cDoublePt]]
* [[cDoubleVector]]
* [[cSprite]]
* [[c2DModel]]
* [[cText]]
* [[cCamera]]
* [[cResource]]

## Important Functions
#### initCoSprite
`int initCoSprite(char* iconPath, char* windowName, int windowWidth, int windowHeight, char* fontPath, int fontSize, int renderLayers, SDL_Color transparentColor, Uint32 windowFlags)`  
Initializes the CoSprite system. Do this once when you're launching the graphical portion of your program, and nowhere else. In order of the function arguments:
Adds a window icon, names the window, sets the window width, sets the height, sets the font to be used in text from a font file, sets the amount of priority layers there can be, sets the color to be interpreted as transparent, sets the SDL window flags.

#### closeCoSprite()
`void closeCoSprite()`  
Closes CoSprite. Do this once when you're about to exit your program, or are otherwise done with CoSprite, and nowhere else. It also closes SDL and all its extensions loaded by CoSprite (TTF, Image, and Mixer).