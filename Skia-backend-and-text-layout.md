With Direct2D and Cairo backends we are using pre-existing native layout engines that we can't use for Skia. Skia itself doesn't provide any means to layout text properly.

Our only option is to take HarfBuzz, get text shaping from there and implement text layout support on top of it.

Useful links:

http://mces.blogspot.ru/2009/11/pango-vs-harfbuzz.html
http://www.manpagez.com/html/harfbuzz/harfbuzz-1.0.3/hello-harfbuzz.php