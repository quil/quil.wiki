##tint-float 

**Category**

[[Image]]

**Subcategory**

[[Loading-&-Displaying]]

**Arguments**

`[gray]`
`[gray alpha]`
`[r g b]`
`[r g b a]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`tint()`

**Docstring**

```text
Sets the fill value for displaying images. Images can be tinted to
  specified colors or made transparent by setting the alpha.

  To make an image transparent, but not change it's color, use white
  as the tint color and specify an alpha value. For instance,
  tint(255, 128) will make an image 50% transparent (unless
  colorMode() has been used).

  The value for the parameter gray must be less than or equal to the
  current maximum value as specified by colorMode(). The default
  maximum value is 255.

  Also used to control the coloring of textures in 3D.
```


