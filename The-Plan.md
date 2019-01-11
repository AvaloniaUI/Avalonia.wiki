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

## Alpha 3
- DockPanel **(done)**
- RadialGradient **(done)**
- File dialogs **(done)**
- Key bindings and keyboard shortcuts **(done)**
- [Read-only/Direct Perspex properties](https://github.com/Perspex/Perspex/issues/173) **(done)**
- [Task support in PerspexProperty](https://github.com/Perspex/Perspex/issues/203) **(done)**
- [ListBox multi-selection](https://github.com/Perspex/Perspex/issues/206) **(done)**
- [Implement control Templates in XAML](https://github.com/Perspex/Perspex/issues/202) **(done)**
- WPF-like XAML bindings with MultiBinding, converters and stuff **(basic support done)**
- [Undo/Redo in TextBox (at first just store one previous state from seconds ago/before paste/etc)](https://github.com/Perspex/Perspex/issues/204) **(done)**
- Styling (set Dark/Light theme etc for sections of app) (requires style variables) **(done)**
- [Mouse Transparency](https://github.com/Perspex/Perspex/issues/201)
- [ComboBox](https://github.com/Perspex/Perspex/issues/205)
- Initial iOS Support **(done)**
- Initial Android Support **(done)**
- Simple PerspexProperties (i.e. read from backing field but allow class to raise changed event) **(done)**
- Readonly PerspexProperties **(done)**
- Simple expression support in bindings (at least “!” negation) **(done)**

## Beta 1
- An ICON **(done)**
- Font infrastructure. FontFamily, Font, GlyphTypeface, etc **(done)**
- TextBlock that can accept formatting (with markup?)
- Missing controls  **(done)**
- ListView with columns and stuff (should probably be merged with DataGrid, possibly support integrated TreeView?)
- Virtualizing list controls **(done)**
- DPI awareness **(done barring #445)**
- Animated GIF support
- Touch support (gestures etc)

## Beta 2
- Routed commands (or something better)
- Global menu (Mac OS/Ubuntu)
- Rich text editor

## Beta 3
- Platform-dependant default themes for native look&feel.
- Custom mouse cursors
- Proper animation system (based on e.g. https://w3c.github.io/web-animations/) **(done)**

## RC
- Optimize layout
- Optimize rendering



## Stuff we might want but not need to release 1.0 (Read: up for grabs)

- Ribbon
- DataGrid (see https://github.com/AvaloniaUI/DataGrid/)


## Stuff we aren't sure we need

- Universal like support (one app runs on all) IBD
- QML-style markup

