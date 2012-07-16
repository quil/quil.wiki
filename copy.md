##copy 

**Category**

[[Image]]

**Subcategory**

[[Pixels]]

**Arguments**

`[[sx1 sy1 sx2 sy2] [dx1 dy1 dx2 dy2]]`
`[img [sx1 sy1 sx2 sy2] [dx1 dy1 dx2 dy2]]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`copy()`

**Docstring**

```text
Copies a region of pixels from the display window to another area
  of the display window and copies a region of pixels from an image
  used as the src-img parameter into the display window. If the source
  and destination regions aren't the same size, it will automatically
  resize the source pixels to fit the specified target region. No
  alpha information is used in the process, however if the source
  image has an alpha channel set, it will be copied as well. 
```


