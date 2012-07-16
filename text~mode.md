##text-mode 

**Category**

[[Typography]]

**Subcategory**

[[Attributes]]

**Arguments**

`[mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`textMode()`

**Docstring**

```text
Sets the way text draws to the screen - available modes
  are :model, :shape and :screen

  In the default configuration (the :model mode), it's possible to
  rotate, scale, and place letters in two and three dimensional space.

  Changing to :screen mode draws letters directly to the front of the
  window and greatly increases rendering quality and speed when used
  with the P2D and P3D renderers. :screen with OPENGL and JAVA2D (the
  default) renderers will generally be slower, though pixel accurate
  with P2D and P3D. With :screen, the letters draw at the actual size
  of the font (in pixels) and therefore calls to text-size will not
  affect the size of the letters. To create a font at the size you
  desire, use create-font. When using :screen, any z-coordinate passed
  to a text command will be ignored, because your computer screen
  is...flat!

  The :shape mode draws text using the the glyph outlines of
  individual characters rather than as textures. This mode is only
  only supported with the PDF and OPENGL renderer settings. With the
  PDF renderer, you must specify the :shape text-mode before any other
  drawing occurs. If the outlines are not available, then
  :shape will be ignored and :model will be used instead.

  The :shape option in OPENGL mode can be combined with begin-raw to
  write vector-accurate text to 2D and 3D output files, for instance
  DXF or PDF. :shape is not currently optimized for OPENGL, so if
  recording shape data, use :model until you're ready to capture the
  geometry with begin-raw.
```


