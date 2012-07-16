##set-pixel 

**Category**

[[Image]]

**Subcategory**

[[Pixels]]

**Arguments**

`[x y c]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`set()`

**Docstring**

```text
Changes the color of any pixel in the display window. The x and y
  parameters specify the pixel to change and the color parameter
  specifies the color value. The color parameter is affected by the
  current color mode (the default is RGB values from 0 to 255).

  Setting the color of a single pixel with (set x, y) is easy, but not
  as fast as putting the data directly into pixels[].

  This function ignores imageMode().

  Due to what appears to be a bug in Apple's Java implementation, the
  point() and set() methods are extremely slow in some circumstances
  when used with the default renderer. Using P2D or P3D will fix the
  problem. Grouping many calls to point or set-pixel together can also
  help. (Bug 1094)
```


