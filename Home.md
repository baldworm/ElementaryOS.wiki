# Заставляем wifi работать

sudo apt-get firmware-b43-installer - не помогло

sudo apt-get update

sudo apt-get --reinstall install bcmwl-kernel-source

sudo modprobe -r b43 ssb wl brcmfmac brcmsmac bcma

sudo modprobe wl


sudo modprobe b43 - заработало!!!

sudo apt-get remove --purge bcmwl-kernel-source - ибо при запуске перебивал b43. мб команда не правильная, по памяти

# install guake
sudo apt-get install guake



# Установка nvm,npm

sudo apt-get update
sudo apt-get install build-essential libssl-dev
curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh
bash install_nvm.sh
source ~/.profile
nvm install 8.9.4
nvm use 8

# Установка IDEA
sudo apt install ubuntu-make
umake ide idea-ultimate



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
