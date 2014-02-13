So you want to live program some art do you? Eh? Well, lucky thing that - this is just the place to get you started. First up you need a few things:

* A Computer (a working one is best)
* A JVM - most computers have one of these inside
* Something friendly called [Leiningen](https://github.com/technomancy/leiningen) installed (visit the link to find installation instructions)
* A terminal emulator with a lovely font and pretty colours.

OK, so the first step is to create yourself a new project directory structure. You can do that with `lein new ....`. For example:

```text
/Users/sam/demo $ lein new my-art
Generating a project called my-art based on the 'default' template.
To see other templates (app, lein plugin, etc), try `lein help new`.
```

Now `cd` into your new project dir:
```text
/Users/sam/demo/ $ cd my-art
```

Check to see if everything is in order:
```text
/Users/sam/demo/my-art $ ls
doc  LICENSE  project.clj  README.md  resources  src  test
```

Now use your super best editor to modify `project.clj`:
```text
/Users/sam/demo/my-art $ emacs project.clj
```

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
```text
/Users/sam/demo/my-art $ lein deps
Retrieving quil/quil/1.7.0/quil-1.7.0.pom from clojars
Retrieving quil/quil/1.7.0/quil-1.7.0.jar from clojars
```

Finally, fire up a REPL for coding fun:

 ```text
/Users/sam/demo/my-art $ lein repl
nREPL server started on port 54408 on host 127.0.0.1
...
user=> (use 'quil.core)
nil
user=> (sketch :setup (fn [] (background 20) (ellipse 50 50 80 80)) :title "The moon delights the night")
```
Behold, your first Quil painting...
