##directional-light 

**Category**

[[Lights,-Camera]]

**Subcategory**

[[Lights]]

**Arguments**

`[r g b nx ny nz]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`directionalLight()`

**Docstring**

```text
Adds a directional light. Directional light comes from one
  direction and is stronger when hitting a surface squarely and weaker
  if it hits at a a gentle angle. After hitting a surface, a
  directional lights scatters in all directions. Lights need to be
  included in the draw fn to remain persistent in a looping
  program. Placing them in the setup fn of a looping program will cause
  them to only have an effect the first time through the loop. The
  affect of the r, g, and b parameters is determined by the current
  color mode. The nx, ny, and nz parameters specify the direction the
  light is facing. For example, setting ny to -1 will cause the
  geometry to be lit from below (the light is facing directly upward)
```


