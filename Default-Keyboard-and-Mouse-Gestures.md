# Standard gesture names

* `:abort :keyboard (#\c :control)`
* `:clear-input :keyboard (#\u :control)`
* `:complete :keyboard (:tab)`
* `:help :keyboard (#\/ :control)`
* `:possibilities :keyboard (#\? :control)`

* `:select :pointer-button-press (:left)`
* `:describe :pointer-button-press (:middle)`
* `:menu :pointer-button-press (:right)`
* `:edit :pointer-button-press (:left :meta)`
* `:delete :pointer-button-press (:middle :shift)`

Activation gestures:

* `:newline :keyboard (#\newline)`
* `:return :keyboard (#\return)`

Command delimiter:

* `:keyboard (#\space)`

# Global

* `:describe-presentation :pointer-button-press (:left :super)`
* `:literal-expression :pointer-button-press (:left :meta)`

# textual-dialog

* Exit ("OK" button) `:keystroke (#\[ :control)` or `(#\ENTER :meta)`
* Abort ("Cancel" button) `:keystroke (#\] :control)` or `(#\g :control)`
* Next `:keystroke (#\n :meta)`
* Previous `:keystroke (#\p :meta)`

# Clim debugger
* `:more    :keyboard (#\m :meta)`
* `:prev    :keyboard (#\p :meta)`
* `:next    :keyboard (#\n :meta)`
* `:exit    :keyboard (#\q :meta)`
* `:eval    :keyboard (#\e :meta)`
* `:toggle  :keyboard #\tab`
