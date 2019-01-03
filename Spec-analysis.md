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
