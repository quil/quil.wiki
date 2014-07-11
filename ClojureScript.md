This description of the specific implementation Quil on ClojureScript. If you don't used ClojureScript previously look at the follow links:

1. ClojureScript: https://github.com/clojure/clojurescript
2. cljsbuild Leiningen plugin: https://github.com/emezeske/lein-cljsbuild
3. CljX Leiningen plugin: https://github.com/lynaghk/cljx
4. JavaScript libraries in ClojureScript: http://lukevanderhart.com/2011/09/30/using-javascript-and-clojurescript.html

And keep in the mind that _ClojureScript code translated to JavaScript outside the browser_.

We try to save maximal compatibility between Clojure and ClojureScript versions of Quil. But it impossible now.
You can see list of supported (in ClojureScript version) functions on this page: https://github.com/quil/quil/wiki/List-of-available-functions-in-ClojureScript

### ```defsketch``` macro

The main thing in Quil it's ```defsketch``` macro. Therefore consider the main differences in this macro between Clojure and ClojureScript versions.

The key point is that we must store own sketch in canvas element of html page. This canvas element is described using ```id``` field. This means that ClojureScript sketch has to store information about this ```id```. Use ```:host``` properties for it:

```Clojure
(defsketch my-sketch-definition
  :host "canvas-id"
  :draw draw
  :size [300 300])
```

If ```:host``` properties not defined then Quil using **sketch name** for searching canvas element by ```id```. In previous example sketch name is ```my-sketch-definition```.

Currently you can use the follow properties for ```defsketch``` macro in ClojureScript:

1. ```:host```
2. ```:features```
3. ```:setup```
4. ```:draw```
5. ```:size```
6. ```:renderer```
7. ```:key-pressed```, ```:key-released```, ```:key-typed```
8. ```:mouse-clicked```, ```:mouse-dragged```, ```:mouse-moved```, ```:mouse-pressed```, ```:mouse-released```, ```:mouse-exited```, ```:mouse-entered```
9. ```:middleware``` with middlewares ```fun-mode``` and ```navigation_3d```
10. ```:features``` with one option ```:no-start```. If you set sketch option ```:no-start``` then sketch not initialized when html page loaded.

### ```with-sketch``` macro

For call some code in sketch environment from html page you can use ```with-sketch``` macro.
In code wrapped in ```with-sketch``` you can call any Quill functions. For [example](https://github.com/Norgat/quil-cljs-examples/blob/master/src/quil_cljs_examples/circles.cljs#L9):

```Clojure
(defn ^:export clean-sketch []
  (with-sketch (q/get-sketch-by-id host)
    (q/background 255)))
```

```with-sketch``` macro defined only for ClojureScript Quil code. It's useful for controlling sketch outside from sketch code.

### ClojureScript limitations

ClojureScript have a few important limitations:

1. You can't use ```:refer :all``` or ```(:use some-ns-name)``` in ```ns``` form. Only ```(:require [some-ns :only [refers-list]])``` or ```(:require [some-ns :as ns-alias])``` available;
2. You must use ```(:require-macros [some-ns :only [imported-macros-list]])``` in ```ns``` from;
3. You can't define macroses in cljs files. Macroses can be defined only in clj files.

If you have not worked with ClojureScript before carefully read the links at the beginning of the page.

#### ClojureScript and Clojure versions in project.clj

In [0.0-2261](https://github.com/clojure/clojurescript/blob/master/changes.md#00-2261) version of ClojureScript support of Clojure less than 1.6.0 is dropped.

This means that you must use ClojureScript 0.0-2261+ and Clojure 1.6.0+ or ClojureScript 0.0-2234 or less and Clojure 1.5.1 (we not test Quil for previous versions of Clojure).


### Leiningen template for ClojureScript Quil project

You can use quil-cljs Leiningen template for making project from scratch:

```lein new quil-cljs hello-quil-on-clojurescript```

In project subdir ```src``` you have ClojureScript with sketch example.
In project subdir ```web``` you have host html page for that sketch and (in ```js``` subdir) ```processing-1.4.8.js``` library.

```processing-1.4.8.js``` library used as rendering backend of Quil on ClojureScript. You can replate ```processing-1.4.8.js``` to [```processing.min.js```](http://processingjs.org/download/) for production. 

For running sketch you must run ```lein compile``` command and open ```web/index.html``` after that.

### Advanced compilation of Quil ClojureScript project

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

### Ways to run sketch

#### Simple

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

You can use it in the development process or in you fully developed sites.

#### Advanced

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

You can use this approach for embedding sketches to some blog platforms (which allow you to edit raw html of post).

#### Manual

If you want to have all control to you sketches you must use ```quil.core/sketch``` function to create sketch. Look at the source code for investigate how to do it:

1. Realization of ```defsketch``` macro: https://github.com/Norgat/quil/blob/cljs/src/cljs/quil/sketch.clj#L8
2. Sketch initialization on page load: 
    1. https://github.com/Norgat/quil/blob/cljs/src/cljs/quil/sketch.cljs#L110
    2. https://github.com/Norgat/quil/blob/cljs/src/cljs/quil/sketch.cljs#L103
3. ```sketch``` realization: https://github.com/Norgat/quil/blob/cljs/src/cljs/quil/sketch.cljs#L77