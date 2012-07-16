##texture-mode 

**Category**

[[Shape]]

**Subcategory**

[[Vertex]]

**Arguments**

`[mode]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`textureMode()`

**Docstring**

```text
Sets the coordinate space for texture mapping. There are two
  options, :image and :normalized.

  :image refers to the actual coordinates of the image and :normalized
  refers to a normalized space of values ranging from 0 to 1. The
  default mode is :image. In :image, if an image is 100 x 200 pixels,
  mapping the image onto the entire size of a quad would require the
  points (0,0) (0,100) (100,200) (0,200). The same mapping in
  NORMAL_SPACE is (0,0) (0,1) (1,1) (0,1).
```


