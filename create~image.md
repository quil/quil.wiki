##create-image 

**Category**

[[Image]]

**Arguments**

`[w h format]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`createImage()`

**Docstring**

```text
Creates a new PImage (the datatype for storing images). This
  provides a fresh buffer of pixels to play with. Set the size of the
  buffer with the width and height parameters. The format parameter
  defines how the pixels are stored. See the PImage reference for more
  information.

  Be sure to include all three parameters, specifying only the width
  and height (but no format) will produce a strange error.

  Prefer using create-image over initialising new PImage instances
  directly.
```


