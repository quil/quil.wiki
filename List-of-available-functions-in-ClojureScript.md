Quil on ClojureScript based on [Processing.js](http://processingjs.org/).
Current supported version of Processing.js is 1.4.8.

### List of available functions

This is a list of available Quil functions with their prototypes from [Processing.js](http://processingjs.org/reference/).

#### Structure

* ```draw()``` as ```quil.core/draw```
* ```exit()``` as ```quil.core/exit```
* ```loop()``` as ```quil.core/start-loop```
* ```noLoop()``` as ```quil.core/no-loop```
* ```popStyle()``` as ```quil.core/pop-style```
* ```redraw()``` as ```quil.core/redraw```
* ```setup()``` as ```:setup``` parameter of ```quil.core/defsketch```
* ```size()``` as ```:size``` parameter of ```quil.core/defsketch```

#### Environment

* ```cursor()``` as ```quil.core/cursor```
* ```focused``` as ```quil.core/focused```
* ```frameCount``` as ```quil.core/frame-count```
* ```frameRate()``` as ```quil.core/frame-rate```
* ```frameRate``` as ```quil.core/current-frame-rate```
* ```height``` as ```quil.core/height```
* ```noCursor()``` as ```quil.core/no-cursor```
* ```width``` as ```quil.core/width```

#### Shape

##### 2D Primitives

* ```arc()``` as ```quil.core/arc```
* ```ellipse()``` as ```quil.core/ellipse```
* ```line()``` as ```quil.core/line```
* ```point()``` as ```quil.core/point```
* ```quad()``` as ```quil.core/quad```
* ```rect()``` as ```quil.core/rect```
* ```triangle()``` as ```quil.core/triangle```

##### Curves

* ```bezier()``` as ```quil.core/bezier```
* ```bezierDetail()``` as ```quil.core/bezier-detail```
* ```bezierPoint()``` as ```quil.core/bezier-point```
* ```bezierTangent()``` as ```quil.core/bezier-tangent```
* ```curve()``` as ```quil.core/curve```
* ```curveDetail()``` as ```quil.core/curve-detail```
* ```curvePoint()``` as ```quil.core/curve-point```
* ```curveTangent()``` as ```quil.core/curve-tangent```
* ```curveTightness()``` as ```quil.core/curve-tightness```