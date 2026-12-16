# Installation

### Stable Version - NixOS 26.05 (Yarara) x86_64

### Packages include:
 - stremio-linux-shell installed through flatpak

## Requirements
 - Copy the `hardware-configuration.nix` from `/etc/nixos/hardware-configuration.nix` to `nixos-dotfiles/nixos/` directory.

## Git Clone 
### SSH clone
```
# git clone git@github.com:katnaps/nixos-dotfiles.git
```
### HTTPS clone
```
# git clone https://github.com/katnaps/nixos-dotfiles.git
```
### Copying hardware-configuration.nix
Copy `hardware-configuration.nix` by running this command
```
# cp -v /etc/nixos/hardware-configuration.nix ~/nixos-dotfiles/nixos/
```
### Create/Update flake.lock
You will need create the flake.lock from flake.nix
Run the following command
```
# nix flake update
```
### Installing with flake
To install from this flake<br/>
run the following command
```
# sudo nixos-rebuild boot --flake ~/nixos-dotfiles#nixos-fruit
```
`nixos-rebuild boot` flag will build the new configuration and make it the boot default (as with `nixos-rebuild switch`), but do not activate it. That is, the system continues to run the previous configuration until the next reboot.
```
# sudo nixos-rebuild switch --flake ~/nixos-dotfiles#nixos-fruit
```
`nixos-rebuild switch` flag will build and activate the new configuration, and make it the boot default.


### Clearing old boot generations in boot-menu
Use the following command to clear old boot generations from boot-menu
```
# sudo nix-collect-garbage -d
```
