Because people are asking for a "comparison".

- Geometry clips ([WPF docs](https://docs.microsoft.com/en-us/dotnet/api/system.windows.uielement.clip?view=netframework-4.8)).
- Custom rendering via overriding OnRender and using DrawingContext
- Implicit data templates (without `x:Key`), see a [blog post](https://blog.magnusmontin.net/2017/03/25/uwp-implicit-data-template/) for WPF/UWP comparison
- Custom markup extensions with IServiceProvider access (e. g. IProvideValueTarget, the stack of parent objects of the current node, etc).
- DockPanel
- OneWayToSource BindingMode