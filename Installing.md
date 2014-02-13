So you want to live program some art do you? Eh? Well, lucky thing that - this is just the place to get you started. First up you need a few things:

* A Computer (a working one is best)
* A JVM - most computers have one of these inside
* Something friendly called [Leiningen](https://github.com/technomancy/leiningen) installed (visit the link to find installation instructions)
* A terminal emulator with a lovely font and pretty colours.

OK, so the first step is to create yourself a new project directory structure. You can do that with `lein new ....`. For example:

```shell
    /Users/sam/demo > lein new my-art
    λ lein new my-art
    Created new project in: /Users/sam/demo/my-art
    Look over project.clj and start coding in my_art/core.cl
```

Now `cd` into your new project dir:

    ∴ /Users/sam/demo/
    λ cd my-art 

Check to see if everything is in order:

    ∴ /Users/sam/demo/my-art
    λ ls
    README      project.clj src         test

Now use your super best editor to modify `project.clj`:

    ∴ /Users/sam/demo/my-art
    λ emacs project.clj 

It should look like this post-modification:

```clojure
(defproject my-art "0.1.0-SNAPSHOT"
  :description "FIXME: write description"
  :url "http://example.com/FIXME"
  :license {:name "Eclipse Public License"
            :url "http://www.eclipse.org/legal/epl-v10.html"}
  :dependencies [ [org.clojure/clojure "1.5.1"]
                  [quil "1.7.0"] ])
```

Next, pull your dependencies:

    ∴ /Users/sam/demo/my-art
    λ lein deps
    Copying 8 files to /Users/sam/tmp/tmp/my-art/lib


Finally, fire up a REPL for coding fun:

 
    ∴ /Users/sam/demo/my-art
    λ lein repl
    REPL started; server listening on localhost port 23467
    user=> (use 'quil.core)
    nil
    user=> (sketch :setup (fn [] (background 20) (ellipse 50 50 80 80)) :title "The moon delights the night")


Behold, your first Quil painting...
