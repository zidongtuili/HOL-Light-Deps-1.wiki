## Install nix
### Use the official package (recommended if it works)
1. Download the corresponding version from [here](https://nixos.org/releases/nix/nix-1.10/) The [linux version](https://nixos.org/releases/nix/nix-1.10/nix-1.10-x86_64-linux.tar.bz2) is working for me
2. Create ".nix-channels"(no quotation marks) in the home directory i.e. $HOME/ or ~/ with the following contents (maybe an older version also works)
   ```
   https://releases.nixos.org/nixpkgs/nixpkgs-17.03pre96825.497e6d2 nixpkgs
   ```
3. Install nix with (`sh <nix installation pack directory>/install`) by default (maybe root required) or use proot:
#### Install with proot:
1. Create a directory: e.g. `mkdir .nix`
2. `proot -b <path to the created dir>/.nix:/nix`
3. `sh <nix installation pack directory>/install`

### Remark

Don't forget to run `. <home path, e.g. $HOME or ~ >/.nix-profile/etc/profile.d/nix.sh` as advised by nix-shell installation.

### Use my pre downloaded package (If the official pack doesn't work)
Decompress and copy my package:
   1. The directory nix-1.10-x86_64-linux to ~/opt/nix-mnt/ (or anywhere, just change the address in nix.she below)
   2. The others to ~/

1. Install proot
2. Put the code below to a bash(\eg nix.sh) file.
   ```
   proot -b ~/opt/nix-mnt/nix-1.10-x86_64-linux/:/nix bash --rcfile ~/.nix-profile/etc/profile.d/nix.sh
   ```
3. run nix.sh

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


## Run dependency tracking
(in the nix environment mentioned above)

Follow the [quitck start](https://github.com/Chattered/HOL-Light-Deps/blob/0cc4f19dd34f52ef4f354f861206dad361640458/README.md#quickstart)
