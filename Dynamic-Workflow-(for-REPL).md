So, you've [[Installed Quil|Installing]], played with some of the [examples](https://github.com/quil/quil/tree/master/examples) and want to start making your own art. Problem is, you don't just want to make static things, you want to be able to change stuff on the fly. That's one of the reasons you chose to hack with Quil over the standard Processing interface anyway, right. That, and your appreciation of the parens of course.

My default suggestion for the dynamic modification of Quil illustrations is to use an Editor like Emacs. Perhaps even taking advantage of [Overtone's](http://github.com/overtone/overtone) excellent [Live Programming Emacs Config](https://github.com/overtone/live-coding-emacs). But I understand, Emacs isn't everyone's cup of tea. Too many crazy key combinations and all that jazz. Speaking of jazz, I bet some of the greats would have made for awesome Emacs hackers, but I digress...

Let's assume you're hacking with [Notepad](http://en.wikipedia.org/wiki/Notepad_(software)). I know, I know, that's far too simplistic for _your_ programming needs. But if I can show you how to do it with Notepad, you can do it with whatever swanky tool you happen to be rocking today (and tomorrow).

So, let's get started. First up create a new project using quil template. 

    lein new quil quil-workflow

Now pull in all your deps with `lein deps`. Great, we're now ready to rock. Open up `quil_workflow/core.clj`.

Now, in the project root dir fire up a REPL with `lein repl` and use the core ns:
```clojure
(use 'quil-workflow.core)
```

Now you should see pretty color-changing circle rotating around the screen. Now, let's disable screen clearing on each frame. Modify the `draw` fn in `core.clj` and comment out call to `background` function:

```clojure
; (q/background 240)
```

Now, on the REPL, reload the dynamic ns:

```clojure
(use :reload 'quil-workflow.core)
```

Hey Presto! You should now be seeing the circle leaving trace. Weep with joy! Now, just start hacking about in `core.clj` and reloading the ns for an infinite stream of immediate joys.

