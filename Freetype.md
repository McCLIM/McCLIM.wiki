# The Freetype font renderer

The CLX backend supports the use of alternative font rendering engines. By default, McCLIM uses the `truetype` font rendering engine which implements a Truetype renderer in pure Common Lisp.
### Truetype Renderer
![Truetype Renderer](https://user-images.githubusercontent.com/10996250/41609935-8374d336-7409-11e8-8118-7a4b84f89992.png)
### Freetype Renderer
![Freetype Renderer](https://user-images.githubusercontent.com/10996250/41609974-99b3fe06-7409-11e8-8416-f0baf28c7ef0.png)
> Note: Source code for above demo is available as a github [gist](https://gist.github.com/nsrahmad/31165de1a168109bc44f872b61f0e955).

Freetype renderer uses CFFI to call out to the Freetype, Harfbuzz and Fontconfig libraries which provides a more powerful implementation. It has the following benefits compared to the Truetype renderer:

* Ability to use more font formats, including OTF
* Better looking results
* Support for subpixel sampling
* Support for right-to-left text
* Support for ligatures and complex font shaping
* Text can be transformed (rotation, resize, etc)
* Can find all system fonts since Fontconfig is used for matching

One disadvantage of Freetype renderer is rendering speed. The difference is much more apparent in slower CL implementations and older machines e.g. In `Drawing Benchmarks` demo of `clim-examples`, Freetype renderer performs ~43 operations/sec. Truetype renderer performs ~950 operations/sec.

## Installation

Currently the Freetype renderer is not activated by default, since it has a number of dependencies that may not be installed on all systems. To enable the Freetype renderer in a fresh image, You need to push `:mcclimk-ffi-freetype` to `cl:*features*` before loading McCLIM.

```lisp
(pushnew :mcclim-ffi-freetype cl:*features*)
;; Then load mcclim
(ql:quickload 'clim-examples)
```

To enable this permanently, add the above line to `$HOME/.sbclrc` (for SBCL, other Lisp implementations have a similar file).

## Dependencies

In order for the package to load, runtime as well as development packages for freetype, harfbuzz and fontconfig must be installed.
In Ubuntu, these packages can be installed with:

```bash
sudo apt-get install libfreetype6-dev libharfbuzz-dev libfontconfig1-dev
```
Note that it also requires a working C compiler and `pkg-config`.

## Building Executables
Freetype renderer uses `cl-freetype2`. `cl-freetype2` initializes the foreign library at load time and saves a foreign pointer as `freetype2:*library*`. This variable becomes invalid when the image is dumped or a fasl is created and trying to load and run it in a new session will fail with `unhandled memory fault` or `dead pointer` error.

To avoid that, You need to initialize the freetype library every time you run the dumped executable image. You can do that by calling:
```common-lisp
(setf freetype2:*library* (freetype2:make-freetype))
```
in your top-level function before you actually run the frame top-level. If you get this error when loading from fasl, you need to evaluate the above form in the REPL and try again.