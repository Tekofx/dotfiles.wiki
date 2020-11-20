## Terminal utilities


### Fish
Install fish:

```
sudo pacman -S fish curl
```

And install omf to handle plugins and themes:

```
curl -L https://get.oh-my.fish | fish
```

If you wan to change bash for fish:

```
chsh -s /usr/bin/fish
```

Install themes:

```
omf install pure
omf install spacefish
```


### Bat
```
sudo pacman -S bat
```

### Fzf
```
git clone https://github.com/junegunn/fzf.git ~/bin/fzf/
cd ~/bin/fzf/
./install
```

### Navi
```
yay -S navi
```
### Z
```
omf install z
```
### Forgit
For Bash:
```
git clone https://github.com/wfxr/forgit.git ~/bin/forgit
echo 'source ~/bin/forgit/forgit.plugin.sh' >> ~/.bashrc
```

For Fish:

```
omf install https://github.com/wfxr/forgit
```

### ncdu
```
sudo pacman -S ncdu
```

### exa
```
sudo pacman -S exa
```
### tldr
```
yay -S tldr
```
