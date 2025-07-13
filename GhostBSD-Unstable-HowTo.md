For the adventurous grab the most recent GhostBSD Mate ISO, configure `/etc/pkg/GhostBSD.conf` to use the unstable repos:

```
GhostBSD_Unstable: {
  url: "https://pkg.ghostbsd.org/unstable/${ABI}/latest",
  enabled: yes
}

GhostBSD_Unstable_base: {
  url: "https://pkg.ghostbsd.org/unstable/${ABI}/base",
  enabled: yes
}%
```

Perform a full upgrade of the system, reboot, and then run the following command to install Gershwin:

```
sudo pkg install gershwin-desktop
```

The ISO takes care of this but For the best expereince also migrate your home user folder replacing username with your username:

```
sudo pkg install rsync
sudo mkdir -p /Users/username
sudo chown username:username /Users/username
sudo rsync -avh /home/username/ /Users/username/
sudo vipw
```
Finally change your default shell to /usr/local/bin/zsh or at least change to zsh in Terminal.app preferences if planning to use the terminal.

```
chsh
touch .zshrc
```

After logging out of Mate you should see a new Gershwin session in LightDM.  