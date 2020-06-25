# Prerequisites

```
git clone https://github.com/AvaloniaUI/Avalonia.git
cd Avalonia
git submodule update --init --recursive
```

---
# .NET Core (Windows, Linux and macOS)

## Install .NET Core
* [.NET Core - All Supported OS's](https://www.microsoft.com/net/core)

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
* [Visual Studio 2019](https://www.visualstudio.com/en/downloads/)

## Build
```
Open Avalonia.sln in Visual Studios 2019 or above.
```

---
# Linux

## Install external dependencies
```
sudo apt-get install castxml
```
  