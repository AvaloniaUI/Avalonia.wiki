# Rationale
While working on Avalonia, I have noticed many possible extensibility points. However, we do not currently have an API to assist in extending Avalonia from a 3rd-party library. I feel that it would be very advantageous to have support for extending Avalonia built-in.

# Proposal
Introduce a set of attributes for specific common extensibility points and add an interface that enables easy (and automatic) initialization of Avalonia addons at program startup.

# Windowing and Rendering Subsystem Registration
Currently we hard-code which windowing and rendering subsystems we select based on the operating system in `AppBuilder.UsePlatformDetect`. If other windowing and rendering platforms are created that are more native to a platform (ex. Quartz rendering system on Mac OS X) but are not integrated into core Avalonia, `UsePlatformDetect` will not currently choose that system. Additionally, if someone wants to ship their Avalonia application with Win32, Direct2D, GTK, and Skia rendering systems, then it cannot use `UsePlatformDetect` if it is being used on Linux or OSX because we hard-code in support for Cairo.

I propose adding the following assembly-level attributes to enable auto-loading windowing and rendering platforms:

* `ProvidesWindowingSystem(string name, Type initializationType, string initializationMethod, string platform, int priority)` where `1` is the maximum priority (i.e. native platform)
* `ProvidesRenderingSystem(string name, Type initializationType, string initializationMethod, string platform, int priority [, string RequiresWindowingSystem)` where `1` is the maximum priority (i.e. native platform)

Here are examples for Win32, GTK, and Cairo:

Win32
```csharp
[ProvidesWindowingSystem("Win32", typeof(Win32Platform), "Initialize", "Windows", 1)]
```

GTK
```csharp
[ProvidesWindowingSystem("GTK", typeof(GtkPlatform), "Initialize", "Windows", 2)]
[ProvidesWindowingSystem("GTK", typeof(GtkPlatform), "Initialize", "OSX", 2)]
[ProvidesWindowingSystem("GTK", typeof(GtkPlatform), "Initialize", "Linux", 1)]
```

Cairo
```csharp
[ProvidesRenderingSystem("Cairo", typeof(CairoPlatform), "Initialize", "Windows", 2, RequiresWindowingSystem="GTK")]
[ProvidesRenderingSystem("Cairo", typeof(CairoPlatform), "Initialize", "OSX", 2, RequiresWindowingSystem="GTK")]
[ProvidesRenderingSystem("Cairo", typeof(CairoPlatform), "Initialize", "Linux", 1, RequiresWindowingSystem="GTK")]
```

Then, we could have `AppBuilder.UsePlatformDetect` use the attributes of any assemblies in the directory to decide the most appropriate windowing and rendering subsystems to use.

To avoid inconsistencies in choices of rendering and windowing systems, we can reserve priority values for our first-party windowing systems (1-3 should cover everything we have now).

# 3rd Party Plugins
We can also expose an interface `IAvaloniaModule` that is defined as follows:

```csharp
public interface IAvaloniaModule
{
    void Setup(string windowingSystem, string renderingSystem);
}
```

Any implementations of `IAvaloniaModule` will be automatically loaded and have their `Setup` method called when `AppBuilder` sets up the application. The parameters passed in are the names of the initialized windowing and rendering systems, which can be used in the case that varying implementations are needed depending on the rendering or windowing systems.