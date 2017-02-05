Here's a summary of the research on composition engines (native or manual), as well as some use cases and different issues we could have. This also includes our current direction as of 2/4/2017.

# Current Direction
Wait until the `scenegraph` branch is merged, and then start prototyping. For now, we will manually compose layers while using `RenderTargetBitmap`s as our layer backends.

# The Main Question
Can we have a separate render step that composes layers, or do we need to mix render composition with drawing operations?

# Use Cases
## For manual composition
* Out-of-borders painting
    * Shadows?
    * ClipToBounds = false?
* Some platforms lack native composition engines
    * Direct3D interop on Win7 (pre DirectComposition)
    * Skia

## For native composition where possible
* Efficient Video Rendering
    * iOS/macOS only renders to View controls or Core Animation Layers
* Efficient 3D/2D interop on varying platforms

# Future Direction
Model design after Core Animation? (They include shadowing in their API)
