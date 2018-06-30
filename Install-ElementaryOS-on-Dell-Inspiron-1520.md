Elementary OS for Dell Inspiron 1520

# Заставляем wifi работать / Make wifi works

```sudo apt-get firmware-b43-installer```

```sudo apt-get update```

```sudo apt-get --reinstall install bcmwl-kernel-source```

```sudo modprobe -r b43 ssb wl brcmfmac brcmsmac bcma```

```sudo modprobe b43```

```sudo apt-get remove --purge bcmwl-kernel-source```

# install guake - nice terminal client

```sudo apt-get install guake```



# install nvm,npm

```sudo apt-get update```

```sudo apt-get install build-essential libssl-dev```

```curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh```

```bash install_nvm.sh```

```source ~/.profile```

```nvm install 8.9.4```

```nvm use 8```

# Install Intellij IDEA
```sudo apt install ubuntu-make```

```umake ide idea-ultimate```

### thinks to do
# gbedi for install Debian packages `.*deb`
```sudo apt install gdebi```
# enable ppa - ubuntu repos
```sudo apt-get install software-properties-common```

# tweaks - customize theme
```sudo add-apt-repository ppa:philip.scott/elementary-tweaks```

```sudo apt-get update```

```sudo apt-get install elementary-tweaks```

# vlc - videoplayer

```sudo apt install vlc```

# Programs for image editing

```sudo apt install gimp inkscape shutter```
