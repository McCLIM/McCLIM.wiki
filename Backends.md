
## CLX backend

The CLX backend depends on xserver running. It is possible to use McCLIM on Windows,
but xserver has to be installed. On Linux (and other POSIX systems) X11 is often
a default window server and there are no extra steps involved.

If you want to start hacking on the CLX backend it is worthwhile to read
[CLX manual chapter 1.2 "The X Window System"](https://common-lisp.net/project/cmucl/doc/clx/1_2_The_X_Window_System.html), it's short and clarifies some terminology.

### Mirroring configuration

CLX's frame-manager may work with different mirroring strategies (full mirroring
is the default one). In the case of a single mirror only the top-level-sheet is mirrored
(like in the CLX-fb backend). To experiment with mirroring try:

```common-lisp
(ql:quickload :clim-examples)

(let ((clim:*default-server-path*  '(:clx :mirroring :full)))
    (CLIM-DEMO:DEMODEMO))

(let ((clim:*default-server-path*  '(:clx :mirroring :single)))
    (CLIM-DEMO:DEMODEMO))

(let ((clim:*default-server-path*  '(:clx :mirroring :random)))
    (CLIM-DEMO:DEMODEMO))
```

### on Windows with Cygwin/X11

Most things appear to be OK under sbcl/win64 1.3.8 and
cygwin/x11; the key steps to make it work are:

1. run sbcl with `DISPLAY=localhost:0` to avoid fallback
2. run `startxwin -- -listen tcp`
3. in an xterm run: `xhost +localhost`
4. continue from cerror "McCLIM was unable to configure itself automatically using fontconfig..."
5. run `(clim-demo::demodemo)`
6. when prompted, continue with "Retry with alternate truetype font path" and provide `c:/cygwin/usr/share/fonts/dejavu/DejaVuSans.ttf` path

### on Windows with Xming

1. Install Xming from [https://sourceforge.net/projects/xming/](https://sourceforge.net/projects/xming/).
2. Install DejaVu truetype fonts from [https://sourceforge.net/projects/dejavu/](https://sourceforge.net/projects/dejavu/).
3. You have to lauch Xming and make sure the X server is running before running any McCLIM application.
4. You should be able to load and run demos now. 

### on MacOS with XQuartz

1. Should work mostly straight out the box, install XQuartz via https://www.xquartz.org
2. Note that the META key does not work in CLIM applications unless you tick the following from XQuartz Preferences: "Option keys send Alt_L and Alt_R". I also had "Enable key equivalents under X11" unticked.
3. If you get strange issues, restart both XQuartz and also your Lisp Image via M-x slime-restart-inferior-lisp

## CLX framebuffer backend

Created by @gas2serra, this is a backend working on top of a frame-buffer. Warning – very
slow, but it is a working proof of concept:

```common-lisp
(ql:quickload :clim-examples)
(let ((clim:*default-server-path* '(:clx-fb)))
    (CLIM-DEMO:DEMODEMO))
```

## PostScript backend (output only)

[add more information] `clim:with-output-to-postscript-stream`

## PDF backend (output only, experimental)

[add more information] `clim-pdf:with-output-to-pdf-stream`

Package will probably change to `clim-extensions`, do not rely on it staying `clim-pdf`!

## Raster Image backend (output only, experimental)

[add more information] `mcclim-raster-image:with-output-to-image-stream`

Package will probably change to `clim-extensions`, do not rely on it staying `mcclim-raster-image`!

## Null backend (no input / no output)

This backend should be documented. Basically it is intended for headless
applications with `execute-frame-command` called from the connected REPL.

## Common Lisp Drawing Kit (3rd party SDL2 backend)

![mcclim-sdl2](https://user-images.githubusercontent.com/10996250/43047754-02211708-8dfa-11e8-80bc-f126179632d7.PNG)
> Note: This backend is currently in a separate repository at [https://github.com/gas2serra/cldk](https://github.com/gas2serra/cldk). You need to clone it manually somewhere quicklisp can find it.

CLDK (Common Lisp Drawing Kit) is a graphics toolkit written by Alessandro Serra (@gas2serra) which provides low level drawing facilities, Window creation and Input handling. Currently It has CLX and SDL2 backends. CLDK simplifies writing backends for McCLIM. It does all the heavy lifting and a CLDK backend only needs to provide windowing, input and a way to display a raster image.

### on Windows
1) Make sure you have a working SBCL (only implementation tested), quicklisp, Emacs and SLIME setup.
2) Get appropriate runtime SDL2 binary from [https://www.libsdl.org/download-2.0.php](https://www.libsdl.org/download-2.0.php). Then move the extracted SDL2.dll to the same folder where `sbcl.exe` is located.
3) Install `DejaVu` fonts. Get it from [http://sourceforge.net/projects/dejavu/files/dejavu/2.37/dejavu-fonts-ttf-2.37.zip](http://sourceforge.net/projects/dejavu/files/dejavu/2.37/dejavu-fonts-ttf-2.37.zip) and put the extracted ttf fonts in `C:\Windows\Fonts\` directory.
4) Clone the official [McCLIM](https://github.com/McCLIM/McCLIM) repository in quicklisp's local-projects directory.
5) Clone CLDK from [https://github.com/gas2serra/cldk](https://github.com/gas2serra/cldk) in quicklisp's local-projects directory.
6) Run SLIME and enter `(ql:register-local-projects)` to make sure all .asd's get registered.
7) Evaluate the following forms at the REPL:-
8) `(ql:quickload "mcclim-cldk/sdl2")`.
9) `(ql:quickload "clim-examples")`.
10)
```common-lisp
(let ((clim:*default-server-path '(:sdl2-cldk :cldk-driver :sdl2)))
      (clim-demo:demodemo))
```
11) If everything worked out, you should see the McCLIM Demos window.

## McCLIM Graphic Forms (3rd party alpha quality backend for Windows)

![mcclim-graphic-forms](https://github.com/ailisp/mcclim-graphic-forms)

This backend has an associated bounty:
[[$500] Windows Backend #296](https://github.com/McCLIM/McCLIM/issues/296).

## Beagle (obsolete OSX backend)

Bitrotten source code for this backend has been removed from McCLIM with
commit
[196fbbaf4d179dc68c2c06751436dfd25454b8c4](https://github.com/McCLIM/McCLIM/commit/196fbbaf4d179dc68c2c06751436dfd25454b8c4). [Issue #27](https://github.com/McCLIM/McCLIM/issues/27) had an
associated $400 bounty with it – if anyone brings beagle back to life with
acceptable quality this bounty will be reinstated.

