Quil supports middleware similar to ring middleware if you familiar with it. 

##### What is middleware?
middleware is a function which takes a map containing options passed to `defsketch` or `sketch` and returns updated map. Simplest middleware which does nothing is `identity` function: it takes a map and returns the map unmodified.

##### How to use middleware?
To enable some middleware you use `:middleware` option for `defsketch` or `sketch`. Suppose that we have `my-middleware` function which is our own custom middleware which does ... something. Here how we use it:
```clojure
(defsketch my-sketch
  :size [500 500]
  :draw draw
  :middleware [my-middleware])
```
You can see that `:middleware` takes vector of middlewares so you can use multiple middleware at the same time. In what order will they be applied? Suppose we have `:middleware [f g h]`, then middleware will be applied in following order: `(f (g (h options)))`, just like [comp](http://clojuredocs.org/clojure_core/clojure.core/comp).

##### Example of simple middelware
Our simple middleware will add current frame rate in the top left corner of the screen. Here is the middleware:
```clojure
(defn show-frame-rate [options]
  (let [draw (:draw options (fn []))
        updated-draw (fn []
                       (draw)
                       (fill 0)
                       (text-num (current-frame-rate) 10 10))]
    (assoc options :draw updated-draw)))
```
    