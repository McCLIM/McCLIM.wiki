# The Freetype font renderer

The CLX backend supports the use of alternative font rendering engines. McCLIM uses the `truetype` font rendering engine by default, which is based on the `clx-truetype` package which implements a Truetype renderer in pure Lisp.

The Truetype renderer has a numer of limitations, and because of this the `freetype` renderer was developed. It uses CFFI to call out to the Freetype, Harfbuzz and Fontconfig libraries which provides a more powerful implementation. The Freetype renderer has the following benefits compared to the Truetype renderer:

* Ability to use more font formats, including OTF.
* Better looking results.
* Support for subpixel sampling
* Support for right-to-left text
* Support for ligatures and complex font shaping
* Text can be transformed (rotation, resize, etc)
* Can find all system fonts since Fontconfig is used for matching

## Installation

Currently the Freetype renderer is not activated by default, since it has a number of dependencies that may not be installed on all systems. The Freetype package will be installed if the symbol `:mcclim-ffi-freetype` is available in `*features*` at load time.

To enable this permanently, add the following line to `$HOME/.sbclrc` (for SBCL, other Lisp implementations have a similar file):

```
(pushnew :mcclim-ffi-freetype *features*)
```

## Dependencies

In order for the package to load, the development packages for the following packages must be available: freetype, harfbuzz and fontconfig.

### Dependency installation on Ubuntu

```
sudo apt-get install libfreetype6-dev libharfbuzz-dev libfontconfig1-dev
```
