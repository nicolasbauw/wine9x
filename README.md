# WineD3D port for Windows 9x

This is port of Wine 1.7.55 to Windows 95/98/Me. It requires OpenGL 2.1 with BGRA extensions.

## This fork

Fork kept for [Bare86](https://github.com/nicolasbauw/bare86), which runs Win32 demos of 1998-2002 under HX DOS
Extender and downloads its releases (`v1.7.55.45-bare86.N`: `wined3d.dll`, `winedd.dll`, `wined8.dll`, `wined9.dll`,
built with MinGW, `WINED3D_SILENT=1`). Changes from upstream:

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

## Full accelerated package
This is only DirectX wrapper, if you need ready-to-use package for running DirectX, OpenGL or Glide application and games use this: https://github.com/JHRobotics/softgpu

## Manual installation (Windows 9x)
**Important: some application still need original DDRAW.DLL, don't just overwrite it!**

0) Install latest DirectX redistributable (DX8 for Windows 95, DX9 for Windows 98/Me
1) Go to `WINDOWS\system` folder
2) Copy `ddraw.dll` to `ddsys.dll`
3) Edit `ddraw.dll` in hex editor and replace all (ASCII) "DDRAW.DLL" to "DDSYS.DLL" (this is because system DDRAW register some function for 16-bit applications, if this registration goes to wrong DLL, results are fatal!)
4) Rename `d3d8.dll` to `msd3d8.dll`
5) Rename `d3d9.dll` to `msd3d9.dll`
6) **(only for 98, 95)** Copy `ddraw_98.dll` to this folder and rename to `ddraw.dll` 
7) **(only for Me)** Copy `ddraw_98.dll` to this folder and rename to `ddrawme.dll` 
8) Copy `d3d8_98.dll` to this folder and rename to `d3d8.dll` 
9) Copy `d3d9_98.dll` to this folder and rename to `d3d9.dll`
10) Copy `wined3d.dll`, `winedd.dll`, `wined8.dll`, `wined9.dll` to this folder
11) **(only for Me)** you cannot overwrite DDRAW.DLL, but is hack for it, add this to registry (`ddrawme.reg`):
```
REGEDIT4

[HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\SessionManager\KnownDLLs]
"DDRAW"="ddrawme.dll"
```
This basically place `ddrawme.dll` instead `ddraw.dll` for most applications.

12) Run `dxdiag` and check result


## Windows XP

Although this fork of Wine is mainly designed for use with Windows 9x (95, 98, Me) it is possible to use it with Windows 2k/XP. It is useful when is available OpenGL acceleration but not DirectX acceleration (VirtualBox 6.0) or something in DX support is missing (usually DX6 and DX7: VirtualBox 5.1, VMware Workstation).

### Installation on XP

0) Boot to save mode (hold F8 during POST)
1) Go to `WINDOW/system32`
2) rename `ddraw.dll` to `ddsys.dll` **(this is important!)**
3) Rename `d3d8.dll` to `msd3d8.dll`
4) Rename `d3d9.dll` to `msd3d9.dll`
5) Copy `ddraw_xp.dll` to this folder and rename to `ddraw.dll` 
6) Copy `d3d8_xp.dll` to this folder and rename to `d3d8.dll` 
7) Copy `d3d9_xp.dll` to this folder and rename to `d3d9.dll`
8) Copy `wined3d.dll`, `winedd.dll`, `wined8.dll`, `wined9.dll` to this folder
9) Go to `WINDOW/system32/dllcache` (folder is hidden)
10) Copy new `d3d8.dll`, `d3d9.dll` and `ddraw.dll` from `system32` to here and overwrite files (OR delete these files in this folder). If you don't do it, the system simple recover replaced files back,
11) Reboot to normal mode
12) Run `dxdiag` and check result


### opengl32.dll dependencies

Very important things to known is that in Windows XP system `opengl32.dll` is calling `ddraw.dll` so if you only simply replace `ddraw.dll` with Wine you will get `ddraw.dll` ↔ `opengl32.dll` ↔ `ddraw.dll` ↔ `opengl32.dll` loop. As solution to this problem special `ddraw.dll` which is only wrapper to another DLL but it decide based on stack trace which DLL (Wine or system) call.

[Look to switcher.c to see how it works](blob/main/switcher/switcher.c#L174)

## Files
- `wined3d.dll` - main runtime
- `wined8.dll` - DX8 interface
- `wined9.dll` - DX9 interface
- `winedd.dll` - DirectDraw, DX6, DX7 interface
- `ddraw_95.dll` - switching library between Wine replacement and system (version 4.8.0.400, for 95)
- `ddraw_98.dll`- switching library between Wine replacement and system (version 4.9.0.904, for 98/Me)
- `ddraw_xp.dll` - switching library between Wine replacement and system (version 5.4.0.904, for XP)
- `d3d8_95.dll` - DX8 switcher between Wine and MS DLL (4.8.0.400, 95)
- `d3d8_98.dll` - DX8 switcher between Wine and MS DLL (4.9.0.904, 98)
- `d3d8_xp.dll` - DX8 switcher between Wine and MS DLL (5.4.0.904, XP)
- `d3d9_98.dll` - DX9 switcher between Wine and MS DLL (4.9.0.904, 98)
- `d3d9_xp.dll` - DX9 switcher between Wine and MS DLL (5.4.0.904, XP)

(There is no `d3d9_95.dll`, because DX9 isn't supported on Windows 95, you can use `d3d9_98.dll` if you want experimenting with DX9 and Win95.)


## DLL switcher
Some application are broken when run in Wine (Half-Life for example), bud most of need doesn't require 3D and works with 2D software rendering. To switch individual application from Wine to System DDraw, set under `HKLM\Software\DDSwitcher` string key with *application exe name* to `system`. Example for already mentioned Half-Life:
```
REGEDIT4

[HKEY_LOCAL_MACHINE\Software\DDSwitcher]
"hl.exe"="system"
```

It is also possible do it for DX8 and DX9, only difference is registry key which is `HKEY_LOCAL_MACHINE\Software\D8Switcher` or `HKEY_LOCAL_MACHINE\Software\D9Switcher`.

Possible values are
- `wine` = calls go to Wine DLL
- `system` = calls go to original system DLL
- `nine` = DX9 calls go to mesa99.dll (Mesa3D Nine driver)
- `ninemore` = DX8 and DX9 calls go to Mesa Nine driver
- `nineforce` = same as `ninemore` but force to use Nine driver even if is not supported
- `someother.dll` = file name of another wrapper. Can be use as combination with *SwiftShader* for example.

## Compile from source

You need:
- MinGW
- GNU Make
- NASM

Copy `config.mk-sample` to `config.mk`, now edit this file and adjust settings. After run make:
```
make
```
