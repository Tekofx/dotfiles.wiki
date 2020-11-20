# Basic configuration

## Essentials

If you are using ArcoLinux or other Arch-based distros, probably you don't need to do anything of this page.

Git is not installed by default:

```
sudo pacman -S git
```

Some packages need to be installed via AUR so we will install yay by cloning it in /bin (folder in which I clone repos I need to install packages)

```
mkdir -p ~/bin/yay
git clone https://aur.archlinux.org/yay.git ~/bin/yay
cd ~/bin/yay
makepkg -si
```


Clone this repo on bin

```
git clone https://github.com/tekofx/dotfiles.git ~/bin/dotfiles
```


## Qtile configuration
Change keybord layout to spanish:

```
setxkbmap es
```

If you want to make it permanent, go to [Xprofile](#Xprofile)

Install a bunch of useful programs such as alacritty, rofi, feh, pulseaudio, pavucontrol and thunar:

```
sudo pacman -S alacritty rofi feh pulseaudio pavucontrol thunar
```

Clone this repo and cp ~/bin/dotfiles/.config/qtile to ~/.config/qtile

```
mkdir ~/.config/qtile
cp /bin/dotfiles/.config/qtile ~/.config/qtile
```

Restart qtile with mod+ctrl+r


## Xprofile
There's a .xprofile in the repo you can copy on ~:
```
cp /bin/dotfiles/.xprofile ~/
```



To run commands before the windows manager starts, we need to create a file ~/.xprofile and add to it this commands. We will need xorg-xinit if we don't have it intalled. If we want to set keyboard layout at start:

```
touch ~/.xprofile
echo setxkbmap es & >> ~/.xprofile
```


## Alacritty configuration
Install nerd-fonts

```
yay S nerd-fonts-ubuntu-mono
```

Copy configs

```
cp -r ~/bin/dotfiles/.config/alacritty ~/.config
```
### Themes
Dependencies:
```
sudo pacman -S python-yaml 
``` 

To change a theme run:

```
cd .config/alacritty
./theme.py dracula
```
