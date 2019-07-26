## Graphite shaping support

https://en.wikipedia.org/wiki/Graphite_(SIL)

Most notably it would be hard to replicate spaghetti harfbuzz specification so we could work with that.

## Ideas and suggestions

[Reddit thread](https://www.reddit.com/r/lisp/comments/4xsnfd/road_map_for_mcclim_ask_for_suggestionscomments/)

### lispm
Lead Applications. IMHO an UIMS needs applications which drive the thing forward and helps testing the usability of it. One should be a more traditional GUI application with menus/dialogs/windows/gadgets.

One or more of:

* IDE, see for example: https://github.com/heshrobe/josh-dist/tree/master/clim-env
* Text Editor ( Climacs )
* simple Graphics Editor: ( I have an old commercial one for the Lisp Machine called Illustrate, but not in CLIM)
* simple Presentation Editor (like Powerpoint, Keynote)

Should give an idea:

* how to create and ship applications
* what is an application?
* good looking fonts
* good looking drawing
* good looking dialogs, windows, menus, gadgets, scrollbars
* good looking color schemes
* working drag&drop
* usabilty (doesn't crash, doesn't lock up, doesn't stall, doesn't waste cycles on laptops, good response times, ...)

Extend it to an application framework with a simple 'NULL' application. Such an application has all the basic structure with default implementations/methods/subclasses, but does nothing real. It can be started, though.

* start / stop an application
* default menus / toplevel
* cut/copy/paste/clipboard
* preference dialog
* open/save/close menus + dialogs
* about / help

CLIM 2 also had a test suite application: https://github.com/franzinc/clim2/tree/master/test . I can't remember if McCLIM has one.


### Baggers

Massive agreement with lispm on using lead application to drive development.

Planning what not to do can be as valuable as what to do. Here are a few things I would recommend leaving for now:

* Mobile support
* Native UI support
* 'Advanced' Animation System (making this fast for all combinations of UI element whilst still keeping things like anitialising fast is hard)

All the above would be great to have, and making visible progress doesnt take long. But all can take huge amounts of time, to get right in all cases.

Disclaimer: I work at a company that has implemented all of the above, and my views are just based on my perception of how much work it seemed to take with a fulltime effort with very smart people (Just so I don't sound super vain, I am not one of those folks working on the UI/UX engine)

### IDE for Common Lisp

* https://common-lisp.net/project/climacs/

* https://github.com/robert-strandh/Second-Climacs

* https://github.com/heshrobe/josh-dist/tree/master/clim-env

* https://github.com/fredokun/cl-jupyter

* https://www.cs.cmu.edu/Groups/AI/lang/lisp/gui/clim/clib/0.html (CLIB, see https://dl.acm.org/citation.cfm?id=163116)