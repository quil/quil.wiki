So, you've [[Installed Quil|Installing]], played with some of the [examples](https://github.com/quil/quil/tree/master/examples) and want to start making your own art. Problem is, you don't just want to make static things, you want to be able to change stuff on the fly. That's one of the reasons you chose to hack with Quil over the standard Processing interface anyway, right. That, and your appreciation of the parens of course.

My default suggestion for the dynamic modification of Quil illustrations is to use an Editor like Emacs. Perhaps even taking advantage of [Overtone's](http://github.com/overtone/overtone) excellent [Live Programming Emacs Config](https://github.com/overtone/live-coding-emacs). But I understand, Emacs isn't everyone's cup of tea. Too many crazy key combinations and all that jazz. Speaking of jazz, I bet some of the greats would have made for awesome Emacs hackers, but I digress...

Let's assume you're hacking with [Notepad](http://en.wikipedia.org/wiki/Notepad_(software)). I know, I know, that's far too simplistic for _your_ programming needs. But if I can show you how to do it with Notepad, you can do it with whatever swanky tool you happen to be rocking today (and tomorrow).

So, let's get started. First up create a new project...

    ∴ /Users/sam/demo
    λ lein new quil-workflow
    Created new project in: /Users/sam/demo/quil-workflow
    Look over project.clj and start coding in quil_workflow/core.clj

Open notepad and edit `project.clj`. It should look as follows:

    (defproject quil-workflow "1.0.0-SNAPSHOT"
      :description "FIXME: write description"
      :dependencies [[org.clojure/clojure "1.3.0"]
                     [quil "1.0.0-SNAPSHOT"]])

Now pull in all your deps with `lein deps`. Great, we're now ready to rock. Open up `quil_workflow/core.clj` and make it look as follows:

    (ns quil-workflow.core
      (:use [quil core applet])
      (:require [quil-workflow.dynamic :as dynamic]))
    
    (defapplet example                
      :title "Oh so many grey circles"
      :setup dynamic/setup           
      :draw dynamic/draw              
      :size [323 200])                

Now, create a new file `quil_workflow/dynamic.clj` and make it look as follows:

    (ns quil-workflow.dynamic
      (:use [quil core applet]))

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

Notice how we took the example from the [README](https://github.com/quil/quil/blob/master/README.md) and split it over two files `core.clj` and `dynamic.clj`. 

Now, in the project root dir fire up a REPL with `lein repl` and use the core ns:

    (use 'quil-workflow.core)

Now you should see pretty grey circles appearing slowly on the screen. Now, let's remove our monochrome glasses and add some brilliant COLOUR! Modify the `draw` fn in `dynamic.clj` so that the call to `stroke` looks as follows:

     (stroke (random 255) (random 255) (random 255))

Now, on the REPL, reload the dynamic ns:

    (use :reload 'quil-workflow.dynamic)

Hey Presto! You should now be seeing coloured circles appear in your Quil illustration. Weep with joy! Now, just start hacking about in `dynamic.clj` and reloading the ns for an infinite stream of immediate joys.

