##cursor 

**Category**

[[Environment]]

**Arguments**

`[]`
`[cursor-mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`cursor()`

**Docstring**

```text
Sets the cursor to a predefined symbol, an image, or makes it
  visible if already hidden. If you are trying to set an image as the
  cursor, it is recommended to make the size 16x16 or 32x32 pixels.
  The values for parameters x and y must be less than the dimensions
  of the image.

  Available modes: :arrow, :cross, :hand, :move, :text, :wait

  Setting or hiding the cursor generally does not work with 'Present'
  mode (when running full-screen).

  See cursor-image for specifying a generic image as the cursor
  symbol.
```


