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

Here are three takes at the 8.4 chapter "Repaint Protocol" analysis (in order of writing).

* [Alastair Bridgewater's](https://github.com/McCLIM/McCLIM/wiki/8.4-Repaint-Protocol-by-Alastair-Bridgewater)
* [Daniel Kochmański's](https://github.com/McCLIM/McCLIM/wiki/8.4-Repaint-Protocol-by-Daniel-Kochma%C5%84ski)
* [Robert Strandth's](https://github.com/McCLIM/McCLIM/wiki/8.4-Repaint-Protocol-by-Robert-Strandth)

All three interpretations are different and can't be applied simultaneously.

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
