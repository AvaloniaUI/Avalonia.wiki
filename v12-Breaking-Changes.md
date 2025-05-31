## Binary breaking changes

#### `PseudolassesExtensions` has been renamed to `PseudoClassesExtensions`
  - PR: [#18717](https://github.com/AvaloniaUI/Avalonia/pull/18717)
  - Remarks: this class contains only the `Set()` extension method. The impact in source code should be minimal if the method was used as an extension rather than statically.

#### `AvaloniaMainActivity<TApp>` has been removed
 - PR: [#18756](https://github.com/AvaloniaUI/Avalonia/pull/18756)
 - Remarks: instead of using `AvaloniaMainActivity<TApp>`, users should create an `Application` class that derives from the new `AvaloniaAndroidApplication<TApp>` instead.