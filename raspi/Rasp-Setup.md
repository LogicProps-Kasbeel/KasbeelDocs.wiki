
# Raspian Desktop

1. Install raspberry Pi Imager: https://www.raspberrypi.com/software/

2. Choose Device: RASPBERRY PI

3. Operating System: RASPBERRY PI OS (64-BIT)

4. Choose Storage

5. Enable SSH with custom settings:
   - hostname: kasbeel
   - Enable SSH authentication

6. Write and boot Pi 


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

sudo nmcli con mod wiredcasa ipv4.dns 8.8.8.8

sudo nmcli con mod wiredcasa ipv4.method manual

# Save Changes
sudo nmcli con up wiredcasa
```
Can view changes  **`/etc/NetworkManager/system-connections/wiredcasa.nmconnection`** 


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
### 1. Install and run 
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

### 2. AutoStart on Boot
Enable
```
sudo systemctl enable nodered.service
```

Disable
```
sudo systemctl disable nodered.service
```

### 3. Enabling projects

Edit `.node-red/settings.js`

**Enable projects**
```javascript
projects: {
      /** To enable the Projects feature, set this value to true */
      enabled: true,
      workflow: {
          /** Set the default projects workflow mode.
           *  - manual - you must manually commit changes
           *  - auto - changes are automatically committed
           * This can be overridden per-user from the 'Git config'
           * section of 'User Settings' within the editor
           */
          mode: "manual"
      }
  },
```


**Symbolic Link to project**
```
ln -s  ~/.node-red/projects/control-Kasbeel ~/control-Kasbeel
```



### 4. Secure NodeRed
[Securing Node-Red](https://nodered.org/docs/user-guide/runtime/securing-node-red)

#### Generate password hash
```sh
node-red admin hash-pw
```

#### Username and authentication

To enable user authentication on the Editor and Admin API, uncomment the adminAuth property in your settings file:
```javascript
adminAuth: {
    type: "credentials",
    users: [
        {
            username: "admin",
            password: "$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.",
            permissions: "*"
        },
        {
            username: "george",
            password: "$2b$08$wuAqPiKJlVN27eF5qJp.RuQYuy6ZYONW7a/UWYxDTtwKFCdB8F19y",
            permissions: "read"
        }
    ]
}
```





# Mosquitto
To install the Mosquitto broker on a Raspberry Pi, you can follow these steps. Mosquitto is a popular MQTT broker that facilitates communication between IoT devices.

1. **Update Package List:**
   Open a terminal on your Raspberry Pi and update the package list:

   ```bash
   sudo apt update && sudo apt upgrade
   ```

2. **Install Mosquitto:**
   Install the Mosquitto broker:

   ```bash
   sudo apt install -y mosquitto mosquitto-clients
   ```

3. **Configure MQTT for user ans password**
   Edit broker configuration
   ```bash
   sudo nano /etc/mosquitto/mosquitto.conf
   ```

   At the bottom of this file, you should see the line:
   ```
   include_dir /etc/mosquitto/conf.d
   ```

   Go to `/etc/mosquitto/conf.d` and add custom config file: 
   ```bash
   sudo nano /etc/mosquitto/conf.d/kasbeel.conf
   ```

   Add the following lines to the bottom of the file
   ```
   allow_anonymous false
   password_file /etc/mosquitto/pwfile
   listener 1883
   ```

   Create user and password, replacing `username` and typing out the password
   ```bash
   sudo mosquitto_passwd -c /etc/mosquitto/pwfile username
   ```

   Reboot 
   ```bash
   sudo reboot
   ```

4. **Check the mosquitto service**
   During the installation, the Mosquitto service should start automatically. You can check its status with:

   ```bash
   sudo systemctl status mosquitto
   ```

   If it's not running, you can start it with:

   ```bash
   sudo systemctl start mosquitto
   ```

   To enable Mosquitto to start on boot, use:

   ```bash
   sudo systemctl enable mosquitto
   ```

5. **Test Mosquitto:**
   You can test the Mosquitto broker by subscribing to a topic and publishing a message. Open two terminal windows:

   Terminal 1 (Subscribe):
   ```bash
   mosquitto_sub -h localhost -t test/topic
   ```

   Terminal 2 (Publish):
   ```bash
   mosquitto_pub -h localhost -t test/topic -m "Hello, MQTT!"
   ```

   You should see the message "Hello, MQTT!" appearing in the first terminal.







# Remote connection

### 1. Set Up Port Forwarding on Your Router
Log into your router’s web interface. This is typically done by entering the router’s IP address in a web browser (e.g., `192.168.1.1`).

Look for the Port Forwarding section. The exact location and terminology might vary depending on your router’s brand and model. Once found, add two new port forwarding rules:

- **Rule 1**: For SSH
  - **External Port**: 22
  - **Internal Port**: 22
  - **Internal IP Address**: The static IP address of your Raspberry Pi (e.g., `192.168.1.80`)
  - **Protocol**: TCP

- **Rule 2**: For Node-RED (Port 1880)
  - **External Port**: 1880
  - **Internal Port**: 1880
  - **Internal IP Address**: The static IP address of your Raspberry Pi (e.g., `192.168.1.80`)
  - **Protocol**: TCP

Save the settings.

### 2. Secure Your SSH (Optional but Recommended)
For better security, consider changing the default SSH port and using key-based authentication.

#### Change SSH Port
Edit the SSH configuration file:
```sh
sudo nano /etc/ssh/sshd_config
```
Find the line `#Port 22` and change it to another port (e.g., `Port 2222`). Save and exit.

Restart the SSH service:
```sh
sudo systemctl restart ssh
```

Update the port forwarding rule for SSH on your router to match the new port.

#### Set Up SSH Key-Based Authentication
Generate a key pair on your local machine:
```sh
ssh-keygen -t rsa
```
Copy the public key to your Raspberry Pi:
```sh
ssh-copy-id -i ~/.ssh/id_rsa.pub pi@192.168.1.100
```

Disable password authentication by editing the SSH configuration file:
```sh
sudo nano /etc/ssh/sshd_config
```
Find the line `#PasswordAuthentication yes` and change it to `PasswordAuthentication no`. Save and exit.

Restart the SSH service:
```sh
sudo systemctl restart ssh
```

### 3. Download DuckDNS
https://www.duckdns.org/install.jsp

Login to DuckDns and create a domain



then lets make a directory to put your files in, move into it and make our main script 
```sh
mkdir duckdns
cd duckdns
nano duck.sh
```

Paste the following:
```
echo url="https://www.duckdns.org/update?domains=kasbeel&token=a7c4d0ad-114e-40ef-ba1d-d217904a50f2&ip=" | curl -k -o ~/duckdns/duck.log -K -
```
Replace token with user token. Save and exit

#### Crontab job
Make file executable
```sh
chmod 700 duck.sh
```
next we wil be using the cron process to make the script get run every 5 minutes
```sh
crontab -e
```
```
*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```

The final task for Raspbmc is to make the cron autostart on reboot for Raspbian you don't need to do this
first we simply manualy start the crontab
```sh
sudo service cron start
```

### 4. Accessing Your Raspberry Pi from Outside Your Network
Use URL `http://kasbeel.duckdns.org`:

- For SSH (if you changed the port to 2222):
  ```sh
  ssh -p 2222 pi@<your-external-ip>
  ```
- For Node-RED (port 1880):
  Open a web browser and navigate to:
  ```
  http://<your-external-ip>:1880
  ```



# Update over the Air 
### 1. Build Binary file
In Arduino IDE: **Sketch > Export compiled Binary**
![image](https://github.com/user-attachments/assets/fca777ba-0d12-41af-957c-f6bf3fee7b1e)

Binary file generated to folder


### 2. Run espota script

[Download espota.py script](https://github.com/esp8266/Arduino/blob/master/tools/espota.py)

Can also be found in `control-Kasbeel/scripts` folder

```sh
python espota.py -d -i <ip> -f <esp8266-binary-file>
```


