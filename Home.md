# Notes for qemu-3dfx on NixOS
[Watch this video](https://www.youtube.com/watch?v=T43ni7mssww) if not familiar.

![244984884-9dffebfc-164c-41f3-b143-819dab8dd6b3](https://github.com/hughobrien/qemu-3dfx/assets/3400690/37870e2e-9b0e-4243-a2c1-d0f9d53b88db)

![244989351-72ef0fa2-b43c-49a7-9564-14aa579a0bf1](https://github.com/hughobrien/qemu-3dfx/assets/3400690/612823a6-4144-4c4a-83c0-30cce9b7841a)

![245951632-2f9355af-f9da-4480-8f6c-7d34fd4c5d2c](https://github.com/hughobrien/qemu-3dfx/assets/3400690/574a9c41-76af-4b4e-ad9d-6eb58dff8a16)

![245990560-634ed218-f451-4a54-ab2e-b146e41196ce](https://github.com/hughobrien/qemu-3dfx/assets/3400690/697a1c5c-c2e4-41f8-a9ca-25f1cdf16eaf)

# General
I'm running NixOS Unstable on amd64 hardware with a built in GPU, to make things interesting I'm using Sway (wayland).
```shell
$ grep -m 1 'model name' /proc/cpuinfo
model name	: AMD Ryzen 7 PRO 4750GE with Radeon Graphics
```

`qemu-3dfx` tries to draw the second window (the host's interpretation of the GL calls) over the normal QEMU guest window, this has played havoc with a tiling window manager, and gets even more fun when `Xwayland` gets involved. To resolve this I had to:

* Install the [Spice Guest Tools](https://www.spice-space.org/download/windows/spice-guest-tools/spice-guest-tools-latest.exe) from [here](https://www.spice-space.org/download.html) to get the Virtio display driver. This helps with the display resizing in a way that befuddles the window manager.
* Set the guest to a fixed, known resolution. I used 1280x960.
* Tell sway to let any `qemu` and `xwayland` applications float (versus tile) by default.
* Have sway resize the qemu window to a fixed size, which is the resolution plus some pixels for borders. I worked this out empirically so YMMV.
* Run with `-display sdl,gl=off` which is the opposite of what the upstream author recommends. Without this the main guest window remains obscured even after the 3d window has closed.
* Rum with `-smp 1` or suffer annoying stuttering. See the `qemu.sh` script (below) for more.

sway config:
```
for_window [app_id=".qemu-.*"] {
  floating enable
  resize set width 1284px
  resize set height 964px
}

for_window [shell="xwayland"] {
  floating enable
}
```

# Nix Channel
Add the `qemu-rebase` branch of my `nixpkgs` fork if you'd like to run this yourself. Alternatively you can just checkout the code and start a shell referencing the filesystem path. Something like this:
```shell
nix-shell --command ./qemu.sh -I nixpkgs=/data/nixpkgs -p "[qemu_3dfx qemu_3dfx_wrappers cdrkit]"
```
The `qemu.sh` script is available below. I will not be providing binaries, they are available from the original author. I'm also not currently interested in the USB Gamepad support the author has added (USB passthrough may work here).

# Qemu
QEMU has an excellent existing derivation on NixOS so all we need to do is [merge the upstream patches](https://github.com/hughobrien/nixpkgs/blob/qemu-rebase/pkgs/applications/virtualization/qemu/default.nix#L148) into it.

[Upstream](https://github.com/kjliew/qemu-3dfx/blob/master/00-qemu720-mesa-glide.patch) targets QEMU 7.2.0 for their patches, but 8.0.2 has been released and the patch seems compatible once a simple [function rename](https://github.com/hughobrien/nixpkgs/blob/3394f5b381826e06c37e010bb05652854fb80c9e/pkgs/applications/virtualization/qemu/default.nix#L148) is accounted for.

References to the OpenGLide libraries are also added but try as I might I can't seem to find the right way to get these to survive the `rstrip` process. I suspect I need to edit the `meson.build` file but I didn't have much luck. As an ugly workaround I patch the full path of the libraries into the QEMU code. A `LD_PRELOAD` wrapper would also work.

The QEMU patch and the guest wrappers each look for a 'signature' (the git short sha) to ensure they're a matched pair, because of this it's not such a terrible idea to bind the QEMU build to the wrappers as I have done.

You'll see `3dfx` mentioned:
```shell
$ qemu --version
QEMU emulator version 8.0.2
Copyright (c) 2003-2022 Fabrice Bellard and the QEMU Project developers
  featuring qemu-3dfx@0f2faac-01:03:22 May 31 2023 build
```

# Guest Wrappers
These are DLLs which run on the **Guest** and intercept the game's calls to Glide/GL and smuggle them over the `Guest<->Host` link added by `qemu-3dfx`. They are then interpreted on the host side and displayed in a host window. I've added a [nix derivation](https://github.com/hughobrien/nixpkgs/blob/qemu-rebase/pkgs/applications/virtualization/qemu-3dfx-wrappers/default.nix) for them so we can build them using the nix machinery.

There are a few parts to building the [wrappers](https://github.com/kjliew/qemu-3dfx/tree/master/wrappers) which are handled by the [config wrapper](https://github.com/kjliew/qemu-3dfx/blob/master/scripts/conf_wrapper) script. They each need different compilers.
If we only wanted to target win32 we could ignore the two other ancient ones, but where's the fun in that?

|Library Type|Compiler|Purpose|Used by|
|-----------|---------|-------|-------|
|DLL|MinGW32|Win32 dynamic libraries|Mesa & Glide|
|OVL|Watcom|[Old DOS-ish mmap-esque format](https://www.filetypeadvisor.com/extension/ovl)|Glide|
|DXE|DJGPP|[DLLs for DOS](https://delorie.com/djgpp/doc/utils/utils_19.html)|Glide|

## MinGW32
"Minimalist GNU for Windows". Allows for the creation of binaries and libraries that run on windows, without using the [MSVC](https://en.wikipedia.org/wiki/Microsoft_Visual_C%2B%2B) compiler and headers. Forked as `Mingw-w64` for 64-bit but that later grew to incorporate 32 bit also. If you've used MSYS2 then you've used MinGW.

Nix doesn't *really* target windows, but it turns out that mingw [is available for cross-compilation purposes](https://github.com/hughobrien/nixpkgs/blob/3394f5b381826e06c37e010bb05652854fb80c9e/pkgs/applications/virtualization/qemu-3dfx-wrappers/default.nix#L4), so it's easy to add to our derivation.

## Watcom
> [Doom](https://en.wikipedia.org/wiki/Doom_(1993_video_game)), [Descent](https://en.wikipedia.org/wiki/Descent_(video_game)), [Magic Carpet](https://en.wikipedia.org/wiki/Magic_Carpet_(video_game)), [Grand Theft Auto](https://en.wikipedia.org/wiki/Grand_Theft_Auto_(video_game)), [System Shock](https://en.wikipedia.org/wiki/System_Shock), Fast Attack, [Atomic Bomberman](https://en.wikipedia.org/wiki/Atomic_Bomberman), [Duke Nukem 3D](https://en.wikipedia.org/wiki/Duke_Nukem_3D) and [Fallout](https://en.wikipedia.org/wiki/Fallout_(video_game)) are among well known games that were compiled with Watcom C and [DOS/4GW](https://en.wikipedia.org/wiki/DOS/4GW).[[3]](https://en.wikipedia.org/wiki/Watcom#cite_note-3)
>
> From [Wikipedia](https://en.wikipedia.org/wiki/Watcom)

Watcom is 1980's software that has re-appeared as [open-watcom](https://github.com/open-watcom/open-watcom-v2) providing linux native binaries, however upstream `qemu-3dfx` uses the *much* older 1.9 version. This is actually already packaged for nixos ([both versions)](https://search.nixos.org/packages?channel=unstable&query=watcom) and [uses](https://github.com/NixOS/nixpkgs/blob/0eeebd64de89e4163f4d3cf34ffe925a5cf67a05/pkgs/development/compilers/open-watcom/bin.nix#L5) usermode qemu under the hood, so we can just drop it right into our derivation.

## DJGPP
Like MinGW but for DOS, also 1980's vintage. Unfortunately not available in NixOS, so we'll have to add it. Compiling [DJGPP](https://en.wikipedia.org/wiki/DJGPP) seems to be based mostly based on tribal knowledge, but a few people have made [buildscripts](https://github.com/andrewwutw/build-djgpp) to make it more pleasant. Rather than start from scratch I've ported one of these scripts to NixOS.

[Upstream uses the i686 compiler target](https://github.com/kjliew/qemu-3dfx/blob/0f2faac7ade56c666fd8ee0cf2c5dafec60631ec/wrappers/3dfx/dxe/Makefile#L3) which I can't find much information about, and isn't the default from this particular buildscript. Thankfully [this comment](https://github.com/andrewwutw/build-djgpp/issues/45#issuecomment-1484010755) seems to handle it. I've integrated it into [my port of DJGPP to NixOS](https://github.com/NixOS/nixpkgs/pull/237151/files#diff-b89bbef1212bc899b3c5ccdece3f7458f65deb127bfd12656999c5e8136af403R36) (awaiting merge to nixpkgs).

Notes:
* i586 had MMX, so the benefits for i686 may not be substantial. It's not clear why upstream uses it over the `i586` version.
* Upstream uses the [`dxe3gen`](https://delorie.com/djgpp/doc/utils/utils_19.html) tool which is part of DJGPP but requires a little finagling to be exposed to NixOS. Details in the derivation.

## Gendef
A utility script needed by the mingw compiler. I've ported it and merged to [nixpkgs](https://github.com/NixOS/nixpkgs/pull/237248/files).

# OpenGLide
> OpenGLide is a Glide to OpenGL wrapper. It emulates a Voodoo board so you can run old Windows Glide games by translating Glide calls into OpenGL.

When the Guest emits Glide calls they have be converted to OpenGL calls before the Host can execute them, the Host uses OpenGLide to do this, so it's a required library. [Upstream](https://github.com/kjliew/qemu-xtra) uses a patched version of OpenGLide, though I [don't yet know the changes](https://github.com/hughobrien/qemu-3dfx/issues/29). I've packaged it for NixOS [here](https://github.com/hughobrien/nixpkgs/blob/qemu-rebase/pkgs/development/libraries/openglidekjl/default.nix).

# Table for MESA_EXTENSION_MAX_YEAR
Some games freak out if they see more GL extensions than they're used to. We can restrain it with an environment variable read by QEMU (and subsequently mesa). Different games want different values.

Use `export MESA_EXTENSION_MAX_YEAR=X`

|Application|Year|
|-----------|----|
|3D ExerciZer|1999|
|Star Wars: KotOR|2003|
|NFS: Porche Unleashed|2004|

# qemu.sh
TODO

# Observations from KJL Videos
[Youtube Channel](https://www.youtube.com/@qemu-3dfx)
* Use of tool called `wine-get`, seems to install the requested WD3D driver versions
  * `wine-get install 7.0.2 {d3d8,ddraw}` - likely a custom script
  * Details shown in [this video](https://www.youtube.com/watch?v=4J9Br9ojkhg)
* Uses QEMU Bochs SVGA, 1200x900@32
  * Has also used VBE miniport 1024x768@32
  * Has also used QXL
* Uses Ultraedit32, a hex editor. Possibly for DLL renaming ([DX7/DDRAW DLL loop](https://web.archive.org/web/20151224173752/http://wiki.winehq.org/WineD3DOnWindows))
* `0f2faac` build of `mesapt` in use (most recent published)
* Has various Systems:
  * Iris Xe chip
  * Has previously used an NVIDIA chip
  * M1
  * Huawei MateBook D (AMD) Ryzen 2500U
* Uses DaemonTools (sometimes `cdemu`)
* Uses QEMU's VFAT tool
* Uses `virtio-win-0.1.141_x86.vfd`
* Uses * Uses `qemu-system-i386` when on an M1. Estolls `kvm` so likely in use on amd64 systems (confirmed).
* Uses WineD3D on XP beyond what [Dossena](https://fdossena.com/?p=wined3d/index.frag) has available (1.7.52)

|WineD3D Version|Game|Files|Resolution|
|---------------|----|-----|----------|
|1.8.7|Appears in Video|||
|1.9.7|Appears in Video|||
|2.0.5|[Gothic](https://www.youtube.com/watch?v=_cTy6CLkZbE)|ddraw, wined3d, opengl32|1024x768@32
|3.0.5|[Dark Forces II & Mysteries of the Sith](https://www.youtube.com/watch?v=VzHcL_ul61s)|ddraw, wined3d, opengl32|1024x768@16|
|4.12.1|[King's Quest VII](https://www.youtube.com/watch?v=k-OLEqylgwU)|ddraw, wined3d, opengl32|640x480|
|5.0.3|[Grand Prix 3](https://www.youtube.com/watch?v=YtvJrvKejY0), [Warhammer Dark Omen](https://www.youtube.com/watch?v=WVF7C0YNuqw)|?|800x600|
|5.0.5|[3dMark03](https://www.youtube.com/watch?v=gSuj7yKRjLo) - Score 8230 (Win) 8516 (Arch) |||
|6.0.2|[3dMark99Max](https://www.youtube.com/watch?v=fze-YZ3dmns)|||
|6.0.4|[Silent Hill 2](https://www.youtube.com/watch?v=kxtqXYd0XP8)|?|1200x900|
|7.0.1|[Nocturne](https://www.youtube.com/watch?v=ciyW_T8YmhM)|||
|7.0.2|[Silent Hill 4](https://www.youtube.com/watch?v=kxtqXYd0XP8)|ddraw d3d8, wined3d, opengl32|1200x900|

# Misc
## Prior Work
A very similar OpenGL trap method is described by the [Yocto project](https://wiki.yoctoproject.org/wiki/images/3/3e/QEMU_GL_in_Yocto.pdf)
![screenshot-2023-06-16T14:55:58-04:00](https://github.com/hughobrien/qemu-3dfx/assets/3400690/1883b20b-636c-4587-b132-6561f8ba2c3f)

## Dark Forces II / Mysteries of the Sith Registry Edit
```
REGEDIT4
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\jk.exe\Direct3D]
"ScaleWindow"=dword:028001e0
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\jkm.exe\Direct3D]
"ScaleWindow"=dword:028001e0

[HKEY_CURRENT_USER\Software\Wine\Direct3D]
"SwapInterval"=dword:00000000
"VideoMemorySize"="256"
```

## King's Quest VIII Registry Edit
```
REGEDIT4
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\mask.exe\Direct3D]
"ScaleWindow"=dword:828001e0
"UseGLSL"="disabled"
```

## Ultim@te Race Pro Registry Edit
```
REGEDIT4
[HKEY_CURRENT_USER\Software\Wine\AppDefaults\Ultim@te Race Pro.exe\Direct3D]
"ScaleWindow"=dword:00000400
"UseGLSL"="disabled"
```

## Star Wars Kotor `wrapgl32.ext`
[Video](https://www.youtube.com/watch?v=TsszZ260o2g) description mentions:
> The game's advanced graphics "Frame Buffer Effects" and "Soft Shadows" are fully restored with NVIDIA GPUs on modern Windows and Linux, delivering the BEST and HIGHEST quality in retro gaming.  The "Frame Buffer Effects" depends on NV_register_combiners and NV_register_combiners2 while "Soft Shadows" depends on WGL_NV_render_texture_rectangle. While the game also supported ATI extensions circa-2000, AMD GPUs dropped most of them in their recent Windows drivers update. Intel had no business interests in OpenGL PC gaming back then, so it left no legacy to maintain. A tribute to NVIDIA OpenGL, it is likely the ONLY GPU that retains many obscured legacy OpenGL extensions used widely in PC games and consistent on both Windows and Linux.
```
ContextMSAA,1
ExtensionsYear,2003
+GL_NV_fence
+GL_NV_register_combiners
+GL_NV_register_combiners2
+GL_NV_texture_shader
+WGL_NV_render_texture_rectangle
```

## [Warhammer Dark Omen](https://www.youtube.com/watch?v=WVF7C0YNuqw)
Requires a bit flip in `ENGREL.EXE`.
> It still requires a 1-byte patch that replaces Flip with Blit to screen.
```
000BD0A8: 00 01
````

## VM Addons Script
[Shown here](https://www.youtube.com/watch?v=T43ni7mssww)
```
VMAddons for qemu-3dfx@948e060
All rights reserved.

Usage: wine-get command <version> <dd> <path>
Addons=/e/win32/wine
Available commands:
    install     - install <version> DLLs
    update      - update DLLs
    upgrade     - <down/up>grade DLLs to <version>
    version     - query DLLs version
    updogl      - update OPENGL32.DLL
    re4gen      - generate REGEDIT4 import
    glinfo      - dump OpenGL details
    ddthru      - one-time System Update for DirectX

$ wine-get ddthru
Windows NT-5.1
Driver installed
Driver started
fxLibInit OK
fxMapLinear OK,0048f000
SYSTEMDIR at C:\WINDOWS/system32
SUCCESS: DDTHRU/XP installed
```
This then triggers Windows File Protection. Likely it's replacing the system DirectDraw (DD), may also be updating references via binary patching.

## Vsync
VSYNC off may be a cause of audio crackling