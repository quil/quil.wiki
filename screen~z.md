##screen-z 

**Category**

[[Lights,-Camera]]

**Subcategory**

[[Coordinates]]

**Arguments**

`[x y z]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`screenZ()`

**Docstring**

```text
Given an x, y, z coordinate, returns its z value.
   This value can be used to determine if an x, y, z coordinate is in
   front or in back of another (x, y, z) coordinate. The units are
   based on how the zbuffer is set up, and don't relate to anything
   'real'. They're only useful for in comparison to another value
   obtained from screen-z, or directly out of the zbuffer
```


