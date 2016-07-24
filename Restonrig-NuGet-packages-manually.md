To restore `Avalonia.sln` NuGet packages manually run the following commands in the solution root directory.

# Linux

```
mkdir -p .nuget
wget -O .nuget/nuget.exe https://dist.nuget.org/win-x86-commandline/latest/nuget.exe
mono .nuget/nuget.exe restore Avalonia.sln
```

# OSX

```
mkdir -p .nuget
curl "https://dist.nuget.org/win-x86-commandline/latest/nuget.exe" -o ".nuget/nuget.exe"
mono .nuget/nuget.exe restore Avalonia.sln
```