Checkout this blog post for up to date details: https://avaloniaui.net/Blog/avalonia-platform-support-why-it-s-simple,ca378b03-fb47-4c34-a347-182acaa43d05


_____________
Outdated:


The idea is to split portable (core) and platform-specific (subsystem) code into separate assemblies/packages.

![diagram](https://i.imgur.com/IshsVKx.png)

Also see a bit outdated documentation [here](http://avaloniaui.github.io/spec/architecture.html)

We have subsystems for:

#### Various .NET Runtimes
The approach for scanning assemblies, threading, etc is a bit different for .NETFX/Mono, .NET Core and Xamarin platforms
#### Rendering
Rendering subsystem should provide an implementation of [IDrawingContextImpl](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Visuals/Platform/IDrawingContextImpl.cs) and means to obtain one for a <i>surface</i>. Surface might be a Win32 window handle (needed for Direct2D), GDK drawable or a [framebuffer abstraction](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Controls/Platform/Surfaces/IFramebufferPlatformSurface.cs) that provides a [region of unmanaged memory](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Visuals/Platform/ILockedFramebuffer.cs) for rendering. It's planned to add opengl-context based surface to be consumed by Skia backend.

#### Windowing
While providing various services for handing the event loop, loading cursors and icons, the main task of windowing subsystems is to provide the means to get something on screen. For that we have a concept of *TopLevels* - controls, that are intended to be a widget hierarchy root that's displayed on screen.
![toplevels](https://camo.githubusercontent.com/eaf1cbd5b3451c8f9957254632a2be44cc3da41b/68747470733a2f2f692e696d6775722e636f6d2f546f6578437a6f2e706e67)

- `TopLevel` class represents a square region of the screen that has some size and can accept user input and provides *surfaces* to be consumed by rendering subsystem. 
- `WindowBase` is a desktop-like window that can also be moved and resized on demand.
- `Window` is a desktop window with title, decorations and buttons
- `EmbeddableRoot` is intended to be embedded in other UI toolkits, so it also support some focus management
