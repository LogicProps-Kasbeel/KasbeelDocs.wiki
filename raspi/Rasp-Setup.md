
# Github
- [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

1. Generate ssh key
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

2. Copy public key
```
cat ~/.ssh/id_ed25519.pub
```

3. Go to Github/settings/SSH/New SSH key and add

4. Test connection
```
ssh -T git@github.com
```

# Setup Bash
Edit .bashrc and add
```
# Add git branch if its present to PS1
parse_git_branch() {
 git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
if [ "$color_prompt" = yes ]; then
 PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;31m\]$(parse_git_branch)\[\033[00m\]\$ '
else
 PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w$(parse_git_branch)\$ '
fi
```

# Node Red
[Running node-red on Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)

Run:
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

Utils:
- `node-red-start` - this starts the Node-RED service and displays its log output. Pressing Ctrl-C or closing the window does not stop the service; it keeps running in the background
- `node-red-stop` - this stops the Node-RED service
- `node-red-restart` - this stops and restarts the Node-RED service
- `node-red-log` - this displays the log output of the service

**AutoStart on Boot**
Enable
```
sudo systemctl enable nodered.service
```

Disable
```
sudo systemctl disable nodered.service
```

**Symbolic Link to project**
```
ln -s  ~/.node-red/projects/control-Kasbeel ~/control-Kasbeel
```




# Setup Fixed Ip
> Bookworm uses NetworkManager which has graphical and cli configuration/status tools.

**Check connection name with**
```bash
kasbeel@kasbeel:~$ nmcli con show
NAME                UUID                                  TYPE      DEVICE 
Wired connection 1  78f189c7-a513-394c-9cf3-cd6b4b151129  ethernet  eth0   
lo                  715eb882-caba-4a62-b00c-f1861f64acfb  loopback  lo     
preconfigured       85b28655-0751-4500-b754-5830bcf03fb0  wifi      wlan0 
```

**Change name**
```bash
sudo nmcli connection modify "Wired connection 1" connection.id wiredcasa
```

**Change `eht0` ip**
```bash 
sudo nmcli con mod wiredcasa ipv4.addresses 192.168.1.80/24

sudo nmcli con mod wiredcasa ipv4.gateway 192.168.1.1

sudo nmcli con mod wiredcasa ipv4.dns 192.168.1.1

sudo nmcli con mod wiredcasa ipv4.method manual

# Save Changes
sudo nmcli con up wiredcasa
```
Can view cahnges  **`/etc/NetworkManager/system-connections/wiredcasa.nmconnection`** 


**Edit the NetworkManager configuration file:**
```bash
sudo nano /etc/NetworkManager/system-connections/wiredcasa.nmconnection
```

**Add static IP configuration**
```
[ipv4]
method=manual
address1=192.168.1.80/24
gateway=192.168.1.1
dns=192.168.1.1
```


Save and restart Network Manager
```bash
sudo systemctl restart NetworkManager
```

Verify Changes
```bash
nmcli connection show YOUR_CONNECTION_NAME | grep IP4.ADDRESS
```

