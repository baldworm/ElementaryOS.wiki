sudo apt-get firmware-b43-installer - не помогло

sudo apt-get update

sudo apt-get --reinstall install bcmwl-kernel-source

sudo modprobe -r b43 ssb wl brcmfmac brcmsmac bcma

sudo modprobe wl


sudo modprobe b43 - заработало!!!

sudo apt-get remove --purge bcmwl-kernel-source - ибо при запуске перебивал b43. мб команда не правильная, по памяти