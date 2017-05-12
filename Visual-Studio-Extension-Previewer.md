# Visual Studio Extension Previewer


## It does not work, what to do?

It tends to fail from time to time, so "Fix me" button is your friend. Also rebuilding solution usually helps.

## Previewer does not work on Windows 7 without the platform update

You need [this](https://www.microsoft.com/en-us/download/details.aspx?id=36805)

## Previewer does not work for .NET Core app

Previewer can currently run *only* on Desktop .NET Framework. That's the main reason why `net461` is included to `TargetFrameworks` list in our .NET Core app template. That's it, for now you have to use multitargeting (hint: you can have everything targeting `netstandard`, it's only final executable that needs to target .NET 4.6+.