## Table for MESA_EXTENSION_MAX_YEAR

Use `export MESA_EXTENSION_MAX_YEAR=X`

|Application|Year|
|-----------|----|
|3D ExerciZer|1999|

## Openglide
[Upstream](https://github.com/kjliew/qemu-xtra) uses a [patched](https://github.com/hughobrien/qemu-3dfx/issues/29) version of openglide to allow the host to render the glide calls on mesa. I've packaged it for NixOS [here](https://github.com/hughobrien/nixpkgs/blob/qemu-rebase/pkgs/development/libraries/openglidekjl/default.nix).

## DJGPP
[Upstream uses the i686 compiler target](https://github.com/kjliew/qemu-3dfx/blob/0f2faac7ade56c666fd8ee0cf2c5dafec60631ec/wrappers/3dfx/dxe/Makefile#L3) but all I can find pre-built are i586 from [here](https://github.com/andrewwutw/build-djgpp).

Note i586 had MMX, so the benefits for i686 may not be substantial. It's not clear why it was chosen.

[This comment](https://github.com/andrewwutw/build-djgpp/issues/45#issuecomment-1484010755) on the andrewwutw build script seems to handle it. I've modified it and integrated it into [my port of DJGPP to NixOS](https://github.com/NixOS/nixpkgs/pull/237151/files#diff-b89bbef1212bc899b3c5ccdece3f7458f65deb127bfd12656999c5e8136af403R36).