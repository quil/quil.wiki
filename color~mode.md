##color-mode 

**Category**

[[Color]]

**Subcategory**

[[Creating-&-Reading]]

**Arguments**

`[mode]`
`[mode max]`
`[mode max-x max-y max-z]`
`[mode max-x max-y max-z max-a]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`colorMode()`

**Docstring**

```text
Changes the way Processing interprets color data. Available modes
  are :rgb and :hsb.By default, the parameters for fill, stroke,
  background, and color are defined by values between 0 and 255 using
  the :rgb color model. The color-mode fn is used to change the
  numerical range used for specifying colors and to switch color
  systems. For example, calling
  (color-mode :rgb 1.0) will specify that values are specified between
  0 and 1. The limits for defining colors are altered by setting the
  parameters range1, range2, range3, and range 4.
```


