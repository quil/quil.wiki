##pop-matrix 

**Category**

[[Transform]]

**Arguments**

`[]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`popMatrix()`

**Docstring**

```text
Pops the current transformation matrix off the matrix
  stack. Understanding pushing and popping requires understanding the
  concept of a matrix stack. The push-matrix fn saves the current
  coordinate system to the stack and pop-matrix restores the prior
  coordinate system. push-matrix and pop-matrix are used in conjuction
  with the other transformation methods and may be embedded to control
  the scope of the transformations.
```


