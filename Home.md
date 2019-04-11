## Install nix
Decompress and copy my package:
   1. The directory nix-1.10-x86_64-linux to ~/opt/nix-mnt/ (or anywhere, just change the address in nix.she below)
   2. The others to ~/

## Get dependency tracking
git clone this rep or the identical:
https://github.com/Chattered/HOL-Light-Deps

Use the old version below or skip and use the latest version
### Old version (optional)
1. There's an old version which I'm using: 
   ```
   git checkout b8eade5
   ```
2. See [this issue](https://github.com/Chattered/HOL-Light-Deps/issues/1): change the hol-light version according to the issue i.e.
change `rev = "toploop_hook"; ` to `rev = "5fe9e6f2dae917cdde0b79ea26f259343d1b0d8d"; `

## Run nix 

1. Install proot
2. Put the code below to a bash(\eg nix.sh) file.
   ```
   proot -b ~/opt/nix-mnt/nix-1.10-x86_64-linux/:/nix bash --rcfile ~/.nix-profile/etc/profile.d/nix.sh
   ```
3. run nix.sh

## Run dependency tracking
(in the nix environment mentioned above)

Follow the [quitck start](https://github.com/Chattered/HOL-Light-Deps/blob/0cc4f19dd34f52ef4f354f861206dad361640458/README.md#quickstart)
