# Prerequisites

```
git clone https://github.com/AvaloniaUI/Avalonia.git
cd Avalonia
git submodule update --init --recursive
```

---
# .NET Core (Windows, Linux and macOS)

## Install .NET Core
* [.NET Core - All Supported OS's](https://linkify.me/A2dP68D)

## Build
```
cd samples/ControlCatalog.NetCore
dotnet restore
dotnet build
```

## Run
```
cd samples/ControlCatalog.NetCore
dotnet restore
dotnet run
```

# Special Requirements

# Windows

## Install Visual Studio
* [Visual Studio 2019](https://linkify.me/S6xaKm3)

## Build
```
Open Avalonia.sln in Visual Studios 2019 or above.
```

---
# OSX

The native interop layer requires code generation, this can be triggered by:
`./build.sh --target CompileNative`
  