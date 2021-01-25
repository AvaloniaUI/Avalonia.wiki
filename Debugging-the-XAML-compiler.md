You can debug the XAML compiler by running `Avalonia.Build.Tasks` and passing the `original.dll` file created in the `obj` directory when compiling the project normally. For example, to run the XAML compiler on Sandbox the `launchsettings.json` file would look like:

```
{
  "profiles": {
    "Avalonia.Build.Tasks": {
      "commandName": "Executable",
      "executablePath": "$(SolutionDir)\\src\\Avalonia.Build.Tasks\\bin\\Debug\\netcoreapp3.1\\Avalonia.Build.Tasks.exe",
      "commandLineArgs": "$(SolutionDir)\\samples\\Sandbox\\obj\\Debug\\netcoreapp3.1\\Avalonia\\original.dll $(SolutionDir)\\samples\\Sandbox\\bin\\Debug\\netcoreapp3.1\\Sandbox.dll.refs $(SolutionDir)\\out.dll"
    }
  }
}
```