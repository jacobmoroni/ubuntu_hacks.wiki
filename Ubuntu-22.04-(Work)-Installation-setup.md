## Initial Setup
`sudo apt update`

`sudo apt install -y`

open software & updates -> other drivers to make sure nvidia driver is set up (in this case it was already)

## Boot Repair
Sometimes after installing a new partition, the boot options get messed up in the grub. This will install and run boot-repair, just run recommended will work in most cases and repair the grub for the boot so that all of the options show up correctly

```
sudo apt install software-properties-common; \
sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu $(lsb_release -sc) universe"; \
sudo add-apt-repository -y ppa:yannubuntu/boot-repair; \
sudo apt-get update; \
sudo apt-get install -y boot-repair && boot-repair
```

## Brave
`sudo apt install curl`

Install Brave browser

`curl -fsS https://dl.brave.com/install.sh | sh`

Sync brave with work profile (you will need to pull the sync code from the other partition first)
settings->sync->I have a Sync Code
enter the code
