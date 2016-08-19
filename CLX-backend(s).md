## CLXv2

CLXv2 backend created by @gas2serra can mirror all, some or none (except the top-level pane) sheets:

```common-lisp
(let ((clim:*default-server-path*  '(:clxv2 :mirroring :all-basic-panes)))
    (CLIM-DEMO:DEMODEMO))

(let ((clim:*default-server-path*  '(:clxv2 :host ""
                       :protocol :unix
                       :display-id 0
                       :mirroring :gadgets)))
    (CLIM-DEMO:DEMODEMO))

(let ((clim:*default-server-path*  '(:clxv2 :host ""
                       :protocol :unix
                       :display-id 0
                       :mirroring :none)))
    (CLIM-DEMO:DEMODEMO))
```