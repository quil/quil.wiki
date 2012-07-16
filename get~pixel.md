##get-pixel 

**Category**

[[Image]]

**Subcategory**

[[Pixels]]

**Arguments**

`[]`
`[x y]`
`[x y w h]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`get()`

**Docstring**

```text
Reads the color of any pixel or grabs a section of an image. If no
  parameters are specified, the entire image is returned. Get the
  value of one pixel by specifying an x,y coordinate. Get a section of
  the display window by specifying an additional width and height
  parameter. If the pixel requested is outside of the image window,
  black is returned. The numbers returned are scaled according to the
  current color ranges, but only RGB values are returned by this
  function. For example, even though you may have drawn a shape with
  colorMode(HSB), the numbers returned will be in RGB.

  Getting the color of a single pixel with (get x y) is easy, but not
  as fast as grabbing the data directly using the pixels fn.
```


