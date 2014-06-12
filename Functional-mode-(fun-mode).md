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
Some handlers take additional parameter - event. Example of an event will be provided below each handler.

**setup**: (fn []) -> initial-state  
**update**: (fn [old-state]) -> new-state  
**draw**: (fn [old-state])  
**focus-gained**: (fn [old-state]) -> new-state  
**focus-lost**: (fn [old-state]) -> new-state  
**mouse-entered**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20}
```
**mouse-exited**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20}
```
**mouse-pressed**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20 
 :button :left ; possible values are :left, :right, :middle
}
```
**mouse-released**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20}
```
**mouse-clicked**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20 
 :button :left ; possible values are :left, :right, :middle
}
```
**mouse-moved**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20 
 :p-x 5 :p-y 10 ; p-x and p-y are previous mouse position
}
```
**mouse-dragged**: (fn [old-state event]) -> new-state  
```clojure
{:x 10 :y 20 
 :p-x 5 :p-y 10 ; p-x and p-y are previous mouse position
 :button :left ; possible values are :left, :right, :middle
}
```
**mouse-wheel**: (fn [old-state event]) -> new-state  
event is a number, either 1 or -1  
**key-pressed**: (fn [old-state event]) -> new-state  
```clojure
{:key :c      ; might be nil, see quil.core/key-as-keyword
 :key-code 67 ; see quil.core/key-code
 :raw-key \c  ; see quil.core/raw-key
}
```
**key-released**: (fn [old-state]) -> new-state  
**key-typed**: (fn [old-state event]) -> new-state  
```clojure
{:key :c      ; might be nil, see quil.core/key-as-keyword
 :key-code 67 ; see quil.core/key-code
 :raw-key \c  ; see quil.core/raw-key
}
```
**on-close**: (fn [old-state])  

##### How does fun-mode work?
It is a quil middleware which uses only public functions from quil.core. Take a look at [fun_mode.clj](https://github.com/quil/quil/blob/master/src/quil/middleware/fun_mode.clj).

##### Example
Here is a sketch that uses fun-mode. The idea of the sketch is to draw a circle which follows mouse movement. It expands on every frame and shrinks when mouse is moved. 
```clojure
(ns clojuresandox.core
  (:require [quil.core :as q]
            [quil.middleware :refer [fun-mode]]))

(def min-r 10)

(defn setup []
  ; initial state
  {:x 0 :y 0 :r min-r})

(defn update [state]
  ; increase radius of the circle by 1 on each frame
  (update-in state [:r] inc))

(defn draw [state]
  (q/background 255)
  (q/ellipse (:x state) (:y state) (:r state) (:r state)))

; decrease radius by 1 but not less than min-r
(defn shrink [r]
  (max min-r (dec r)))

(defn mouse-moved [state event]
  (-> state
      ; set circle position to mouse position
      (assoc :x (:x event) :y (:y event))
      ; decrease radius
      (update-in [:r] shrink)))

(q/defsketch example
  :size [200 200]
  :setup setup
  :draw draw
  :update update
  :mouse-moved mouse-moved
  :middleware [fun-mode])


