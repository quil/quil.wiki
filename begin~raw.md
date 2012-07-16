##begin-raw 

**Category**

[[Output]]

**Subcategory**

[[Files]]

**Arguments**

`[raw-gfx]`
`[renderer filename]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`beginRaw()`

**Docstring**

```text
Enables the creation of vectors from 3D data. Requires
  corresponding end-raw command. These commands will grab the shape
  data just before it is rendered to the screen. At this stage, your
  entire scene is nothing but a long list of individual lines and
  triangles. This means that a shape created with sphere method will
  be made up of hundreds of triangles, rather than a single object. Or
  that a multi-segment line shape (such as a curve) will be rendered
  as individual segments.
```


