##shape-mode 

**Category**

[[Shape]]

**Subcategory**

[[Loading-&-Displaying]]

**Arguments**

`[mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`shapeMode()`

**Docstring**

```text
Modifies the location from which shapes draw. Available modes are
  :corner, :corners and :center. Default is :corner.

  :corner  - specifies the location to be the upper left corner of the
             shape and uses the third and fourth parameters of shape
             to specify the width and height.

  :corners - uses the first and second parameters of shape to set
             the location of one corner and uses the third and fourth
             parameters to set the opposite corner.

  :center  - draws the shape from its center point and uses the third
             and forth parameters of shape to specify the width and
             height. 
```


