# Initial Setup
Just get everything up to date first
```
sudo apt update && sudo apt upgrade -y
```

Then setup nvidia drivers
in `Software & Updates` -> `Additional Drivers` Select an NVIDIA driver then click <kbd> Apply Changes </kbd>.

When I did this 580 was available but was giving me some issues with the monitors so I switched to 570 and it is working
***

# Boot Repair
Sometimes after installing a new partition, the boot options get messed up in the grub. This will install and run boot-repair, just run recommended will work in most cases and repair the grub for the boot so that all of the options show up correctly
```
sudo apt install software-properties-common; \
sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu $(lsb_release -sc) universe"; \
sudo add-apt-repository -y ppa:yannubuntu/boot-repair; \
sudo apt-get update; \
sudo apt-get install -y boot-repair && boot-repair
```
***

# Brave
Brave browser is needed for a lot of the next steps so get this installed next

```
sudo apt install curl && curl -fsS https://dl.brave.com/install.sh | sh
```

Sync brave with work profile (you will need to pull the sync code from the other partition first)
settings->sync->I have a Sync Code
enter the code
Set brave as default browser (system settings->default applications)

Then set up bitwarden for all of the password stuff
***

# Apt Installs

## Generic installs

```
sudo apt install htop vim vim-gtk3 curl git ssh git-gui usb-creator-gtk baobab avahi-daemon avahi-utils ipython3 python3-pip gparted exfat-fuse nmap pulseaudio tree vlc kdenlive gimp ffmpeg git-lfs shotwell mpv libreoffice texlive-full texstudio gnome-tweaks chrome-gnome-shell gnome-shell-extensions gir1.2-gtop-2.0 gir1.2-nm-1.0 gir1.2-clutter-1.0 gnome-system-monitor tmux guake zsh openjdk-11-jdk openjdk-11-jre -y
```

- `htop` -- shows system usage in terminal
- `vim` -- duh
- `vim-gtk3` -- this is what allows system clipboard to work within vim
- `curl` -- download stuff off the internet
- `ssh` -- to ssh
- `git-gui` -- pretty useful for the bigger commits to track what is getting pushed
- `usb-creator-gtk` -- (called startup disk creator) is good for making bootable drives
- `baobab` -- (called disk usage analyzer) useful for visualising storage usage
- `avahi-daemon` and `avahi-utils` -- nice to find hostnames and stuff on a network
- `ipython3` -- ipython
- `python3-pip` -- pip
- `gparted` -- for managing partitions with a ui
- `exfat-utils` `exfat-fuse` -- allow loading exfat formatted drives
- `nmap` -- used for finding ip addresses on your network
- `pulseaudio` -- audio tools. I use this for some notification sounds
- `tree` -- shows directory structure
- `git-lfs` -- handles large git files
- `vlc` -- Video playback
- `kdenlive` -- movie editor
- `gimp` -- Photoshop but free
- `ffmpeg` -- video clipping (also ffplay is the smoothest video playback)
- `shotwell` -- image cropping
- `mpv` -- really good video player
- `texlive-full` -- latex
- `texstudio` -- ide for latex. kinda clunky but works really well
- `gnome-tweaks` -- additional setting for gnome
- `chrome-gnome-shell` -- setup for gnome extentions in browser
- `gnome-shell-extensions` -- used for gnome extensions
- `gir1.2-gtop-2.0` `gir1.2-nm-1.0` `gir1.2-clutter-1.0` `gnome-system-monitor` -- requirements for gnome extenstions that I use
- `tmux` -- terminal multiplexer (makes anything work like terminator)
- `guake` -- drop down terminal starts on boot
- `zsh` -- zshell >> bash
- `openjdk-11-jdk` `openjdk-11-jre` -- Java

Then restart the computer here.

## Installs that require more setup
### inkscape/TexText
Inkscape is the open source adobe illustrator. This is available directly through apt, but this gets the latest version to allow for TexText integration
```
sudo add-apt-repository ppa:inkscape.dev/stable
sudo apt update
sudo apt install inkscape
```

### VSCode
This installs vscode from apt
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

# Environment Configuring

## Git Config
`git config --global user.email "jacobmoroniolson@gmail.com" && git config --global user.name "Jacob Olson"`

`git config --global credential.helper "cache --timeout=3600"`

This sets a timeout so you only have to log into gitlab/github once per hour when using https

## SSH Keys
`ssh-keygen -t rsa -b 4096 -C "jacobmoroniolson@gmail.com"`

Then add this new key into [gitlab](https://gitlab.com/-/user_settings/ssh_keys) and [github](https://github.com/settings/keys)

Then clone this project to be able to use the config files in it

## Gnome Plugnins
Make sure the gnome browser extension is installed then these are the gnome extenstions that I currently use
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
- `Easy Docker Containers` - This shows docker containers that are running

## tmux
Copy .tmux.conf from dotfiles to home directory

## guake 
run `guake --restore-preferences guake_prefs` (guake_prefs is a file in the ubuntu hacks repo)

For wayland, we need to create a keyboard shortcut for guake to show and hide

Settings -> Keyboard -> View and Customize Shortcuts -> Custom Shortcuts

I set it to <kbd> F2 </kbd> and the command is `guake -t`

## oh my zsh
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

## zshrc
I had a lot of times that I get my .zshrc and .aliases files out of sync. So what I did this time is just write my .zshrc to directly source the stuff in ubuntu hacks (assuming it is in ~/projects/ubuntu_hacks) then Instead of copying that file into the home directory, I just made a symlink to it in the home directory

`ln -s ~/projects/ubuntu_hacks/dotfiles/.zshrc ~/.zshrc`

I think having one for the .aliases file will be helpful too

`ln -s ~/projects/ubuntu_hacks/dotfiles/.aliases ~/.aliases`

## pylintrc
I have my pylintrc stuff configured to do pylint the way I like so just create a symlink for this one too
`ln -s ~/projects/ubuntu_hacks/dotfiles/.pylintrc ~/.pylintrc`

## ddterm
I am using this to configure like terminator (doesnt work with wayland)

To do this I am also just leaning into tmux.
In preferences: 
 - Turn off animation
 - Command -> Custom Command: `tmux new-session \; split-window -h \; split-window -v \; select-pane -t 1 \; split-window -v`
 - Keyboard Shortcuts: 
   - Toggle Terminal Window: <kbd>F1</kbd>
   - Disable Increase Window Size and Decrease Window Size

## ipython setup
copy `ipython_config.py` from this repo into `~/.ipython/profile_default` to automatically import numpy and matplotlib into ipython

## vim
cmake is required for for the setupvim script I just apt installed it with 

`sudo apt install cmake`

install and setup vim with `./setupvim.sh` in repo

## Java
add these lines to you .bashrc or .zshrc

```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

## Mounting Stroage drive
in `/etc/fstab` add this line to the end 
```
/dev/nvme1n1p1 /mnt/storage ext4 defaults  0  0
```
NOTE: This will mount drive /dev/nvme1n1p1 to /mnt/storage permanently. So make sure that drive is configured to the one that you want for it 

UPDATE: the partition numbers can change so there is a safer way to do this:
 1. use the gui to mount the drive into /media (just open the drive up so you can see its contents) pay attention where it is mounted
 2. run `lsblk -f` to see where this drive is located: 
    Example:
```
nvme0n1
└─nvme0n1p1
         ext4   1.0   Storage f4b8582f-84d6-4ee3-bdc3-96f5c86b8ebd  300.8G    63% /media/jacobolson/Storage
```
  3. This means the storage drive (currently mounted at /media/jacobolson/Storage) is nvme0n1p1
  4. run `blkid /dev/nvme0n1p` (or whatever the location is). It will return something like this
```
/dev/nvme0n1p1: LABEL="Storage" UUID="f4b8582f-84d6-4ee3-bdc3-96f5c86b8ebd" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="89848ea5-f5ec-4e84-ba01-6c181a0478c9"
```
  5. then copy the UUID and mount that in /etc/fstab:
```
UUID="f4b8582f-84d6-4ee3-bdc3-96f5c86b8ebd" /mnt/storage ext4 defaults  0  0
```

then add a symlink `ln -s /mnt/storage ~/Logs`

## Internal Audio shortcut
When plugging into a dock, sometimes the audio gets messed up so this is a hot key to set everything back to the internal speaker and microphone

Settings -> Keyboard -> View and Customize Shortcuts -> Custom Shortcuts

I set it to <kbd> Shift </kbd> + <kbd> F1 </kbd>

and the command is `bash /home/jacobolson/projects/ubuntu_hacks/helper_scripts/set_internal_audio.sh`
***

# DroneHunter Dev
```
git clone git@gitlab.com:fortem/dronehunter/dronehunter-dev.git
git submodule synce --recursive
git submodule update --init --recursive
./scripts/update.sh
./scripts/setup.sh
./scripts/build.sh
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

# Other Software
## IntelliJ Products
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

Also even with those changes, I needed some of the tests to have some additional environment flags in order to work.

To get this working you need to create a new template in clion for Google Tests and CMake Applications To do this click the 3 dots on the test run in the upper bar and edit configuration 
<img width="832" height="571" alt="image" src="https://github.com/user-attachments/assets/b636f1d8-3aea-401f-b524-9ffaa8936287" />
Then click `Edit configuration templates...`
Then in CMake Application 
<img width="180" height="38" alt="image" src="https://github.com/user-attachments/assets/7533876b-b66d-4f7a-985d-802dc2eb7e1b" />
and Google Test 
<img width="129" height="35" alt="image" src="https://github.com/user-attachments/assets/3558d5c0-4926-40f1-a2b0-769c33e4c908" />
add this into the Environment Variables field:
```
AMENT_PREFIX_PATH=/home/jacobolson/projects/dronehunter-dev/src/production/anansi_ros/install:/opt/ros/jazzy;LD_LIBRARY_PATH=/home/jacobolson/projects/dronehunter-dev/src/production/anansi_ros/install/lib:/opt/ros/jazzy/lib:$LD_LIBRARY_PATH
```
## TexText
[Instructions](https://textext.github.io/textext/install/linux.html) Plugin for inkscape. This is used for creating latex text in figures. Just follow the instructions there

## Mono/Mission Planner
 [Instructions](https://ardupilot.org/planner/docs/mission-planner-installation.html)

## Tracker
 [Instructions](https://opensourcephysics.github.io/tracker-website/) Physics tracker software (use for net modeling)

# Cyber Security
Get the files from Noel
 - Velociraptor
 - Arctic Wolf
 - There was another one

# Sleeping and waking up fix
As of right now, when I try to wake my computer up from a suspend. Most of the UI doesnt render. Apparently this is a bug with wayland and the GPU. So to fix it you essentially tell the GPU to back up its VRAM and then when it wakes up it is supposed to recover. [here](https://www.reddit.com/r/linux_gaming/comments/1m5zgie/gnome_desktop_issue_after_wake_up_rtx5090/) is the thread I found this on

 - create a file `sudo vim /etc/modprobe.d/nvidia-preserve-vram.conf`
 - Add the following to the file
```
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_TemporaryFilePath=/var/tmp # I think the default is /tmp, pick another path if you want
```
 - The run the following in order
```
sudo systemctl unmask nvidia-suspend.service nvidia-resume.service nvidia-hibernate.service
sudo systemctl enable nvidia-suspend.service nvidia-resume.service nvidia-hibernate.service
sudo update-initramfs -u
```
 - Then reboot
 - You can verify it is working with this `cat /proc/driver/nvidia/params | grep PreserveVideoMemoryAllocations`


# System Settings
***
 - Dark Mode
 - Icon Size -- Small
 - Tray Icon Size -- 34
 - for some reason on U24 the terminal text is huge So i just set that to monospace 11
 - Set time to use AM/PM (System -> Date and Time)
 - turn off terminal beeping `gsettings set org.gnome.desktop.sound event-sounds false`
 - disable caps lock (using gnome-tweaks) Keyboard->Caps Lock Behavior : Make Caps Lock an additional Ctrl





