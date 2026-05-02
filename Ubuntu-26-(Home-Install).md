# Setup
I tried a different approach this time -- using claude first

I had claude look at the installs that I had and largely re-installed a lot of those with some scripts. It worked ok but didnt do any of the custom ppa stuff

## Storage Partitions

I also now have split my drive to a ping-pong approach where i am trying to put 2 small linux partitions (to upgrade) and then a larger storage partition connected to both where most home directories actually symlink to that

In `etc/fstab` add 
```
UUID=<partition uuid (lots of random numbers and letters)> /mnt/storage ext4 defaults 0 2
```
This mounts it to /mnt/storage

then in home 
<img width="522" height="302" alt="image" src="https://github.com/user-attachments/assets/88e87694-3084-42bb-a4dc-f49785119163" />
Most directories are just simlinked there. then I dont have to copy stuff back and forth when I upgrade because it is all there

Still trying to decide how much of that I want

# Nvidia drivers
ubuntu 26 got rid of software & updates. The driver actually came preinstalled for me this time from the ubuntu 26 install but I found this is probably a pretty good way to do it:

```
ubuntu-drivers devices # list devices and show recommended drivers
sudo ubuntu-drivers install # install recommended automatically
# or
sudo apt install nvidia-driver-595 # to install a specific one
```

# Brave
Brave browser is needed for a lot of the next steps so get this installed next

```
sudo apt install curl && curl -fsS https://dl.brave.com/install.sh | sh
```

Sync brave with personal profile (you will need to pull the sync code from the other partition first)
settings->sync->I have a Sync Code
enter the code
Set brave as default browser (system settings->default applications)

Then set up bitwarden for all of the password stuff
***

# Extra Apps
Libation (awesome audible backup) need to copy over .local/share/Libation to keep old library

#Gnome Plugins
Some are not ported yet to get these to work, you can copy the old ones over `~/.local/share/gnome-shell/extenstions/...` and then change the metadata.json file to make sure shell version 50 is included. then just claude up the rest lolz

Other than this, i mostly followed the u24 work one. 



