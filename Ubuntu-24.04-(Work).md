# Initial Setup
***
```
sudo apt update && sudo apt upgrade -y
```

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
`sudo apt install htop vim vim-gtk3 curl git ssh git-gui usb-creator-gtk baobab avahi-daemon avahi-utils ipython3 python3-pip gparted, exfat-utils exfat-fuse nmap pulseaudio tree`

the usb-creator-gtk (called startup disk creator) is good for making bootable drives
baobab (called disk usage analyzer)
the avahi stuff is nice to find hostnames and stuff on a network

## Other tools
`sudo apt install vlc kdenlive inkscape gimp ffmpeg git-lfs shotwell mpv libreoffice`

vlc -- Video playback
kdenlive -- movie editor
Inkstape -- Adobe Illustrator but free
Gimp -- Photoshop but free
ffmpeg -- video clipping (also ffplay is the smoothest video playback)
git-lfs -- handles large git files
shotwell -- image cropping
mpv -- really good video player

# Git Configuring
***
## Git Config
`git config --global user.email "jacobmoroniolson@gmail.com" && git config --global user.name "Jacob Olson"`

`git config --global credential.helper "cache --timeout=3600"`

This sets a timeout so you only have to log into gitlab/github once per hour when using https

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

- restart after insalling these
- These are the extensions that I have set up right now
  - `TopHat` - Computer monitor (Realtime core, memory, storage, network)
    - I edit this one to update more frequently. default is like 1 hz.
    - The file is `~/.local/share/gnome-shell/extensions/tophat@fflewddur.github.io/vitals.js
      - Then edit line 11 `SummaryIntervalDefault`. I set it to 0.5 and then did the "Fast" update rate 
  - `Frippery Move Clock` - Moves clock to the right for more room for extensions
  - `OpenWeather` - Weather forecast and conditions
  - `system-monitor-next` - Configurable computer status history
  - `ddterm` - auto hide terminal compatible with wayland (replacing terminator for me)
    - I configure this to launch with F1 and to launch tmux 4 terminals
  - `caffeine` - This is a quick button click to prevent computer from sleeping
  - `LAN IP Address` - This shows my ip address in the top bar

## Workflow tools
`sudo apt install tmux guake zsh`
### tmux - Terminal multiplexer. Copy .tmux.conf from dotfiles to home directory
### guake - awesome show-hide terminal. run `guake --restore-preferences guake_prefs` (guake_prefs is a file in the ubuntu hacks repo)
### oh my zsh (because you arent alive unless you are doing zshell
 - run the following line to install oh-my-zsh
`sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
 - copy the .zshrc file into the home directory
 - then run to change shells to z shell

`chsh -s /bin/zsh $USER`
 - you will need to log out for this to take effect
 - also don't forget to change the ros sourced stuff from devel/setup.bash to devel/setup.zsh
 - I have some modified changes to the zsh theme that I use to show some extra info. to get that. `cd .oh-my-zsh` then I do the following:
    - `git remote add github git@github.com:jacobmoroni/ohmyzsh.git` (Adds my repo as an alternative remote called github)
    - `git checkout github/add-stash-info` (checks out the latest hash of my branch)
    - `git switch -c add-stash-info` (creates a new local branch for this)
    - then to push it up, I just do a `git push --mirror github` this allows me to pull in the latest oh-my-zsh changes when I want. There is probably a better way to do this, but this is how I am doing it so far
 - Apply my settings by copying the `.zshrc` config from the dotfiles in ubuntu-hacks to the home directory

Zsh by default will error if an empty for loop is found. there are some of the aliases that can do this (bash just fails silently) to match that behavior we need to do `setopt no_nomatch` this will allow for those cases to fail silently

### ddterm configuration
I am using this to configure like terminator (doesnt work with wayland)

To do this I am also just leaning into tmux.
In preferences: 
 - Turn off animation
 - Command -> Custom Command: `tmux new-session \; split-window -h \; split-window -v \; select-pane -t 1 \; split-window -v`
 - Keyboard Shortcuts: 
   - Toggle Terminal Window: <kbd>F1<\kbd>
   - Disable Increase Window Size and Decrease Window Size

### ipython setup
copy `ipython_config.py` from this repo into `~/.ipython/profile_default` to automatically import numpy and matplotlib into ipython

### VIM
cmake is required for for the setupvim script I just apt installed it with 

`sudo apt install cmake`

install and setup vim with `./setupvim.sh` in repo
***

# Install VSCode
```
sudo apt-get install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
rm -f packages.microsoft.gpg

sudo apt install apt-transport-https
sudo apt update
sudo apt install code
```

# JAVA
`sudo apt install openjdk-11-jdk openjdk-11-jre`

add these lines to you .bashrc or .zshrc

```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

# DroneHunter Dev
***
```
git clone git@gitlab.com:fortem/dronehunter/dronehunter-dev.git
git submodule synce --recursive
git submodule update --init --recursive
./scripts/update.sh
./scripts/setup.sh
./scripts/build.sh
```

# IntelliJ Products
***
Just using the [intellij toolbox](https://www.jetbrains.com/help/clion/installation-guide.html#toolbox_linux) has proven to be the most stable way to do this

Then follow this [guide](https://fortemtech.atlassian.net/wiki/spaces/DS/pages/729972775/DroneHunter+CLion+Guide) for setting up the projects with CLion

I had to set up clion a bit different to get this to work. 
CMAKE OPTIONS:
```
-DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=1 -DENABLE_COVERAGE=1 -DPython3_EXECUTABLE=/usr/bin/python3
```
ENVIRONMENT
```
AMENT_PREFIX_PATH=/home/jacobolson/projects/dronehunter-dev/src/production/anansi_ros/install:/opt/ros/jazzy;CMAKE_PREFIX_PATH=/home/jacobolson/projects/dronehunter-dev/src/production/anansi_ros/install:/opt/ros/jazzy;PYTHONPATH=/home/jacobolson/projects/dronehunter-dev/src/production/anansi_ros/install/lib/python3.12/site-packages:/opt/ros/jazzy/lib/python3.12/site-packages
```

# PWA Shortcuts. 

Looks like Brave updated how to install shortcuts for sites. Now the way to do it is 
- go to the site, then in the search bar click this icon 

![image](https://github.com/user-attachments/assets/7be91ed3-7a6c-4052-a5e2-b8c347958ed0)
- then click install

![image](https://github.com/user-attachments/assets/a38f5572-911f-48d5-a81f-4db82f8c00b3)
- then add it to favorites if you want to keep it on your bar

I do this for Teams and Outlook
***

# Mounting Stroage drive
in `/etc/fstab` add this line to the end `/dev/nvme1n1p1 /mnt/storage ext4 defaults  0  0`
then add a symlink `ln -s /mnt/storage ~/Logs`

# Other Software
 - TexStudio - Editor for latex. pretty good `sudo apt install texlive-full texstudio`
 - [TexText](https://textext.github.io/textext/install/linux.html) Plugin for inkscape. This is used for creating latex text in figures. Just follow the instructions there
 - [Mono/Mission Planner](https://ardupilot.org/planner/docs/mission-planner-installation.html)
 - [Tracker](https://opensourcephysics.github.io/tracker-website/) Physics tracker software (use for net modeling)

# System Settings
***
 - Dark Mode
 - Icon Size -- Small
 - Tray Icon Size -- 34
 - for some reason on U24 the terminal text is huge So i just set that to monospace 11
 - Set time to use AM/PM (System -> Date and Time)
 - turn off terminal beeping (in terminal settings)
 - disable caps lock (using gnome-tweaks) Keyboard->Caps Lock Behavior : Make Caps Lock an additional Ctrl





