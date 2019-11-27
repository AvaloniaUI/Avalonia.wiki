Alpha-transparency and blur behind have various support across platform, the support for those features can also be sometimes turned on and off during a singe user session due to various reasons.

So Avalonia should support different transparency *requests* from the application and apply the best matching mode supported by the current platform. The proposed list of requests are:

- `DoNotCare` - window has no preference regarding the transparency, Avalonia is free to choose the best performance mode
- `WantsTransparency` - window needs transparency without blurbehind
- `WantsBlurBehind` - window needs transparency with blurbehind
- `RequiresTransparency` - window *really* needs transparency, Avalonia should use APIs with poor performance like `UpdateLayeredWindow` with GPU->CPU->GPU transfer if necessary. Note, that some platforms will still not provide transparency support even if requested this way.

When application runs on a particular platform and the mode is chosen or changed later, Avalonia should set `Transparency.CurrentMode` attached property on the window to inform it that transparency/blurbehind are enabled. The property should hold a class like this:

```cs
class TransparencyMode
{
    public bool TransparencyEnabled {get;}
    public bool BlurBehindEnabled {get;}
}
```
```


# X11

## Transparency

Transparency works kinda out of the box when one uses ARGB visual. The problem is that the window manager should support compositing and not all of them do. Some window managers like KWin turn off compositing when they see a GPU-intensive application (usually full-screen games) running and keep it disabled even if user has alt-tabbed from said application.

Avalonia should detect if [_NET_WM_CM_Sn](https://specifications.freedesktop.org/wm-spec/latest/ar01s08.html) selection is held by the window manager. `n` is the number of the screen. Since Avalonia only uses one screen, such number should be obtained from `XDefaultScreen`.

When window manager turns composition on or off or when window manager is replaced by another one, Avalonia should track `_NET_WM_CM_Sn` selection ownership by subscribing to `XFixesSelectionNotify` event via `XFixesSelectSelectionInput` function. See `/usr/include/X11/extensions/Xfixes.h` for more details.


## Blur behind

Blur behind is currently supported by KDE and Deepin Linux via setting `_KDE_NET_WM_BLUR_BEHIND_REGION` and `_NET_WM_DEEPIN_BLUR_REGION_ROUNDED` properties.