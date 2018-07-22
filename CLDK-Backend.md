![mcclim-sdl2](https://user-images.githubusercontent.com/10996250/43047754-02211708-8dfa-11e8-80bc-f126179632d7.PNG)
> Note: This backend is currently in a separate repository at [https://github.com/gas2serra/cldk](https://github.com/gas2serra/cldk). You need to clone it manually somewhere quicklisp can find it.

CLDK (Common Lisp Drawing Kit) is a graphics toolkit written by Alessandro Serra (@gas2serra) which provides low level drawing facilities, Window creation and Input handling. Currently It has CLX and SDL2 backends. CLDK simplifies writing backends for McCLIM. It does all the heavy lifting and a CLDK backend only needs to provide windowing, input and a way to display a raster image.

## Using McCLIM with CLDK

### on Windows
1) Make sure you have a working SBCL (only implementation tested), quicklisp, Emacs and SLIME setup.
2) Get appropriate runtime SDL2 binary from [https://www.libsdl.org/download-2.0.php](https://www.libsdl.org/download-2.0.php). Then move the extracted SDL2.dll to the same folder where `sbcl.exe` is located.
3) Install `DejaVu` fonts. Get it from [http://sourceforge.net/projects/dejavu/files/dejavu/2.37/dejavu-fonts-ttf-2.37.zip](http://sourceforge.net/projects/dejavu/files/dejavu/2.37/dejavu-fonts-ttf-2.37.zip) and put the extracted ttf fonts in `C:\Windows\Fonts\` directory.
4) Clone official [McCLIM](https://github.com/McCLIM/McCLIM) repository in quicklisp's local-projects directory.
5) Clone CLDK from [https://github.com/gas2serra/cldk](https://github.com/gas2serra/cldk) in quicklisp's local-projects direcotry.
6) Run SLIME and enter `(ql:register-local-projects)` to make sure all .asd's get registered.
7) Evaluate following forms at the REPL.
8) `(ql:quickload "mcclim-cldk/sdl2")`.
9) `(ql:quickload "clim-examples")`.
10)
```common-lisp
(let ((clim:*default-server-path '(:sdl2-cldk :cldk-driver :sdl2)))
      (clim-demo:demodemo))
```
11) If everything worked out, you should see McCLIM Demos window.