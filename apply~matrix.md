##apply-matrix 

**Category**

[[Transform]]

**Arguments**

`[n00 n01 n02 n10 n11 n12]`
`[n00 n01 n02 n03 n10 n11 n12 n13 n20 n21 n22 n23 n30 n31 n32 n33]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`applyMatrix()`

**Docstring**

```text
Multiplies the current matrix by the one specified through the
  parameters. This is very slow because it will try to calculate the
  inverse of the transform, so avoid it whenever possible. The
  equivalent function in OpenGL is glMultMatrix().
```


