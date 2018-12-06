# NuGet Package Sources

Add `https://www.myget.org/F/avalonia-ci/api/v2` to your package sources:

![Package sources](http://i.imgur.com/PcjzW8G.png)

# Update Installed Packages

Update your package using Avalonia feed:

![Update](http://i.imgur.com/bhbAF99.png)

# Troubleshooting

If you experience some problems try to switch `NuGet` to v2 feed - `http://www.nuget.org/api/v2/`:

![NuGet](http://i.imgur.com/vm6psGQ.png)

If you still can't update to nightly version try to uninstall `Avalonia` package and install it again.



# PR feed

Pull request build results are published to a separate feed: `https://www.myget.org/F/avalonia-prs/api/v3/index.json`.

To get the version for a particular pull request you need to check the build number from PR build on Azure Pipelines. Then you can use this build to determine PR package version.

**This feed contains packages with *UNTRUSTED* source code** (basically anyone can create a PR), some make sure to actually read the diff of the corresponding pull request. NuGet packages can contain malicious code even in build-time scripts.

