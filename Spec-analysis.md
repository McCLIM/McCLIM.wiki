This page contains reasoning about the spec and conclusions. It may lead to
updating the specification bundled with McCLIM source code and to reaffirm
interpretation, emphasize corner cases and such. Please keep it at least loosely
sorted by chapter number (chapters should be listed directly below the title so
it is easy to scope the spec, the earliest chapter in the list is a sorting
key).

### Input protocol queue and stream input buffer
* 8.1 Input Protocol
* 22.2 Extended Input Streams

**write me** In essence: sheet-event-queue is not the same thing as its
input-buffer (former is a push-pop queue while and latter is a vector with fill
pointer), this is an important distinction if we want to have uniform event
processing model and for usable gadgets which are also CLIM streams. This is
just the conclusion – we need to write the "why" part.

### Repaint protocol analysis

* 8.4 Repaint Protocol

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
Defines a queue-repaint method that calls handle-repaint.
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
