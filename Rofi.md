## Basic
Install rofi and dependencies:
```
sudo pacman -S rofi papirus-icon-theme
yay -S nerd-fonts-ubuntu-mono
git clone https://github.com/davatorium/rofi-themes.git
sudo cp rofi-themes/User\ Themes/onedark.rasi /usr/share/rofi/themes
```

## Plugins
Install some dependencies:
```
sudo pacman -S xdg-user-dirs viewnior
```


## Themes
```
git clone https://github.com/davatorium/rofi-themes.git ~/bin
sudo cp ~/bin/rofi-themes/User\ Themes/onedark.rasi /usr/share/rofi/themes
```

Copy configs:
```
cp -r dotfiles/.config/rofi ~/.config
```