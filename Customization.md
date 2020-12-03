## Gtk
Download a gtk3-theme and a icons and move them to /usr/share/themes and /usr/share/icons. When you log in next times changes should be visible


## Picom
```
cp /etc/xdg/picom.conf ~/.config/picom/picom.conf
```
```
picom --config ~/.config/picom/picom.conf
```

Add picom to .xconfigure to start automatically
## Lightdm
We will need lightdm-webkit2-greeter and lightdm-webkit-theme-aether

```
sudo pacman -S lightdm-webkit2-greeter
yay -S lightdm-webkit-theme-aether
```

To change the profile picture, we hace to move to ~ the picture we want and change it's name to .face

## lxappearance
```
sudo pacman -S lxappearance
```