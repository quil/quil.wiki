##ellipse-mode 

**Category**

[[Shape]]

**Subcategory**

[[Attributes]]

**Arguments**

`[mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`ellipseMode()`

**Docstring**

```text
Modifies the origin of the ellispse according to the specified mode:

  :center  - specifies the location of the ellipse as
             the center of the shape. (Default).
  :radius  - similar to center, but the width and height parameters to
             ellipse specify the radius of the ellipse, rather than the
             diameter.
  :corner  - draws the shape from the upper-left corner of its bounding
             box.
  :corners - uses the four parameters to ellipse to set two opposing
             corners of the ellipse's bounding box.
```


