##image 

**Category**
`Image`

**Subcategory**
`Loading & Displaying`

**Arguments**

`[img x y]`
`[img x y c d]`
`[img x y c d u1 v1 u2 v2]`

**Applet Only?**

`true`

**Original Processing Method**

`image()`

**Docstring**

```text
Displays images to the screen. Processing currently works with GIF,
  JPEG, and Targa images. The color of an image may be modified with
  the tint function and if a GIF has transparency, it will maintain
  its transparency. The img parameter specifies the image to display
  and the x and y parameters define the location of the image from its
  upper-left corner. The image is displayed at its original size
  unless the width and height parameters specify a different size. The
  image-mode fn changes the way the parameters work. A call to
  (image-mode :corners) will change the width and height parameters to
  define the x and y values of the opposite corner of the image.

  Starting with release 0124, when using the default (JAVA2D)
  renderer, smooth will also improve image quality of resized
  images.
```


