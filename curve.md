##curve 

**Category**

[[Shape]]

**Subcategory**

[[Curves]]

**Arguments**

`[x1 y1 x2 y2 x3 y3 x4 y4]`
`[x1 y1 z1 x2 y2 z2 x3 y3 z3 x4 y4 z4]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`curve()`

**Docstring**

```text
Draws a curved line on the screen. The first and second parameters
  specify the beginning control point and the last two parameters
  specify the ending control point. The middle parameters specify the
  start and stop of the curve. Longer curves can be created by putting
  a series of curve fns together or using curve-vertex. An additional
  fn called curve-tightness provides control for the visual quality of
  the curve. The curve fn is an implementation of Catmull-Rom
  splines.
```


