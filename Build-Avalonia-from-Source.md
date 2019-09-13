# Prerequisites

```
git clone https://github.com/AvaloniaUI/Avalonia.git
cd Avalonia
git submodule update --init --recursive
```

---
# .NET Core (Windows, Linux and OSX)

## Install .NET Core
* [.NET Core - Windows - Visual Studio 2017](https://www.microsoft.com/net/core#windowsvs2017)
* [.NET Core - Windows - Command Line](https://www.microsoft.com/net/core#windowscmd)
* [.NET Core - Linux - Ubuntu](https://www.microsoft.com/net/core#linuxubuntu)
* [.NET Core - macOS 10.11 or higher](https://www.microsoft.com/net/core#macos)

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

---
# Windows

## Install Visual Studio 2017
* [VS 2017](https://www.visualstudio.com/pl/downloads/)

## Build
```
Open Avalonia.sln in Visual Studios 2017 or above.
```

---
# Linux

## Install mono (Or MonoDevelop)
```
sudo apt-get install mono-complete
sudo apt-get install referenceassemblies-pcl
```

## Install external dependencies
```
sudo apt-get install castxml ttf-mscorefonts-installer
```

## Restore NuGet packages (Not needed in MD 6.1 or above)
```
mkdir -p .nuget
wget -O .nuget/nuget.exe https://dist.nuget.org/win-x86-commandline/latest/nuget.exe
mono .nuget/nuget.exe restore Avalonia.mono.sln
```

## Build
```
Open Avalonia.sln in MonoDevelop 5.10 or above and set "Configuration" to "Mono".
Or: xbuild /p:Configuration=Release Avalonia.sln
```

---
# OSX

## Install Xamarin Studio or MonoDevelop
* [Xamarin Studio](https://www.xamarin.com/platform)
* [MonoDevelop](http://www.monodevelop.com/download/)

## Restore NuGet packages (Not needed in XS/MD 6.1 or above)
```
mkdir -p .nuget
curl "https://dist.nuget.org/win-x86-commandline/latest/nuget.exe" -o ".nuget/nuget.exe"
mono .nuget/nuget.exe restore Avalonia.mono.sln
```

## Build
```
Open Avalonia.sln in MonoDevelop 6.0 or above and set "Configuration" to "Mono".
Or: xbuild /p:Configuration=Release Avalonia.sln
```