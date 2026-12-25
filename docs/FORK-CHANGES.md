# What this fork changes

Changes from [upstream wine9x](https://github.com/JHRobotics/wine9x). Back to the [README](../README.md).

- `ddraw/surface.c`: `Lock` accepts any `DDSURFACEDESC` size, as Windows does (Never Again by Ukonx passes the size of
  an older structure and stopped on "error!: locking surface").
- `d3d8/d3d8_main.c`: the D3D8 front end writes its own log file in debug builds.
- `wined3d/glsl_shader.c` (bare86.2): in the GLSL fixed-function vertex pipeline, the legacy lighting of Direct3D 6 and
  before keeps the attenuation of the fixed-function OpenGL path, 1 / (c + l d + q d²), for a light whose range is 0
  (MADNESS by Orion leaves it so; the legacy formula divided by the range and the scene was black).
- `d3d8/surface.c` (bare86.3): `LockRect` clips a rectangle that starts inside the surface but ends beyond it, instead of
  returning `D3DERR_INVALIDCALL` (Miracle by Addict locks a 2x1 texture with a stale {0,0,256,1}; the native runtime of
  the time accepted it).
- `d3d8/directx.c` (bare86.4): `CheckDeviceFormat` answers `D3DERR_NOTAVAILABLE` for L8 textures (plain, cube and volume;
  `CreateTexture` still accepts L8). D3DX8 asks it when a program loads a grayscale JPEG with `D3DFMT_UNKNOWN` and then
  creates an L8 texture; Time Edge by Function requires the X8R8G8B8 it got on its authors' machines ("Texture::combine
  failed"). Direct3D 9 is unchanged.
- `ddraw/device.c`, `ddraw/surface.c`, `wined3d/texture.c` (bare86.5): `EnumTextureFormats` offers 8-bit palettized
  textures (P8) like the Voodoo, G400 and Riva cards of the time, and a P8 texture is converted to 32 bits with the
  palette set on it by `SetPalette` (reloaded when that palette changes), instead of the primary's. Platipus by
  Incognita stopped on "load_texture('dat\land.tga')": its engine finds no P8 format for its 8-bit TGA.
- `ddraw/device.c`, `ddraw/surface.c`, `ddraw/ddraw_private.h` (bare86.6): several Direct3D devices on one DirectDraw
  object are accepted (Wine refuses the second with `DDERR_INVALIDPARAMS`). They share the wined3d device; the render
  target, the depth buffer and the viewport of a device are put back when it begins a scene, clears or sets its viewport.
  The render states, textures and matrices are common to all the devices. "p" by Elevator creates a main device and
  three 1x1, 160x120 and 256x256 ones on the back buffer, offscreen surfaces and a texture target (it draws only
  through the first); lbt by Anal Probejection does the same.
- `ddraw/surface.c` (bare86.7): `Blt` without a source surface and without `DDBLT_COLORFILL` or `DDBLT_DEPTHFILL` returns
  `DDERR_INVALIDPARAMS`, as Wine and Windows do, instead of passing the null source to wined3d (a crash in
  `wined3d_surface_blt`). Discoteque by Fadeout: the zip of the CD 54 is flattened (its `Images`, `Textures`, `Scenes` and
  `Music` folders are missing), the images do not open and the demo blits from a surface it could not create.
