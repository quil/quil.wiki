##bezier-vertex 

**Category**

[[Shape]]

**Subcategory**

[[Vertex]]

**Arguments**

`[cx1 cy1 cx2 cy2 x y]`
`[cx1 cy1 cz1 cx2 cy2 cz2 x y z]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`bezierVertex()`

**Docstring**

```text
Specifies vertex coordinates for Bezier curves. Each call to
  bezier-vertex defines the position of two control points and one
  anchor point of a Bezier curve, adding a new segment to a line or
  shape. The first time bezier-vertex is used within a begin-shape
  call, it must be prefaced with a call to vertex to set the first
  anchor point. This function must be used between begin-shape and
  end-shape and only when there is no parameter specified to
  begin-shape.
```


