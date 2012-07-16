##load-pixels 

**Category**

[[Image]]

**Subcategory**

[[Pixels]]

**Arguments**

`[]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`loadPixels()`

**Docstring**

```text
Loads the pixel data for the display window into the pixels[]
  array. This function must always be called before reading from or
  writing to pixels.

  Certain renderers may or may not seem to require load-pixels or
  update-pixels. However, the rule is that any time you want to
  manipulate the pixels array, you must first call load-pixels, and
  after changes have been made, call updatePixels. Even if the
  renderer may not seem to use this function in the current Processing
  release, this will always be subject to change.
```


