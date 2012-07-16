##begin-record 

**Category**

[[Output]]

**Subcategory**

[[Files]]

**Arguments**

`[renderer filename]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`beginRecord()`

**Docstring**

```text
Opens a new file and all subsequent drawing functions are echoed to
  this file as well as the display window. The begin-record fn
  requires two parameters, the first is the renderer and the second is
  the file name. This function is always used with end-record to stop
  the recording process and close the file.

  Note that begin-record will only pick up any settings that happen
  after it has been called. For instance, if you call text-font
  before begin-record, then that font will not be set for the file
  that you're recording to.
```


