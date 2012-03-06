##shape 

**Category**
`Shape`

**Subcategory**
`Loading & Displaying`

**Arguments**

`[sh]`
`[sh x y]`
`[sh x y width height]`

**Applet Only?**

`true`

**Original Processing Method**

`shape()`

**Docstring**

```text
Displays shapes to the screen. The shapes must have been loaded
  with load-shape. Processing currently works with SVG shapes
  only. The sh parameter specifies the shape to display and the x and
  y parameters define the location of the shape from its upper-left
  corner. The shape is displayed at its original size unless the width
  and height parameters specify a different size. The shape-mode
  fn changes the way the parameters work. A call to
  (shape-mode :corners), for example, will change the width and height
  parameters to define the x and y values of the opposite corner of
  the shape.

  Note complex shapes may draw awkwardly with P2D, P3D, and
  OPENGL. Those renderers do not yet support shapes that have holes or
  complicated breaks.
```


