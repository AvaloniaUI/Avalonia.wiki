## Alpha 1 (released)
- Get things up and running **(done)**

## Alpha 2
- Clipboard **(done)**
- Set Cursor (i.e. mouse pointer) **(done)**
- Basic VS Designer
- Routed commands (or something better)
- HTML View (See https://htmlrenderer.codeplex.com/)

## Alpha 3
- WPF-like XAML bindings with MultiBinding, converters and stuff
- Undo/Redo in TextBox (at first just store one previous state from seconds ago/before paste/etc)
- Keyboard shortcuts (KeyGesture + KeyPreview should be sufficient)
- Styling (set Dark/Light theme etc for sections of app) (requires style variables)

## Beta 1
- Font infrastructure. FontFamily, Font, GlyphTypeface, etc
- TextBlock that can accept formatting (with markup?)
- Global menu (Mac OS/Ubuntu)
- Simple expression support in bindings (at least “!” negation)
- VirtualizingPanel
- DPI awareness
- Write a polished sample app

## Beta 2
- Rich text editor
- Missing controls (WrapPanel, UniformGrid, DockPanel, ComboBox, Slider etc)
- ListView with columns and stuff (should probably be merged with DataGrid, possibly support integrated TreeView?)
- Simple PerspexProperties (i.e. read from backing field but allow class to raise changed event)
- Readonly PerspexProperties

## Beta 3
- iOS Support
- Android Support
- Touch support (gestures etc)
- Platform-dependant default themes for native look&feel.
- Custom mouse cursors

## RC
- Optimize layout
- Optimize rendering



## Stuff we might want but not need to release 1.0

- Universal like support (one app runs on all) IBD
- QML-style markup


