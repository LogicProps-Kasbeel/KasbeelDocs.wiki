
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

# 