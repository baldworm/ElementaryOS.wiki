sudo apt-get firmware-b43-installer - не помогло

sudo apt-get update

sudo apt-get --reinstall install bcmwl-kernel-source

sudo modprobe -r b43 ssb wl brcmfmac brcmsmac bcma

sudo modprobe wl


sudo modprobe b43 - заработало!!!

sudo apt-get remove --purge bcmwl-kernel-source - ибо при запуске перебивал b43. мб команда не правильная, по памяти

# install guake
sudo apt-get install guake



### Установка npm

sudo mkdir /usr/lib/nodejs

sudo tar -xJvf node-v6.5.0-linux-x64.tar.xz -C /usr/lib/nodejs 

sudo mv /usr/lib/nodejs/node-v6.5.0-linux-x64 /usr/lib/nodejs/node-v6.5.0

sudo ln -s /usr/lib/nodejs/node-v6.11.4/bin/node /usr/bin/node

sudo npm i -g npm@latest

### thinks to do
# gbedi
sudo apt install gdebi
# enable ppa
sudo apt-get install software-properties-common

# tweaks 
sudo add-apt-repository ppa:philip.scott/elementary-tweaks
sudo apt-get update
sudo apt-get install elementary-tweaks

# vlc
sudo apt install vlc

# drawing

sudo apt install gimp inkscape shutter
