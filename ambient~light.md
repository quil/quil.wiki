##ambient-light 

**Category**

[[Lights,-Camera]]

**Subcategory**

[[Lights]]

**Arguments**

`[red green blue]`
`[red green blue x y z]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`ambientLight()`

**Docstring**

```text
Adds an ambient light. Ambient light doesn't come from a specific direction,
   the rays have light have bounced around so much that objects are
   evenly lit from all sides. Ambient lights are almost always used in
   combination with other types of lights. Lights need to be included
   in the draw to remain persistent in a looping program. Placing them
   in the setup of a looping program will cause them to only have an
   effect the first time through the loop. The effect of the
   parameters is determined by the current color mode.
```


