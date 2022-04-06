Note: these writeups are at least 4y old, this needs additional review - McCLIM changed in the meantime. Note that these interpretations are a subject of analysis, not the ground truth :-). Sections are presented in chronological order.

### Repaint protocol by Alastair Bridgewater

Takeouts _[summarized when moving the page -- jd 2022-04-06]_:
- `queue-repaint` function is unnecessary
- `quere-repaint` spec says that after reading repaint event call `handle-event` but far more likely semantics is to call `repaint-sheet`
- `dispatch-repaint` is unspecified function that is mentioned multiple times
- `sheet-mute-repainting-mixin` is specified to define no-op `repaint-sheet`, but should be `handle-repaint`
- `sheet-immediate-repainting-mixin` should probably call `repaint-sheet` than `handle-repaint` (ditto)
  (unless the immediate repaining stuff isn't supposed to repaint (or have?) child sheets?
- suggestion - repainting mixins need to be applied to all sheets (not only mirrored ones) _[I agree! -- jd 2022-04-06]_
- suggestion - when the port draws its own frames then sheets would want to be `immediate-sheet-repainting-mixin` - so they are repainted even when the port is locked
- suggestion (conflicting with the above) - the frame sheet would want to be `sheet-mute-repainting-mixin` if the host is in charge of rendering the actual border _[I don't really get that one, but right now we always render borders ourselves -- jd 2022-04-06]_

Original text:

```
< nyef> Ugh. The CLIM II spec, section 8.4, for the repaint protocol is silly.
< nyef> There's no point to QUEUE-REPAINT. There's repeated mention of a DISPATCH-REPAINT that isn't defined. SHEET-MUTE-REPAINTING-MIXIN is specified to define a do-nothing REPAINT-SHEET method, but almost certainly should be defining a do-nothing HANDLE-REPAINT method instead.
< nyef> And there's a bit in QUEUE-REPAINT saying that a program reading a repaint event should call HANDLE-EVENT with the event region, but the far more likely semantic is for it to call REPAINT-SHEET with the region.
< nyef> Oh, and the IMMEDIATE-REPAINTING-MIXIN should probably be calling REPAINT-SHEET rather than HANDLE-REPAINT.
< nyef> Unless the immediate repainting stuff isn't supposed to repaint (or have?) child sheets?
< nyef> ... And PROCESS-NEXT-EVENT should probably be picking off the WINDOW-REPAINT-EVENTs specifically and dumping them to DISPATCH-REPAINT while it dumps every other event type through DISPATCH-EVENT.
< nyef> There's another thought trying to form here, something about frame sheets wanting to be IMMEDIATE-REPAINTING-MIXIN if they are on a port that draws its own frames, so that even if the application thread is locked the frame at least gets drawn, but that conflicts with the idea that the frame sheet should be a SHEET-MUTE-REPAINTING-MIXIN...
< nyef> ... And the frame sheet would want to be a SHEET-MUTE-REPAINTING-MIXIN if the host is in charge of rendering the actual border (such as on X windows, MS Windows, et cetera), thus bouncing the rendering of the body to the UI thread.
< nyef> ... Do the repainting mixins need to be applied to all sheets, or just mirrored sheets?
< nyef> And I think that my answer is "yes, they do", because REPAINT-SHEET is part of the protocol, REPAINT-SHEET is recursive, and the protocol is implemented by the mixins.
< nyef> (Have to be applied to all sheets, that is.)
```

### Repaint Protocol by Daniel Kochmański [obsolete]

_[I don't vouch for this section, my interpretation has changed in the meantime - correction tbd -- jd 2022-04-06]_

```
< nyef> Ugh. The CLIM II spec, section 8.4, for the repaint protocol is silly.
```

The starting point of these analysis were nyef suggestions. Many were replaced
by a different interpetation yet they were essential to move forward with this.

* dispatch-repaint is not defined (but referenced)

1. McCLIM kludge: we have `*inhibit-dispatch-repaint*` internal flag to avoid
   repeated repaint of children (i.e when we setf sheet-region). We should
   refactor this part to aggregate regions and do one repaint on
   region-union. We should also eradicate dispatch-repaint gf (see below).

2. `dispatch-repaint` is referenced from the protocol classes as something
   specialized to call different method (queue-repaint or handle-repaint)
   depending on the mixin.
  
   Studies of the original silica from CLIM-TOS indicate that `dispatch-event`
   competences were taken by `queue-event` directly at some point of time but
   references were not updated.

   That means that we should update references to `queue-repaint` and change
   `queue-repaint` description to capture this intention. Otherwise
   `queue-repaint` is always a trivial trampoline to `queue-event`.

3. We should specifically emphasize that `queue-repaint` is used to
   programmatically cause repainting. Otherwise user could have an impression
   that process-next-event will always call `queue-repaint` too (while it most
   likely will call `dispatch-event`).

4. `queue-repaint` specification mentions that a program reading repaint event
   should call `handle-event` with the event region. It is more likely that this
   should be `repaint-sheet` (slightly different phrasing).

Given all of the above queue-repaint entry should be updated in the
specification (chapter 8.4.1):

```
queue-repaint sheet repaint-event [generic function]

Programmatically requests that the event repaint-event be dispatched for the
sheet sheet. The program that handles the event will be expected to call
repaint-sheet for the sheet using the repaint region gotten from repaint-event.

ref standard-repainting-mixin
ref immediate-repainting-mixin
ref sheet-mute-repainting-mixin
```

Also entries in 8.4.2 should reference queue-repaint (and not dispatch-repaint).

* SHEET-MUTE-REPAINTING-MIXIN is specified to define a do-nothing REPAINT-SHEET
method, but almost certainly should be defining a do-nothing HANDLE-REPAINT
method instead. Both McCLIM and CLIM-TOS sources are in agreement about that.

* IMMEDIATE-REPAINTING-MIXIN is specified to call HANDLE-REPAINT but it should
be specified to call REPAINT-SHEET.

```
standard-repainting-mixin [class]
Defines a queue-repaint method that calls queue-event.
```

```
immediate-repainting-mixin
Defines a queue-repaint method that calls repaint-sheet.
```

```
sheet-mute-repainting-mixin

Defines a queue-repaint method that calls queue-event, and a method on
handle-repaint that does nothing. This means that its children will be
recursively repainted when the repaint event is handled.
```

Below are remaining nyef notes which I didn't analyze.

```
< nyef> There's another thought trying to form here, something about frame
sheets wanting to be IMMEDIATE-REPAINTING-MIXIN if they are on a port that draws
its own frames, so that even if the application thread is locked the frame at
least gets drawn, but that conflicts with the idea that the frame sheet should
be a SHEET-MUTE-REPAINTING-MIXIN...

< nyef> ... And the frame sheet would want to be a SHEET-MUTE-REPAINTING-MIXIN
if the host is in charge of rendering the actual border (such as on X windows,
MS Windows, et cetera), thus bouncing the rendering of the body to the UI
thread.
```

### Repaint Protocol by Robert Strandth

```
Here is my (Robert Strandh's) analysis of the repaint protocol as
described in the CLIM II specification and as analyzed by Alastair
Bridgewater and Daniel KochmaĹski.

-----------------------------------------------------------------

Section 8.4 in the specification mentions a function DISPATCH-REPAINT
that is not defined anywhere in the specification.  I think this is a
simple omission.  I think it should have a similar role as
DISPATCH-EVENT.  As such, it should be called by PROCESS-NEXT-EVENT
when a repaint event is received.  This analysis corresponds to that
of Alastair Bridgewater:

   < nyef> ... And PROCESS-NEXT-EVENT should probably be picking off
   the WINDOW-REPAINT-EVENTs specifically and dumping them to
   DISPATCH-REPAINT while it dumps every other event type through
   DISPATCH-EVENT.

-----------------------------------------------------------------

Section 8.4.1, in the description of QUEUE-REPAINT says that it calls
HANDLE-EVENT.  I think this is a typo and that it should call
HANDLE-REPAINT.

-----------------------------------------------------------------

Alastair Bridgewater thinks there is no point to the function
QUEUE-REPAINT.  I disagree.  My reading of the specification is that
it allows an implementation to have a separate event queue for repaint
events and that this queue could be handled by a separate thread.
This thread could then also discard events that are subsumed by
following events, and it could merge regions of subsequent events in
order to optimize repaint.

-----------------------------------------------------------------

Alastair Bridgewater writes:

    < nyef> SHEET-MUTE-REPAINTING-MIXIN is specified to define a
    do-nothing REPAINT-SHEET method, but almost certainly should be
    defining a do-nothing HANDLE-REPAINT method instead.

I have no particular opinion about that.  I think the effect would be
the same.

-----------------------------------------------------------------

Alastair Bridgewater writes:

    < nyef> Oh, and the IMMEDIATE-REPAINTING-MIXIN should probably be
    calling REPAINT-SHEET rather than HANDLE-REPAINT.

I think it is preferable to leave it as it is.

-----------------------------------------------------------------

Daniel Kochmański writes:

    McCLIM kludge: we have *inhibit-dispatch-repaint* internal flag to
    avoid repeated repaint of children (i.e when we setf
    sheet-region). We should refactor this part to aggregate regions
    and do one repaint on region-union.

I think this job should be done by the thread that picks event off of
the repaint queue.

-----------------------------------------------------------------

Daniel Kochmański writes:

    We should also eradicate dispatch-repaint gf (see below).

and below:

    Studies of the original silica from CLIM-TOS indicate that
    dispatch-event competences were taken by queue-event directly at
    some point of time but references were not updated. 

I find this surprising because according to the specification
DISPATCH-EVENT does not always call QUEUE-EVENT.  Does that mean that
in CLIM-TOS, QUEUE-EVENT sometimes does not queue the event?  Perhaps
CLIM-TOS decided that all events should be queued?  I think that might
be an unfortunate decision, and it costs very little to have an
indirection through DISPATCH-EVENT, even if that means that in the
current implementation, it always calls QUEUE-EVENT.

    That means that we should update references to queue-repaint and
    change queue-repaint description to capture this
    intention. Otherwise queue-repaint is always a trivial trampoline
    to queue-event.

I disagree.  I think Silica is but one possible implementation and I
think it would be worthwhile to investigate the possibility of having
a separate queue for repaint events.  I don't think QUEUE-EVENT should
always trampoline to QUEUE-EVENT.  And I don't think we should rule
out the possibility that QUEUE-REPAINT queues a repaint event to a
separate repaint queue.  Certainly, we should not modify the
specification to suggest that.
 
-----------------------------------------------------------------

Daniel KochmaĹski writes:

    queue-repaint specification mentions that a program reading
    repaint event should call handle-event with the event region. It
    is more likely that this should be repaint-sheet (slightly
    different phrasing).

I think it should call HANDLE-REPAINT to make the description
symmetrical with QUEUE-EVENT.

-----------------------------------------------------------------

Daniel Kochmański writes:

    queue-repaint sheet repaint-event [generic function]

    Programmatically requests that the event repaint-event be
    dispatched for the sheet sheet. The program that handles the event
    will be expected to call repaint-sheet for the sheet using the
    repaint region gotten from repaint-event.

I think this is an unfortunate phrasing, because it is not defined
what it means to "dispatch the event for the sheet".  The original
phrasing is preferable since it specifically mentions queuing the
repaint event.  And I think we should leave the possibility that
repaint events are queued separately.

```