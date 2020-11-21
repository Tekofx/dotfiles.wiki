# Alacritty
Install alacritty:
```
sudo pacman -S alacritty
```

Install nerd-fonts

```
yay S nerd-fonts-ubuntu-mono
```

Copy configs

```
cp -r ~/bin/dotfiles/.config/alacritty ~/.config
```

## Themes 
Dependencies:
```
sudo pacman -S python-yaml 
``` 

To change a theme run:

```
cd .config/alacritty
./theme.py dracula
```
