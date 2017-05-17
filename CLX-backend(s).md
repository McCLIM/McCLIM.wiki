## CLX

CLX backend depends on xserver running. It is possible to use McCLIM on Windows, but xserver has to be installed. It is reported to work with cygwin (with some kludges):

Most things appear to be OK under sbcl/win64 1.3.8 and
cygwin/x11; the key steps to make it work:

1. run sbcl with `DISPLAY=localhost:0` to avoid fallback
2. run `startxwin -- -listen tcp`
3. in an xterm run: `xhost +localhost`
4. continue from cerror "McCLIM was unable to configure itself automatically using fontconfig..."
5. run `(clim-demo::demodemo)`
6. when prompted, continue with "Retry with alternate truetype font path" and provide `c:/cygwin/usr/share/fonts/dejavu/DejaVuSans.ttf` path

## CLXv3

CLXv3 backend, created by @gas2serra, mirrors only the top-level panes:

```common-lisp
(ql:quickload :clim-examples)
(ql:quickload :mcclim-clxv3/pretty)
(let ((clim:*default-server-path*  '(:clxv3 )))
    (CLIM-DEMO:DEMODEMO))

```

## CLX-fb

Also created by @gas2serra backend working on top of a frame-buffer. Warning – very slow, but its a working proof of concept:

```common-lisp
(ql:quickload :clim-examples)
(ql:quickload 'mcclim-clx-fb)
(let ((clim:*default-server-path*  '(:clx-fb)))
    (CLIM-DEMO:DEMODEMO))
```