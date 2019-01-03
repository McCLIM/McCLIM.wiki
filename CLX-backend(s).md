## Using CLX backend on Windows

CLX backend depends on xserver running. It is possible to use McCLIM on Windows, but xserver has to be installed:

### with Cygwin/X11
Most things appear to be OK under sbcl/win64 1.3.8 and
cygwin/x11; the key steps to make it work:

1. run sbcl with `DISPLAY=localhost:0` to avoid fallback
2. run `startxwin -- -listen tcp`
3. in an xterm run: `xhost +localhost`
4. continue from cerror "McCLIM was unable to configure itself automatically using fontconfig..."
5. run `(clim-demo::demodemo)`
6. when prompted, continue with "Retry with alternate truetype font path" and provide `c:/cygwin/usr/share/fonts/dejavu/DejaVuSans.ttf` path

### with Xming
1. Install Xming from [https://sourceforge.net/projects/xming/](https://sourceforge.net/projects/xming/).
2. Install DejaVu truetype fonts from [https://sourceforge.net/projects/dejavu/](https://sourceforge.net/projects/dejavu/).
3. You have to lauch Xming and make sure the X server is running before runnning any McCLIM application.
4. You should be able to load and run demos now. 

## Playing with mirroring configuration

Based on @gas2serra work we have factored code which allows testing code with various mirroring configurations. `:full` means that each pane is mirrored (default), single means, that only top-level-sheet is mirrored and random is a testing function which picks panes to mirror randomly (but top-level-sheet-pane is always mirrored).

```common-lisp
(ql:quickload :clim-examples)
(let ((clim:*default-server-path*  '(:clx :mirroring :full)))
    (CLIM-DEMO:DEMODEMO))

(let ((clim:*default-server-path*  '(:clx :mirroring :single)))
    (CLIM-DEMO:DEMODEMO))

(let ((clim:*default-server-path*  '(:clx :mirroring :random)))
    (CLIM-DEMO:DEMODEMO))
```

## CLX-fb

Also created by @gas2serra backend working on top of a frame-buffer. Warning –
very slow, but its a working proof of concept:

```common-lisp
(ql:quickload :clim-examples)
(let ((clim:*default-server-path*  '(:clx-fb)))
    (CLIM-DEMO:DEMODEMO))
```
