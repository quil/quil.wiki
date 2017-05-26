#### What is navigation 3D?

Navigation 3D is a Quil [middleware](https://github.com/quil/quil/wiki/Middleware) that enables navigation in 3D space. It simulates shooter-like navigation:  WASD navigation, space button is go up, drag mouse to look around. For obvious reasons it works only with `:p3d` renderer.

#### How to enable Navigation 3D

**Warning:** navigation-3d is based on fun-mode. That means that you have to use fun-mode middleware if you want to enable navigation.  It also means that the sketch should be fun-mode compatible, check article on [fun-mode middleware](https://github.com/quil/quil/wiki/Functional-mode-%28fun-mode%29) for more details.

Add `navigation-3d` after `fun-mode` in `:middleware` vector:

```clojure
(ns my-sketch
  (:require ...
            [quil.middleware :as m]))

(q/defsketch my-sketch
  ...
  :middleware [m/fun-mode m/navigation-3d])
```

#### Control

##### Mouse

Drag mouse to look around. If you don't like pressing mouse button to look around, you can "look-around" action to `mouse-moved` instead of `mouse-dragged`. See "Customization" section below.

##### Keyboard

* w - go forward;
* s - go backward;
* a - strafe left;
* d - strafe right;
* space - go up;
* z - go down, can't bind to ctrl, limitation of Processing;

#### Customization

You can customize the middleware by providing map as `:navigation-3d` option in `defsketch` or `sketch`. You can specify following options in map:

* `:position` - vector of 3 numbers, initial camera position. Default is the same as in [camera](http://quil.info/lights-camera.html#camera).
* `:straight` - vector of 3 numbers, direction you'll be looking at. Default is `[0 0 -1]` (looking down).
* `:up` - vector of 3 numbers, 'up' direction. Default is `[0 1 0]`.
* `:pixels-in-360` - number. This option sets mouse sensitivity. Defines how many pixels you need to move/drag you mouse to rotate 360 degrees. The less the number the more sensitive mouse is. Default is 1000.
* `:step-size` - number, number of pixels to move on each key event. Default is 20.
* `:rotate-on` - keyword, either `:mouse-dragged` or `:mouse-moved`. Specifies on which mouse event camera should rotate. Default is `:mouse-dragged`.

#### Accessing position information

navigation-3d based on fun-mode, so all position-related information is stored in the state map. It means that you can access it in `draw`, `update` or any other handler and modify it. Position information is a map which is stored under `:navigation-3d` key in the state map. The position map consists of 3 values: `:position`, `:straight` and `:up`. See "Customization" section above for description of each value.

#### Example

Here is an ready-to-go example, just copy it and run.
```clojure
(ns example
  (:require [quil.core :as q]
            [quil.middleware :as m]))

; Draws sphere at point [0 0 0] and 6 cubes around it.
; You can fly around this objects using navigation-3d.
; This draw function is fun-mode compatible (it takes state),
; though it's not used here, but we need fun-mode for navigation-3d.
(defn draw [state]
  (q/background 255)
  (q/lights)
  (q/fill 150 100 150)
  (q/sphere 75)
  (doseq [pos [[150 0 0] [-150 0 0]
               [0 150 0] [0 -150 0]
               [0 0 150] [0 0 -150]]]
    (q/with-translation pos
      (q/box 75))))

(q/defsketch my-sketch
  :draw draw
  :size [500 500]
  :renderer :p3d
  ; Enable navigation-3d.
  ; Note: it should be used together with fun-mode.
  :middleware [m/fun-mode m/navigation-3d])
```
The example above is a regular Quil sketch. If you want to run it on ClojureScript, you'll need to add `:include-macros true` to `ns` declaration and specify `:host` parameter in `defsketch`. Check article on [Quil on ClojureScript](https://github.com/quil/quil/wiki/ClojureScript#how-to-translate-regular-quil-sketch-to-clojurescript) for more details.

#### How it works
navigation-3d wraps several handlers such as `setup`, `draw`, `mouse-dragged`, `key-pressed` so it can catch all position-changing events and update the state map. No magic, only a bit of linear algebra to calculate rotations. If you're curious - check [source](https://github.com/quil/quil/blob/d4b66c9a828c616aefa14a78b727a28c59c866cf/src/cljc/quil/middlewares/navigation_3d.cljc).

#### There is a cool feature missing from navigation-3d...
If you have ideas of how to improve it - pull requests are welcome!