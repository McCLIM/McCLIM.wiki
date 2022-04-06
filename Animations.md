McCLIM currently does _not_ help the programmer to make animations. There is an extension for scheduling events, so one could use that as means to achieve the animation, but this is an ad-hoc solution. This page is an invitation to discussion.

### Considerations

- should the animation be handled on the medium output protocol level?
- should the animation be handled on the output record protocol level?
- should output recording participate in animations?
- what if a presentation is animated - update the hit test along with it, or during animation it is not sensitive?
- the api should be declarative or imperative? what api should we provide?

### Prior art

- [SMIL Animations](http://srufaculty.sru.edu/david.dailey/svg/smil_svg.html) declarative, medium output protocol level
- [GTK4 Animations, a strawman proposal](https://discourse.gnome.org/t/gtk4-animations-a-strawman-proposal/239)
- [Android Animation API](https://developer.android.com/training/animation/overview) declarative(?), medium output protocol level

### Ideas

- treat the animation as part of the graphics-state (a common mixin for some records and medium)

  when should it be applied and what should it affect? (transformation, clipping region, designs)

- represent motion as a transformation/dt

  this seems very elegant to me, when I have proof of concept I'll showcase it


  