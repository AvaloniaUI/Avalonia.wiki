With Direct2D and Cairo backends we are using pre-existing native layout engines that we can't use for Skia. Skia itself doesn't provide any means to layout text properly.

Our only option is to take HarfBuzz, get text shaping from there and implement text layout support on top of it.

We also need to investigate if Static/Dynamic/BoringLayout classes from Android could be ported and used.

Useful links:

http://www.manpagez.com/html/harfbuzz/harfbuzz-1.0.3/pt01.php

http://mces.blogspot.ru/2009/11/pango-vs-harfbuzz.html

https://www.chromium.org/developers/design-documents/rendertext

2K line monsters from Moonlight that don't seem to use pango
https://github.com/mono/moon/blob/master/src/textlayout.cpp
https://github.com/mono/moon/blob/master/src/richtextlayout.cpp