##update-pixels 

**Category**

[[Image]]

**Subcategory**

[[Pixels]]

**Arguments**

`[]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`updatePixels()`

**Docstring**

```text
Updates the display window with the data in the pixels array. Use
  in conjunction with load-pixels. If you're only reading pixels from
  the array, there's no need to call update-pixels unless there are
  changes.

  Certain renderers may or may not seem to require load-pixels or
  update-pixels. However, the rule is that any time you want to
  manipulate the pixels array, you must first call load-pixels, and
  after changes have been made, call update-pixels. Even if the
  renderer may not seem to use this function in the current Processing
  release, this will always be subject to change.
```


