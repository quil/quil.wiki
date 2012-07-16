##text 

**Category**

[[Typography]]

**Subcategory**

[[Loading-&-Displaying]]

**Arguments**

`[s]`
`[s x y]`
`[s x y z]`
`[s x1 y1 x2 y2]`
`[s x1 y1 x2 y2 z]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`text()`

**Docstring**

```text
Draws text to the screen in the position specified by the x and y
  parameters and the optional z parameter. A default font will be used
  unless a font is set with the text-font fn. Change the color of the
  text with the fill fn. The text displays in relation to the
  text-align fn, which gives the option to draw to the left, right, and
  center of the coordinates.

  The x1, y1, x2 and y2 (and optional z) parameters define a
  rectangular area to display within and may only be used with string
  data. For text drawn inside a rectangle, the coordinates are
  interpreted based on the current rect-mode setting.

  Use the text-mode function with the :screen parameter to display text
  in 2D at the surface of the window.
```


