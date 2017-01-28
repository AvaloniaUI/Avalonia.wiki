This document is terribly outdated, we've decided to just host everything in manually created native views.


On mobile platforms windows are always maximized and don't have usual window decorations. Basically we are given some full-screen surface to render on. In these circumstances implementing full-fledged windowing infrastructure for each platform is too much effort. We are using a simple built-in window manager instead:
![TinyWM](http://i.imgur.com/0ljS4Mx.png)

That approach also allows to simulate mobile UI on desktop platform to simplify debugging, allows us to define custom popup/dialog decorations, etc.