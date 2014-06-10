##### What is functional mode?
Functional mode (fun-mode) is a quil middleware which introduces functional style to quil. Initially quil had no special approaches to deal with state: you simply modified some atom inside `draw` function and used new value as current state. `fun-mode` tries to fix it by making state explicit and handling it for you.

##### What does fun-mode do?
Fun-mode changes semantics of all handler functions like `setup`, `draw`, `mouse-click`, `mouse-wheel`, etc. Here are the changes:
* Value returned from `setup` function is used as initual state now. Thus you should not use `set-state!` inside `setup` function because it will be called by the middleware.
* New `update` function is introduced. `update` is a pure function, which takes old state and returns new state. It will be called before `draw` on each frame except the first one.
* `draw` function now takes state as argument and draws the passed state. Value returned from `draw` is ignored. `draw` function ideally should not have any side effects beside drawing. 
* All other handlers like mouse and keyboard handlers take one or two arguments now. First argument is old state. Most handlers receive additional second argument - event object. In mouse events it is mouse position, in keyboard - key pressed. See detailed events description below. Value returned from handler is used as a new state. Handlers are similar to `update` function: they should be pure functions which transform state.

##### How to enable fun-mode?
To enable fun-mode do following:
* Update all you functions as described above to take and return arguments.
* Add `quil.middleware/fun-mode` as middleware:
```clojure
(ns my-sketch
  (:require [quil.core :refer :all]
            [quil.middleware :refer [fun-mode]]))

...

(defsketch fun-sketch
  ...
  :middleware [fun-mode])
```

##### Signature of handlers in fun-mode:

|name|signature|
|-------|---------|
| setup | (fn []) -> initial-state |
| update | (fn [old-state])-> new-state |
| draw  | (fn [state]) |
| focus-gained | (fn [old-state]) -> new-state |
| focus-lost | (fn [old-state]) -> new-state |
| mouse-entered | (fn [old-state {:keys [:x :y]}]) -> new-state |


##### How does fun-mode work?
It is a quil middleware which uses only public functions from quil.core. Take a look at sources: 
