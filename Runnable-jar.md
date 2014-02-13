So you've created awesome sketch and want to share it with the rest of the world. Unfortunately not everybody **yet** uses clojure and not everybody **yet** has lein installed. But pretty much everyone has JVM on their machine. So let's create runnable jar that can be easily distributed and one can run it by simple double-click without command line hustle. 

Here is instructions how to do it:

1. Add `(:gen-class)` to sketch's namespace declaration.
2. Add `-main` function to sketch's namespace that launches sketch.
  * You should use `sketch` function instead of `defsketch` to run sketch. Latter is good for interactive development and doesn't give any benefits when using in runnable jar.
  * You should pass result `sketch` function to `exit-on-close` function (see example), otherwise jvm won't exit when you close sketch. See [thread](https://groups.google.com/forum/#!topic/clj-processing/eY6FpVYX-XU) for more details.
3. Add `:aot` and `:main` settings to `project.clj`. They should point to namespace with `-main` function.
4. Run `lein uberjar`. It will create jar file with all dependencies included. Example of generated jar: `target/runnable-quil-0.1.0-SNAPSHOT-standalone.jar` 
5. Run `java -jar $YOUR_JAR` or double click on jar file and enjoy your wonderful sketch!

Example of `core.clj`:
```clojure
(ns runnable-quil.core
  (:require [quil.core :refer :all])
  (:gen-class))
 
(defn setup []
  (smooth)
  (frame-rate 1)
  (background 200))
 
(defn draw []
  (stroke (random 255))
  (stroke-weight (random 10))
  (fill (random 255))
 
  (let [diam (random 100)
        x    (random (width))
        y    (random (height))]
    (ellipse x y diam diam)))
 
(defn -main [& args]
  (sketch
    :title "Oh so many grey circles"
    :setup setup
    :draw draw
    :size [323 200]
    :on-close #(System/exit 0)))
```
And here is `project.clj`:
```clojure
(defproject runnable-quil "0.1.0-SNAPSHOT"
  :dependencies [[org.clojure/clojure "1.5.1"]
                 [quil "1.7.0"]]
  :aot [runnable-quil.core]
  :main runnable-quil.core)
```
#### Note

* By default JVM doesn't exit when you sketch is closed, so process is still alive even if you don't see any window, just headless lonely process. To prevent this you can use `:on-close` handler in `sketch` function and pass `#(System/exit 0)` function to it. See `core.clj` example above.
* `runnable-quil.core` should be replaced with your actual namespace.
* If you use resources in your sketch (e.g. images) you should put them to `resources` folder and load them inside `core.clj` via `clojure.java.io/resource` function.