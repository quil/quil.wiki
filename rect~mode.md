##rect-mode 

**Category**

[[Shape]]

**Subcategory**

[[Attributes]]

**Arguments**

`[mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`rectMode()`

**Docstring**

```text
Modifies the location from which rectangles draw. The default mode
  is :corner. Available modes are:


  :corner  - Specifies the location to be the upper left corner of the
             shape and uses the third and fourth parameters of rect to
             specify the width and height.

  :corners - Uses the first and second parameters of rect to set the
             location of one corner and uses the third and fourth
             parameters to set the opposite corner.

  :center  - Draws the image from its center point and uses the third
             and forth parameters of rect to specify the image's width
             and height.

  :radius  - Draws the image from its center point and uses the third
             and forth parameters of rect() to specify half of the
             image's width and height.
```


