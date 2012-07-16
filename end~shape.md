##end-shape 

**Category**

[[Shape]]

**Subcategory**

[[Vertex]]

**Arguments**

`[]`
`[mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`endShape()`

**Docstring**

```text
May only be called after begin-shape. When end-shape is called,
  all of image data defined since the previous call to begin-shape is
  written into the image buffer. The keyword :close may be passed to
  close the shape (to connect the beginning and the end).
```


