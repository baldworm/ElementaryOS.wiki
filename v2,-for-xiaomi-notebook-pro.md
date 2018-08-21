# После установки elementary os 0.4.1

>`sudo apt update`

>`sudo apt upgrade`

>`sudo apt install software-properties-gtk`

>`sudo software-properties-gtk`

>`sudo apt update`

>`sudo apt upgrade`
####Значок нвидиа
>`sudo add-apt-repository ppa:nilarimogard/webupd8`
>
>`sudo apt-get update`
>
>`sudo apt-get install prime-indicator`
###Установка драйверов интел
> `cd /tmp/`
> 
>`wget http://git.kernel.org/cgit/linux/kernel/git/firmware/linux-firmware.git/tree/i915/skl_guc_ver6_1.bin`
>
>`wget http://git.kernel.org/cgit/linux/kernel/git/firmware/linux-firmware.git/tree/i915/kbl_dmc_ver1_01.bin`
>
>`sudo cp /tmp/kbl_dmc_ver1_01.bin /lib/firmware/i915/kbl_dmc_ver1.bin`
>
>`sudo cp /tmp/skl_guc_ver6_1.bin /lib/firmware/i915/skl_guc_ver6.bin`
>
>`sudo  update-initramfs -k $(uname -r) -u`

### System monitor
>`sudo apt install gnome-system-monitor`
### Tweaks
>`sudo add-apt-repository ppa:philip.scott/elementary-tweaks`
>
>`sudo apt-get update`
>
>`sudo apt-get install elementary-tweaks`
#### Guake
>`sudo apt-get install guake`
#### GDebi package installer
>`sudo apt install gdebi`
#### Midnight commander
>`sudo apt-get install mc`

#### Установка nvm,npm

>`sudo apt-get update`
>
>`sudo apt-get install build-essential libssl-dev`
>
>`curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh`
>
>`bash install_nvm.sh`
>
>`source ~/.profile`
>
>`nvm install 8.9.4`
>
>`nvm use 8`

#### Установка IDEA
>`sudo add-apt-repository ppa:ubuntu-desktop/ubuntu-make`
>
>`sudo apt update`
>
>`sudo apt install ubuntu-make`
>
>`sudo apt dist-upgrade`
>
>`umake ide idea-ultimate`
#### Установка Жестов
>`sudo gpasswd -a $USER input`
>
>`sudo apt-get install xdotool wmctrl libinput-tools`
>
>`git clone http://github.com/bulletmark/libinput-gestures`
>
>`cd libinput-gestures`
>
>`sudo ./libinput-gestures-setup install`
#### Установка fingerprint
>`sudo add-apt-repository ppa:fingerprint/fingerprint-gui`
>
>`sudo apt-get update`
>
>`sudo apt-get install libbsapi policykit-1-fingerprint-gui fingerprint-gui`
>
>You need to relogin now
>
>

#### Установка sublime 3
>`sudo add-apt-repository ppa:webupd8team/sublime-text-3`
>
>`sudo apt-get update`
>
>`sudo apt-get install sublime-text-installer`

### Tomcat
>`sudo groupadd tomcat`
>
>`sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat`
>
>`cd /tmp`
>
>`curl -O http://apache.mirrors.ionfish.org/tomcat/tomcat-8/v8.5.5/bin/apache-tomcat-8.5.5.tar.gz`
>
>`sudo mkdir /opt/tomcat`
>
>`sudo tar xzvf apache-tomcat-8*tar.gz -C /opt/tomcat --strip-components=1`
>
>`cd /opt/tomcat`
>
>#Give the tomcat group ownership over the entire installation directory:
>
>`sudo chgrp -R tomcat /opt/tomcat`
>
>#Next, give the tomcat group read access to the conf directory and all of its contents, and execute access to the directory itself:
>
>`sudo chmod -R g+r conf`
>
>`sudo chmod g+x conf`
>
>#Make the tomcat user the owner of the webapps, work, temp, and logs directories:
>
>`sudo chown -R tomcat webapps/ work/ temp/ logs/`

