##### What is middleware?
middleware is a function which takes a map containing options passed to `defsketch` or `sketch` and returns updated map. Simplest middleware which does nothing is `identity` function: it takes a map and returns the map unmodified. Idea is similar to ring middleware. Middleware support was added in Quil 2.1.0.

##### How to use middleware?
To enable middleware you use `:middleware` option for `defsketch` or `sketch`. Suppose that we have `my-middleware` function - our custom middleware which does something. Here how we use it:
```clojure
(q/defsketch my-sketch
  :size [500 500]
  :draw draw
  :middleware [my-middleware])
```
You can see that `:middleware` takes vector of middlewares so you can use multiple middleware at the same time. Middleware `[f g h]` are applied in following order: `(f (g (h options)))`, just like [comp](http://clojuredocs.org/clojure_core/clojure.core/comp).

##### Example of a middelware
Our middleware will draw current frame rate in the top left corner of the screen. Here is the middleware:
```clojure
(ns middleware-example 
  (:require [quil.core :as q]))

(defn show-frame-rate [options]
  (let [; retrieve existing draw function or use empty one if not present
        draw (:draw options (fn []))
        ; updated-draw will replace draw
        updated-draw (fn []
                       (draw) ; call user-provided draw function
                       (q/fill 0)
                       (q/text-num (q/current-frame-rate) 10 10))]
    ; set updated-draw as :draw function
    (assoc options :draw updated-draw)))

(defn setup []
  (q/frame-rate 30)
  (q/color-mode :hsb))

; draw ellipse of random size and random color
(defn draw []
  (q/background 240)
  (let [period 100
        cur (mod (q/frame-count) period)
        angle (q/map-range cur
                           0 period
                           0 q/PI)]
    (q/fill (q/map-range cur 0 period 0 255) 255 255)
    (q/ellipse 100 100
               (* 150 (q/sin angle))
               (* 150 (q/cos angle)))))

(q/defsketch my-sketch
  :size [200 200]
  :setup setup
  :draw draw
  :middleware [show-frame-rate])
```
And result:  
![animation](https://cloud.githubusercontent.com/assets/252053/3263235/8cd68b74-f26f-11e3-9072-f9d41ff08643.gif)  
The middleware is not ideal and it can be improved. For example it overrides `fill` value, it would be better if we store current fill and restore it back after we drew frame rate. But it's another task. 

##### Built-in middleware
You can find all built-in middleware in `quil.middleware` namespace. Here is the list:
* `fun-mode` - introduces [functional mode](https://github.com/quil/quil/wiki/Functional-mode-(fun-mode)).
    
##### Ideas for middleware
* middleware for creating gifs from sketch;
* middleware for supporting 3D "flying": it handles all mouse and keyboard events, camera position and direction. User needs only draw 3D objects and he can "fly" around them.  