# Linux

## Install mono

```
sudo apt-get install mono-complete
sudo apt-get install referenceassemblies-pcl
```

## Restore NuGet packages

```
mkdir -p .nuget
wget -O .nuget/nuget.exe https://dist.nuget.org/win-x86-commandline/latest/nuget.exe
mono .nuget/nuget.exe restore Avalonia.mono.sln
```

## Build Release configuration

```
xbuild /p:Configuration=Release Avalonia.mono.sln
```

# OSX

## Install Xamarin Studio or MonoDevelop

* [Xamarin Studio](https://www.xamarin.com/platform)
* [MonoDevelop](http://www.monodevelop.com/download/)

## Restore NuGet packages

```
mkdir -p .nuget
curl "https://dist.nuget.org/win-x86-commandline/latest/nuget.exe" -o ".nuget/nuget.exe"
mono .nuget/nuget.exe restore Avalonia.mono.sln
```

## Build Release configuration

```
xbuild /p:Configuration=Release Avalonia.mono.sln
```