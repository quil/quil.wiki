Easy and powerful way to play and work with Quil is to use [LightTable](http://www.lighttable.com/).

Start by creating a new project with leiningen

    lein new quil-workflow

Then start the LightTable, go to

    File → Open Folder → select quil-workflow

You can now view the project folder via the workspace navigator, opened by

    View → Workspace

Open the project.clj file and add the quil dependency by making it look like this

```clojure
(defproject quil-workflow "1.0.0-SNAPSHOT"
  :dependencies [[org.clojure/clojure "1.6.0"]
                 [quil "2.2.0"]])
```

Open the core.clj file and make it look like this

```clojure
(ns quil-workflow.core
  (:require [quil.core :as q]))

(defn setup []
  (q/smooth)
  (q/frame-rate 1)
  (q/background 200))

(defn draw []
  (q/stroke (q/random 255))
  (q/stroke-weight (q/random 10))
  (q/fill (q/random 255))

  (let [diam (q/random 100)
        x    (q/random (q/width))
        y    (q/random (q/height))]
    (q/ellipse x y diam diam)))

(q/defsketch example                
  :title "Oh so many grey circles"
  :setup setup           
  :draw draw              
  :size [320 200])  
```

Now press Ctrl+Shift+Enter. LightTable will spawn a Clojure process, update the dependencies and connect to it. After a while you will see some nice grey circles popping around the screen.

Let's add some color to the already running sketch by changing the first line of the draw function to
```clojure
(q/stroke (q/random 255) (q/random 255) (q/random 255))
```
Now press Ctrl+Enter. This will cause LightTable to change the definition of the draw function, so all of the following circles will be nicely colored.

Nice part of this workflow is that you only need to reload the parts that have actually changed without restarting the whole sketch.