# Initial Setup
***
`sudo apt update`

`sudo apt upgrade -y`

# Boot Repair
***
Sometimes after installing a new partition, the boot options get messed up in the grub. This will install and run boot-repair, just run recommended will work in most cases and repair the grub for the boot so that all of the options show up correctly
```
sudo apt install software-properties-common; \
sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu $(lsb_release -sc) universe"; \
sudo add-apt-repository -y ppa:yannubuntu/boot-repair; \
sudo apt-get update; \
sudo apt-get install -y boot-repair && boot-repair
```
# Brave
***
`sudo apt install curl`

Install Brave browser

`curl -fsS https://dl.brave.com/install.sh | sh`

Sync brave with work profile (you will need to pull the sync code from the other partition first)
settings->sync->I have a Sync Code
enter the code
Set brave as default browser (system settings->default applications)

Then set up bitwarden for all of the password stuff

# Apt installs
***
`sudo apt install htop vim vim-gtk3 curl git ssh git-gui usb-creator-gtk baobab avahi-daemon avahi-utils ipython3 python3-pip gparted`

the usb-creator-gtk (called startup disk creator) is good for making bootable drives
baobab (called disk usage analyzer)
the avahi stuff is nice to find hostnames and stuff on a network

## Other tools
`sudo apt install vlc kdenlive inkscape gimp ffmpeg git-lfs shotwell mpv`

vlc -- Video playback
kdenlive -- movie editor
Inkstape -- Adobe Illustrator but free
Gimp -- Photoshop but free
ffmpeg -- video clipping (also ffplay is the smoothest video playback)
git-lfs -- handles large git files
shotwell -- image cropping
mpv -- really good video player

# Git
***
## Git Config
`git config --global user.email "jacobmoroniolson@gmail.com" && git config --global user.name "Jacob Olson"`
## SSH Keys
`ssh-keygen -t rsa -b 4096 -C "jacobmoroniolson@gmail.com"`

Then add this new key into [gitlab](https://gitlab.com/-/user_settings/ssh_keys) and [github](https://github.com/settings/keys)

Then clone this project to be able to use the config files in it

# UI Tools
***
## Gnome Plugnins
Start with the installs to enable gnome extensions

`sudo apt install gnome-tweaks chrome-gnome-shell gnome-shell-extensions`

Then these are some prerequisites for the the plugins i use
`sudo apt install gir1.2-gtop-2.0 gir1.2-nm-1.0 gir1.2-clutter-1.0 gnome-system-monitor`

## Workflow tools
`sudo apt install tmux guake zsh`





