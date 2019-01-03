### Default text style and the style inheritance

* 10.1 Medium Components
* 11.1 Text Styles
* 11.2 Text Style Binding Forms

First an foremost: `*DEFAULT-TEXT-STYLE*` is a constant so it **can't** be
modified. Fact that McCLIM allows that is the implementation quirk (not a
feature). This constant is used as a default value for medium-default-textstyle
(if none is specified when it is created). medium-default-text-style is
setf-able. Name is in earmuffs and that is a bit misleading.

We should either change the name to `+DEFAULT-TEXT-STYLE+` or change the
specification and declare it being a special variable. I'm in favour of
declaring it a variable.  This way we could influence created mediums when we
start a frame by dynamically binding it in `RUN-FRAME-TOP-LEVEL`
scope. Otherwise it is cumbersome to create sheet's medium with a specific
initarg (via `MAKE-MEDIUM`).

`with-text-{style,family,face}` temporarily binds medium's text-style (or one of
its components) to a value specified by the programmer. In other words they are
used for temporal augumentation of medium-text-style.

`make-text-style` should fill NIL components from medium-draw-text (and if there
are such - other text-operating medium methods), definetely not upfront because
otherwise there would be no need to this medium component protocol whatsoever.

### Section 8.4, for the repaint protocol is silly.

> redact this into more intelligible input
```
< nyef> Ugh. The CLIM II spec, section 8.4, for the repaint protocol
is silly.

< nyef> There's no point to QUEUE-REPAINT. There's repeated mention of
a DISPATCH-REPAINT that isn't defined. SHEET-MUTE-REPAINTING-MIXIN is
specified to define a do-nothing REPAINT-SHEET method, but almost
certainly should be defining a do-nothing HANDLE-REPAINT method
instead.

< nyef> And there's a bit in QUEUE-REPAINT saying that a program
reading a repaint event should call HANDLE-EVENT with the event
region, but the far more likely semantic is for it to call
REPAINT-SHEET with the region.

< nyef> Oh, and the IMMEDIATE-REPAINTING-MIXIN should probably be
calling REPAINT-SHEET rather than HANDLE-REPAINT.

< nyef> Unless the immediate repainting stuff isn't supposed to
repaint (or have?) child sheets?

< nyef> ... And PROCESS-NEXT-EVENT should probably be picking off the
WINDOW-REPAINT-EVENTs specifically and dumping them to
DISPATCH-REPAINT while it dumps every other event type through
DISPATCH-EVENT.

< nyef> There's another thought trying to form here, something about
frame sheets wanting to be IMMEDIATE-REPAINTING-MIXIN if they are on a
port that draws its own frames, so that even if the application thread
is locked the frame at least gets drawn, but that conflicts with the
idea that the frame sheet should be a SHEET-MUTE-REPAINTING-MIXIN...

< nyef> ... And the frame sheet would want to be a
SHEET-MUTE-REPAINTING-MIXIN if the host is in charge of rendering the
actual border (such as on X windows, MS Windows, et cetera), thus
bouncing the rendering of the body to the UI thread.

< nyef> ... Do the repainting mixins need to be applied to all sheets, or just mirrored sheets?

< nyef> And I think that my answer is "yes, they do", because REPAINT-SHEET is part of the protocol, REPAINT-SHEET is recursive, and the protocol is implemented by the mixins.

< nyef> (Have to be applied to all sheets, that is.)
```
