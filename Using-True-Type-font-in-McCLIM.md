### Installing the .ttf font
1) Load the McCLIM and check the value of the variable `mcclim-truetype:*truetype-font-path*`. This will return the directory where McCLIM will look for .ttf fonts.
2) Copy the .ttf font to the directory returned by `mcclim-truetype:*truetype-font-path*`.
3) Load the `clim-examples` and run the `font-selector` demo.
4) You should see the font you installed before in `Family` pane in `font-selector` demo.
### Using the .ttf font
1) Once installed, you could use these fonts directly to make text-styles:
```common-lisp
(make-text-style "Ubuntu" "Regular" 14)
```
2) If you are not sure about the arguments you need to pass to `make-text-style`, you can use the `font-selector` demo.
3) Run the `font-selector` demo and choose the `family` `face` and `size`, then press `OK` button.
4) This will print to *standard-output* a text-style object like:
```common-lisp
You chose: #<STANDARD-TEXT-STYLE "trashco" "Regular" 48>
```
5) You can create the text-style with `(make-text-style "trashco" "Regular" 48)`. Arguments are case-sensitive and should not contain any extra white-space.
### Example Usage
![McCLIM ttf font](https://user-images.githubusercontent.com/10996250/37823631-0f624832-2eb0-11e8-87f8-541ba6b4afce.png)