## Alpha 1 (released: 2015-08-28)
- Get things up and running **(done)**

## Alpha 2 (released: 2015-09-22)
- Fix \*nix support  **(done)**
- Clipboard **(done)**
- Fixed XAML binding **(done)**
- Set Cursor (i.e. mouse pointer) **(done)**
- Basic VS Designer **(implemented, now testing)**
- HTML View (See https://htmlrenderer.codeplex.com/) **(done)** (partially, still need some subsystems like context menus, stream image loading and image brushes)
- XAML Styles **(done)**
- New control showcase **(done)**
- VisualBrush **(done)**
- DropDown with Control items **(done)**
- ImageBrush **(done)**
- Canvas **(done)**

## Alpha 3 (planned: early October)
- DockPanel **(done)**
- RadialGradient **(done)**
- File dialogs **(done)**
- Key bindings and keyboard shortcuts **(done)**
- [Read-only/Direct Perspex properties](https://github.com/Perspex/Perspex/issues/173) **(done)**
- [Task support in PerspexProperty](https://github.com/Perspex/Perspex/issues/203) **(done)**
- [ListBox multi-selection](https://github.com/Perspex/Perspex/issues/206) **(done)**
- [Implement control Templates in XAML](https://github.com/Perspex/Perspex/issues/202) **(done)**
- WPF-like XAML bindings with MultiBinding, converters and stuff **(basic support done)**
- [Undo/Redo in TextBox (at first just store one previous state from seconds ago/before paste/etc)](https://github.com/Perspex/Perspex/issues/204)
- Styling (set Dark/Light theme etc for sections of app) (requires style variables)
- [Mouse Transparency](https://github.com/Perspex/Perspex/issues/201)
- [ComboBox](https://github.com/Perspex/Perspex/issues/205)

## Beta 1 (planned: mid-November)
- An ICON
- Font infrastructure. FontFamily, Font, GlyphTypeface, etc
- TextBlock that can accept formatting (with markup?)
- Missing controls (WrapPanel, UniformGrid, Slider etc)
- ListView with columns and stuff (should probably be merged with DataGrid, possibly support integrated TreeView?)
- VirtualizingPanel
- DPI awareness
- Animated GIF support

## Beta 2 (planned: mid-December)
- Routed commands (or something better)
- Global menu (Mac OS/Ubuntu)
- Rich text editor
- Simple PerspexProperties (i.e. read from backing field but allow class to raise changed event)
- Readonly PerspexProperties
- Simple expression support in bindings (at least “!” negation)

## Beta 3 (planned: February 2016)
- iOS Support
- Android Support
- Touch support (gestures etc)
- Platform-dependant default themes for native look&feel.
- Custom mouse cursors
- Proper animation system (based on e.g. https://w3c.github.io/web-animations/)

## RC (planned: April 2016)
- Optimize layout
- Optimize rendering



## Stuff we might want but not need to release 1.0 (Read: up for grabs)

- Ribbon
- DataGrid


## Stuff we aren't sure we need

- Universal like support (one app runs on all) IBD
- QML-style markup

