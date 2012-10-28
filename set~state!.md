##set-state! 

**Category**

[[State|state-category]]

**Arguments**

`[& state-vals]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`:none`

**Docstring**

```text
Set canvas-specific state. May only be called once (ideally in the
  setup fn).  Subsequent calls have no effect.

  Example:
  (set-state! :foo 1 :bar (atom true) :baz (/ (width) 2))
```


