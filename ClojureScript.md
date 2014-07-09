Short plan:

1. How to define sketch on ClojureScript. Diffs with Clojure version:
    1. defsketch unique options; [d]
    2. List of available Quil functions in ClojureScript;
    3. List of available middlewares in ClojureScript; [d]
    4. Differences in ns declaration. [d]
2. quil-cljs Leiningen template for quick start; [d]
3. Production level:
    1. Advanced compilation; [d]
    2. Processing.min.js; [d]
    3. Ways to integrate sketch in html page. [d]

# defsketch macro

The main thing in Quil it's defsketch macros. Therefore describe the main differences in the macro in the ClojureScript version.

The key point is that we must store own sketch in canvas element of html page. This canvas element is described using id field. This means that ClojureScript sketch has to store information about this id. You can use :host properties for it:

```Clojure
(defsketch my-sketch-definition
  :host "canvas-id"
  :draw draw
  :size [300 300])
```

If :host properties not defined then Quil using sketch name for searching canvas element by id.

Currently you can use the follow properties for defsketch macro in ClojureScript:

1. :host
2. :features
3. :setup
4. :draw
5. :size
6. :renderer
7. :key-pressed, :key-released, :key-typed
8. :mouse-clicked, :mouse-dragged, :mouse-moved, :mouse-pressed, :mouse-released, :mouse-exited, :mouse-entered
9. :middleware with middlewares fun-mode and navigation_3d
10. :features with one option :no-start. If you set sketch option ":no-start" then sketch not started when html page loaded.

# ClojureScript limitations

ClojureScript have a few important limitations:

1. You can't use ```:refer :all``` or ```(:use some-ns-name)``` in ```ns``` form. Only ```(:require [some-ns :only [refers-list]])``` or ```(:require [some-ns :as ns-alias])``` available;
2. You must use ```(:require-macros [some-ns :only [imported-macros-list]])``` in ```ns``` from;
3. You can't define macroses in cljs files. Macroses can be defined only in clj files.


# Leiningen template for ClojureScript Quil project

You can use quil-cljs Leiningen template for making project from scratch:

```lein new quil-cljs hello-quil-on-clojurescript```

In project subdir ```src``` you have ClojureScript with sketch example.
In project subdir ```web``` you have host html page for that sketch and (in ```js``` subdir) ```processing-1.4.8.js``` library.

```processing-1.4.8.js``` library used as rendering backend of Quil on ClojureScript. You can replate ```processing-1.4.8.js``` to [```processing.min.js```](http://processingjs.org/download/) for production. 

For running sketch you must run ```lein compile``` command and open ```web/index.html``` after that.

# Advanced compilation of Quil ClojureScript project

For minimize size of generated JavaScript code you must use ```:advanced``` parameter for cljsbuild. But Processing.js not supported Google Closure compiler. This means that we must include it as extern library and provide (for Google Closure JavaScript compiler) objects and functions declarations description in special JS file.

Processing.js API description included in Quil and you can just connect it:

```Clojure
:cljsbuild
{:builds [{:source-paths ["src"]
           :jar false
           :compiler
          {:output-to "web/js/main.js"
           :externs ["externs/processing-externs.js"]
           :optimizations :advanced
           :pretty-print true}}]})
```

# Ways to run sketch

## Simple

You can use leiningen template and autostart feature for integrate sketch to page.

HTML example:

```html
<html>
<head>
	<title>hello</title>
	<script type="text/javascript" src="js/processing-1.4.8.js"></script>
	<script type="text/javascript" src="js/main.js"></script>
</head>
<body>
	<canvas id="hello"></canvas>
</body>
</html>
```

Sketch code:

```Clojure
(ns hello.core
	(:require [quil.core :as q])
	(:use-macros [quil.core :only [defsketch]]))

(defn draw []
	(q/background 255)
	(q/fill 0)
	(q/ellipse 56 46 55 55))

(defsketch hello
	:draw draw
	:host "hello"
	:size [300 300])
```

In this case you can just run ```lein compile``` and open you html page in browser. And sketch automatically started when html page loaded.

## Advanced

This method based on ```:features [:no-start]``` ```defsketch``` option.

Suppose you have the following code:

```Clojure
(ns hello.core
	(:require [quil.core :as q])
	(:use-macros [quil.core :only [defsketch]]))

(defn draw []
	(q/background 255)
	(q/fill 0)
	(q/ellipse 56 46 55 55))

(defsketch hello
	:draw draw
	:host "hello"
	:features [:no-start]
	:size [300 300])
```

For running this sketch you must call ```(hello.core/hello)``` from ClojureScript or ```hello.core.hello()``` from JavaScript. Look at the following code:

```html
<html>
<head>
	<title>hello</title>
	<script type="text/javascript" src="js/processing-1.4.8.js"></script>
	<script type="text/javascript" src="js/main.js"></script>
</head>
<body>
	<canvas id="hello"></canvas>
	<button onclick="hello.core.hello()">Reload image</button>
</body>
</html>
```

If the button is pressed - the sketch starts.

## Manual

If you want to have all control to you sketches you must use ```quil.core/sketch``` function to create sketch. Look at the source code for investigate how to do it.