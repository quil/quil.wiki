##frame-rate 

**Category**

[[Environment]]

**Arguments**

`[new-rate]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`frameRate()`

**Docstring**

```text
Specifies a new target framerate (number of frames to be displayed every
  second). If the processor is not fast enough to maintain the
  specified rate, it will not be achieved. For example, the function
  call (frame-rate 30) will attempt to refresh 30 times a second. It
  is recommended to set the frame rate within setup. The default rate
  is 60 frames per second.
```


