##delay-frame 

**Category**

[[Structure]]

**Arguments**

`[freeze-ms]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`delay()`

**Docstring**

```text
Forces the program to stop running for a specified time. Delay
  times are specified in thousandths of a second, therefore the
  function call (delay 3000) will stop the program for three
  seconds. Because the screen is updated only at the end of draw,
  the program may appear to 'freeze', because the screen will not
  update when the delay fn is used. This function has no affect
  inside setup.
```


