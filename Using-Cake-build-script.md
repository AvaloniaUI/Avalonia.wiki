# Local Builds

You can run Cake script locally using `NetCoreOnly` platform (skips mobile and windows only stuff):
```
./build.ps1 -Target "Package" -Platform "NetCoreOnly" -Configuration "Release"
```
```
./build.sh --target "Package" --platform "NetCoreOnly" --configuration "Release"
```
or run without dependencies (creates only .NET Core packages):
```
./build.ps1 -Target "Create-NuGet-Packages-Impl" -Platform "NetCoreOnly" -Configuration "Release"
```
```
./build.sh --target "Create-NuGet-Packages-Impl" --platform "NetCoreOnly" --configuration "Release"
```
or to create all packages also without any dependencies:
```
./build.ps1 -Target "Create-NuGet-Packages-Impl" -Configuration "Release"
```

When you run `*-Impl` task you may need to create artifacts folders or run `Clean-Impl` task first. 

The `Build-Impl` task usually needs to be run before creating NuGet packages by running `Build-Impl` or building directly from VS.

# CI Builds

Examples of CI command-line arguments for Cake script:
```
.\build.ps1 -Target "AppVeyor" -Configuration "Release"
```
```
./build.sh --target "Travis" --platform "NetCoreOnly" --configuration "Release"
```

# Available Tasks

The following `Impl` tasks are available:

* Clean-Impl
* Restore-NuGet-Packages-Impl
* Build-Impl
* Run-Unit-Tests-Impl
* Run-Designer-Tests-Impl
* Run-Render-Tests-Impl
* Run-Leak-Tests-Impl
* Copy-Files-Impl
* Zip-Files-Impl
* Create-NuGet-Packages-Impl
* Publish-MyGet-Impl
* Publish-NuGet-Impl
* Inspect-Impl


# Available Targets

Default target tasks with correct dependencies:

* Run-Tests
  * Clean-Impl
  * Restore-NuGet-Packages-Impl
  * Build-Impl
  * Run-Unit-Tests-Impl
  * Run-Render-Tests-Impl
  * Run-Designer-Tests-Impl
  * Run-Leak-Tests-Impl
* Package
  * Run-Tests
  * Inspect-Impl
  * Create-NuGet-Packages-Impl
* AppVeyor
  * Package
  * Copy-Files-Impl
  * Zip-Files-Impl
  * Publish-MyGet-Impl
  * Publish-NuGet-Impl
* Travis
  * Run-Tests