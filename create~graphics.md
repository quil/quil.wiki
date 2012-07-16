##create-graphics 

**Category**

[[Rendering]]

**Arguments**

`[w h renderer]`
`[w h renderer path]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`createGraphics()`

**Docstring**

```text
Creates and returns a new PGraphics object of the types P2D, P3D,
  and JAVA2D. Use this class if you need to draw into an off-screen
  graphics buffer. It's not possible to use create-graphics with
  OPENGL, because it doesn't allow offscreen use. The PDF renderer
  requires the filename parameter. The DXF renderer should not be used
  with create-graphics, it's only built for use with begin-raw and
  end-raw.

  It's important to call any drawing commands between begin-draw and
  end-draw statements. This is also true for any commands that affect
  drawing, such as smooth or colorMode.

  Unlike the main drawing surface which is completely opaque, surfaces
  created with create-graphics can have transparency. This makes it
  possible to draw into a graphics and maintain the alpha channel. By
  using save to write a PNG or TGA file, the transparency of the
  graphics object will be honored. Note that transparency levels are
  binary: pixels are either complete opaque or transparent. For the
  time being (as of release 1.2.1), this means that text characters
  will be opaque blocks. This will be fixed in a future release (Issue
  80).
```


