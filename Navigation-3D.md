#### What is navigation 3D?

Navigation 3D (`navigation-3d`) is Quil middleware that enables navigation in 3D space. It simulates shooter-like navigation:  WASD navigation, space is go up, drag mouse to look around. For obvious reasons it works only with `:p3d` renderer.

#### How to enable Navigation 3D

**Warning:** navigation-3d is based on [fun-mode](https://github.com/quil/quil/wiki/Functional-mode-%28fun-mode%29). That means that you have you to use fun-mode middleware if you want to enable navigation. 

Add `navigation-3d` middleware after `fun-mode` middleware:

```clojure
(ns my-sketch
  (:require ...
            [quil.middleware :as m]))

(q/defsketch my-sketch
  ...
  :middleware [m/fun-mode m/navigation-3d])
```
Once again, don't forget to put `fun-mode` before `navigation-3d` middleware in the vector. Also that means that the sketch should be fun-mode-compatible. 

#### Control

##### Mouse

Drag mouse to look around. You can change settings to bind
mouse-moved instead of mouse-dragged to look around. See
customization info below.

##### Keyboard

* w - go forward
* s - go backward
* a - strafe left
* d - strafe right
* space - go up
* z - go down, can't bind to ctrl, limitation of Processing

#### Customization

You can customize the middleware by providing map as `:navigation-3d` option in `defsketch`/`sketch`. You can specify following options in map:

* `:position` - vector of 3 numbers, initial camera position. Default is the same as in [camera](http://quil.info/lights-camera.html#camera).
* `:straight` - vector of 3 numbers, direction you'll be looking at. Default is `[0 0 -1]` (looking down).
* `:up` - vector of 3 numbers, 'up' direction. Default is `[0 1 0]`.
* `:pixels-in-360` - number. This option sets mouse sensitivity. Defines how many pixels you need to move/drag you mouse to rotate 360 degrees. The less the number the more sensitive mouse is. Default is 1000.
* `:step-size` - number, number of pixels to move on each key event. Default is 20.
* `:rotate-on` - keyword, either `:mouse-dragged` or `:mouse-moved`. Specifies on which mouse event camera should rotate. Default is `:mouse-dragged`.

#### Accessing positions information

navigation-3d based on fun-mode, so all position-related information is stored in the state map. It means that you can access it in `draw`, `update` or any other handler and modify it if you need to. Position information is a map which is stored under `:navigation-3d` key in the state map. The position map consists of
3 values: `:position`, `:straight` and `:up`. See \"Customization\" section above for description of each value.

#### How it works
navigation-3d wraps several handlers such as `setup`, `draw`, `mouse-dragged`, `key-pressed` so it can catch all position-changing events and update the state map. In `:draw` navigation-3d simply calls `camera`, passing values based on on current position and then calls user provided `draw`. If you're curious - check [sources](https://github.com/quil/quil/blob/master/src/cljx/quil/middlewares/navigation_3d.cljx).

#### There is a cool feature missing from navigation-3d...
If you have ideas of how to improve it - pull requests are welcome!