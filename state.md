
##state

**Category**

[[State|state-category]]

**Arguments**

`[key]`

**Sketch/UI Thread Only?**

`true`

**Original Processing Method**

`:none`

**Docstring**

```text
Retrieve canvas-specific state by key. Must initially call
  set-state! to store state.

  (set-state! :foo 1)
  (state :foo) ;=> 1
```
