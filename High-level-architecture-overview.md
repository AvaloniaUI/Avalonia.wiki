The idea is to split portable (core) and platform-specific (subsystem) code into separate assemblies/packages.

![diagram](https://i.imgur.com/IshsVKx.png)

Also see a bit outdated documentation [here](http://avaloniaui.github.io/spec/architecture.html)

We have subsystems for:

- Various .NET Runtimes. The approach for scanning assemblies, threading, etc is a bit different for .NETFX/Mono, .NET Core and Xamarin platforms
- Rendering. Rendering subsystem should provide an implementation of [IDrawingContextImpl](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Visuals/Platform/IDrawingContextImpl.cs) and means to obtain one for a <i>surface</i>. Surface might be a Win32 window handle (needed for Direct2D), GDK drawable of a [framebuffer abstraction](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Controls/Platform/Surfaces/IFramebufferPlatformSurface.cs) that provides a [region of unmanaged memory](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Visuals/Platform/ILockedFramebuffer.cs) for rendering.