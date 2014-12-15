[How to create runnable jar](#how-to-create-runnable-jar)  
[How to disable exit behaviour on esc button](#how-to-disable-exit-behaviour-on-esc-button)  
[How to close sketch programmatically from outside](#how-to-close-sketch-programmatically-from-outside)  
[I cannot see sketch on OS X](#i-cannot-see-sketch-on-os-x)

##### How to create runnable jar
[Tutorial on runnable jars in Quil](https://github.com/quil/quil/wiki/Runnable-jar)

##### How to disable exit behaviour on esc button
By default Quil closes sketches when esc button is pressed. To disable it we should change applet field that holds currently pressed key to 0 (or any other button except esc). It should be done from inside `key-pressed` handler. Example:
```clojure
(defn key-pressed []
  (when (= 27 (q/key-code)) ; 27 is escape key.
    ; Preventing esc from closing the sketch by setting current key to 0.
    (set! (.key (quil.applet/current-applet)) (char 0))))
 
(q/defsketch my-sketch
  ...
  :key-pressed key-pressed)
```

##### How to close sketch programmatically from outside
Sometimes you might need to close sketch programmatically. For example sketch is a part of a system in Stuart Sierra's [Component](https://github.com/stuartsierra/component). Quil provides [`exit`](http://quil.info/api/structure#exit) function but it works only from `draw` or other handlers. So it doesn't go with outside world very well. You can use internal `quil.applet/applet-close` function instead:
```clojure
(defsketch my-sketch
  ...)

; Time to close.
(quil.applet/applet-close my-sketch)
```

##### I cannot see sketch on OS X
When you launch sketch on OS X in some cases it is created behind your current window which is terminal or IDE. If the current window is fullscreen the chance is high that you won't see the sketch. As a workaround you can quit fullscreen. If you have ideas how to bring the sketch to front programmatically - please share.
