# X11

## Transparency

Transparency works kinda out of the box when one uses ARGB visual. The problem is that the window manager should support compositing and not all of them do. Some window managers like KWin turn off compositing when they see a GPU-intensive application (usually full-screen games) running and keep it disabled even if user has alt-tabbed from said application.

Avalonia should detect if [_NET_WM_CM_Sn](https://specifications.freedesktop.org/wm-spec/latest/ar01s08.html) selection is held by the window manager. `n` is the number of the screen. Since Avalonia only uses one screen, such number should be obtained from `XDefaultScreen`.

When window manager turns composition on or off or when window manager is replaced by another one, Avalonia should track `_NET_WM_CM_Sn` selection ownership by subscribing to `XFixesSelectionNotify` event via `XFixesSelectSelectionInput` function. See `/usr/include/X11/extensions/Xfixes.h` for more details.


## Blur behind

Blur behind is currently supported by KDE and Deepin Linux via setting `_KDE_NET_WM_BLUR_BEHIND_REGION` and `_NET_WM_DEEPIN_BLUR_REGION_ROUNDED` properties.