# Prerequisites

```
git clone https://github.com/AvaloniaUI/Avalonia.git
cd Avalonia
git submodule update --init --recursive
```

---
# Windows

## Install Visual Studio 2015
* [VS 2015](https://beta.visualstudio.com/downloads/)

## Build
```
Open Avalonia.sln in Visual Studios 2015 or above.
```

---
# Linux

## Install mono (Or MonoDevelop)
```
sudo apt-get install mono-complete
sudo apt-get install referenceassemblies-pcl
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