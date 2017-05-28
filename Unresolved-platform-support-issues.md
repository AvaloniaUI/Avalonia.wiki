## GTK
On linux window resize is *async*. For now we have some workarounds for that, but autosize is still wonky

## OSX

- OS X has a concept of "live resize" (animated window resize). Application is supposed to draw something of low quality if it can't keep proper FPS
- OS X has application-modal and window-modal dialogs. We currently support only application modal ones