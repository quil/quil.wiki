[How to create runnable jar](#how-to-create-runnable-jar)  
[How to disable exit behaviour on esc button](#How-to-disable-exit-behaviour-on-esc-button)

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
