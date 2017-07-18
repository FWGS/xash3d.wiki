Xash3D port is highly configurable. There are some variables that can be passed to CMake.

To enable, write -DOPTION=true in CMake arguments.

**`XASH_X11`** -- Enable X11 support. 

**`XASH_IPX`** -- Enable IPX support. Note: Supported only on Windows.

**`XASH_VGUI`** -- Enable VGUI.

**`XASH_SDL`** -- Enable SDL.

**`XASH_DEDICATED`** -- Enable dedicated build. 

**`XASH_DLL_LOADER`** -- Enable loading DLL on Linux hosts.

**`XASH_GLES`** -- Enable some workarounds for GL to GLES translator

**`XASH_NANOGL`** -- NanoGL build (NANOGL=1 in Makefile.linux)

**`XASH_64BIT`** -- Enable amd64 build on amd64 hosts. Will not work with 32bit game libraries (64BIT=1 for Makefile.linux)


