### NOT RELEASED YET

##### What is middleware?
middleware is a function which takes a map containing options passed to `defsketch` or `sketch` and returns updated map. Simplest middleware which does nothing is `identity` function: it takes a map and returns the map unmodified. Idea is similar to ring middleware.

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
  (q/frame-rate 10))

; draw ellipse of random size
(defn draw []
  (q/background 255)
  (q/ellipse 250 250 (rand-int 300) (rand-int 300))

(q/defsketch my-sketch
  :size [500 500]
  :setup setup
  :draw draw
  :middleware [show-frame-rate])
```
If you run the sketch - you'll see frame rate being constantly updated! The middleware is not ideal and it can be improved. For example it overrides `fill` value, it would be better if we store current fill and restore it back after we drew frame rate. But it's another task. 

##### Built-in middleware
You can find all built-in middleware in `quil.middleware` namespace. Here is the list:
* `fun-mode` - introduces [functional mode](https://github.com/quil/quil/wiki/Functional-mode-(fun-mode)).
    
##### Ideas for middleware
* middleware for creating gifs from sketch;
* middleware for supporting 3D "flying": it handles all mouse and keyboard events, camera position and direction. User needs only draw 3D objects and he can "fly" around them.  