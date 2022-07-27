# NuGet Package Sources

To access builds from `master` branch, add `https://nuget.avaloniaui.net/repository/avalonia-nightly/index.json` to your package sources:

![Package sources](http://i.imgur.com/PcjzW8G.png)

If you are creating a [`nuget.config`](https://docs.microsoft.com/en-us/nuget/reference/nuget-config-file) file manually, then you can copy and paste this one:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="AvaloniaCI" value="https://nuget.avaloniaui.net/repository/avalonia-nightly/index.json" />
  </packageSources>
</configuration>
```

Or, you can use `RestoreSources` from `PropertyGroup`, for example, in [`Directory.Build.props`](https://docs.microsoft.com/en-us/visualstudio/msbuild/customize-your-build) like this:
```xml
<Project>
  <PropertyGroup>
    <RestoreSources>
      https://nuget.avaloniaui.net/repository/avalonia-nightly/index.json;
    </RestoreSources>
  </PropertyGroup>
</Project>
```

# Update Installed Packages

Update your package using Avalonia feed:

![Update](http://i.imgur.com/bhbAF99.png)


# All builds feed

*Every* build (even from PRs and random branches) is getting published to https://nuget.avaloniaui.net/repository/avalonia-all/index.json

To get the version for a particular build you need to check the build number from the build on Azure Pipelines. Then you can use this build to determine PR package version (or just see the logs on Azure).

**This feed contains packages with *UNTRUSTED* source code** (basically anyone can create a PR a trigger a build), some make sure to actually read the diff of the corresponding pull request. NuGet packages can contain malicious code even in build-time scripts.

