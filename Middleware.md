### NOT RELEASED YET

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
  (let [; retrieve existing draw function or use empty one if not present
        draw (:draw options (fn []))
        ; updated draw first calls draw and then draw current-frame rate on a screen
        updated-draw (fn []
                       (draw)
                       ; make fill black so we can see text
                       (fill 0)
                       (text-num (current-frame-rate) 10 10))]
    ; set updated-draw as :draw function
    (assoc options :draw updated-draw)))
```
And here how we use it:
```clojure
(defsketch my-sketch
  :size [500 500]
  :draw draw
  :middleware [show-frame-rate])
```
If you run - you'll see repeatedly updated frame rate! Though our middleware is not ideal and it can be improved. For example it overrides `fill` value, it would be better if we store current fill and restore it back after we drew frame rate. 

##### Built-in middleware
You can find all built-in middleware in `src/quil/middleware.clj` file/namespace. Here is the list:
* `fun-mode` - introduces functional mode
    
##### Ideas for middleware
* middleware for creating gifs from sketch;
* middleware for supporting 3D "flying": it handles all mouse and keyboard events, coordinates. User needs only draw 3D objects and he can "fly" around them.  