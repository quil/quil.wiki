##mask-image 

**Category**

[[Image]]

**Subcategory**

[[Loading-&-Displaying]]

**Arguments**

`[img]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`:none`

**Docstring**

```text
Masks part of an image from displaying by loading another image and
  using it as an alpha channel.  This mask image should only contain
  grayscale data, but only the blue color channel is used. The mask
  image needs to be the same size as the image to which it is
  applied.

   This method is useful for creating dynamically generated alpha
   masks.
```


