# For Local Use
### Installing the .ttf font
1) Load the McCLIM and check the value of the variable `mcclim-truetype:*truetype-font-path*`. This will return the directory where McCLIM will look for .ttf fonts.
2) Copy the .ttf font to the path `mcclim-truetype:*truetype-font-path*`.
3) Load the `clim-examples` and run the `font-selector` demo.
4) You should see the font you installed in `Family` pane of `font-selector` demo.
### Using the .ttf font
1) Once installed, you could use these fonts directly to make text-styles:
```common-lisp
(make-text-style "Ubuntu" "Regular" 14)
```
2) If you are not sure about the arguments you need to pass to `make-text-style`, you can use the `font-selector` demo.
3) Run the `font-selector` demo and choose the `family`,`face` and `size` then press `OK` button.
4) This will print to *standard-output* a text-style object like:
```common-lisp
You chose: #<STANDARD-TEXT-STYLE "trashco" "Regular" 48>
```
5) You can create the above text-style with `(make-text-style "trashco" "Regular" 48)`. Arguments are case-sensitive and should not contain any extra white-space.
> **NOTE:** It is always a good idea to use `font-selector` demo to determine the values of `family`,`face` and `size`.If you get anything wrong, McCLIM will not complain and punish you with the ugliest font-style you could imagine. 
 
### Example Usage
![McCLIM ttf font 1](https://user-images.githubusercontent.com/10996250/37823631-0f624832-2eb0-11e8-87f8-541ba6b4afce.png)
# Bundling the .ttf fonts with your application
When you are releasing your application for others to use, It is a good idea to bundle the .ttf fonts with your application. It can be done with following functions:
>**FIXME**: Export following functions.

<sup>**[Function]**</sup>   `mcclim-truetype::register-all-ttf-fonts` *port* *&optional (dir \*truetype-font-path\*)*
```
Loads all the .ttf fonts in the `dir` and creates corresponding text-styles 
with sizes 8, 10, 12, 14, 18, 24, 48, and 72.
```
You can call the above function with the `(find-port)`(which will give it the default port) and the directory having your fonts. See [https://github.com/nsrahmad/mcclim-font-test](https://github.com/nsrahmad/mcclim-font-test) for a complete example.
## Loading fonts with arbitrary size
<sup>**[Function]**</sup>   `mcclim-truetype::make-truetype-font` *port* *filename* *size*
```
Loads the .ttf font given by `filename` and creates a text-style of given size.
You can use '(find-port)' as port to give the default port. `size` can be any 
positive integer.
Use with caution (call it with sizes you need, do not loop it on a range)
as McCLIM has a limit of 65536 glyphs per display.
```

# Future work

## Shaping

Currently the native render doesn't support font shaping. See (Freetype)[Freetype] for a library that incorporates Harfbuzz. Harfbuzz is not a possibility for the native renderer because the point is to not incorporate in it foreign libraries.

There are a few choices:
- translate HarfBuzz rules with automated tooling (difficulty: unknown)
- implement OpenType (difficulty: hard)
- implement [Graphite](https://scripts.sil.org/cms/scripts/page.php?site_id=projects&item_id=graphite_about) (difficulty: unknown)

Graphite is the only solution that is future proof - it encodes all shaping information along the font. So it is enough to implement the engine and leave installing fonts to the user. This technology is compatible with TTF (it adds a few new tables).

## Scaling

There are multiple approaches to adaptable fonts. One is called [SDF fonts](https://github.com/ShoYamanishi/SDFont).