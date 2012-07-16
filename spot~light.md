##spot-light 

**Category**

[[Lights,-Camera]]

**Subcategory**

[[Lights]]

**Arguments**

`[r g b x y z nx ny nz angle concentration]`
`[[r g b] [x y z] [nx ny nz] angle concentration]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`spotLight()`

**Docstring**

```text
Adds a spot light. Lights need to be included in the draw to
  remain persistent in a looping program. Placing them in the setup
  of a looping program will cause them to only have an effect the
  first time through the loop. The affect of the r, g, and b
  parameters is determined by the current color mode. The x, y, and z
  parameters specify the position of the light and nx, ny, nz specify
  the direction or light. The angle parameter affects angle of the
  spotlight cone.
```


