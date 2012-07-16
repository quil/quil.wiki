##redraw 

**Category**

[[Structure]]

**Arguments**

`[]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`redraw()`

**Docstring**

```text
Executes the code within the draw fn one time. This functions
  allows the program to update the display window only when necessary,
  for example when an event registered by mouse-pressed or
  key-pressed occurs.

  In structuring a program, it only makes sense to call redraw
  within events such as mouse-pressed. This is because redraw does
  not run draw immediately (it only sets a flag that indicates an
  update is needed).

  Calling redraw within draw has no effect because draw is
  continuously called anyway.
```


