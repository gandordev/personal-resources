# Configure Wi-Fi on Ubuntu Server

**Based on: [https://youtu.be/Dacn58kgMXA**](https://youtu.be/Dacn58kgMXA)

## Download dependencies

* [https://code.launchpad.net/ubuntu/stonking/amd64/wpasupplicant/2:2.11-0ubuntu5](https://code.launchpad.net/ubuntu/stonking/amd64/wpasupplicant/2:2.11-0ubuntu5)
* [https://code.launchpad.net/ubuntu/resolute/amd64/libnl-3-200/3.12.0-2](https://code.launchpad.net/ubuntu/resolute/amd64/libnl-3-200/3.12.0-2)
* [https://code.launchpad.net/ubuntu/resolute/amd64/libnl-genl-3-200/3.12.0-2](https://code.launchpad.net/ubuntu/resolute/amd64/libnl-genl-3-200/3.12.0-2)
* [https://code.launchpad.net/ubuntu/resolute/amd64/libnl-route-3-200/3.12.0-2](https://code.launchpad.net/ubuntu/resolute/amd64/libnl-route-3-200/3.12.0-2)
* [https://code.launchpad.net/ubuntu/resolute/amd64/libpcsclite1/2.4.1-1](https://code.launchpad.net/ubuntu/resolute/amd64/libpcsclite1/2.4.1-1)

They must be saved on a USB drive, access Ubuntu Server, mount the USB, and unpack the dependencies. Then they are installed.

**Step 1: Connect the USB and see how the system names it**
Plug the USB into the server.

Run this command to view the partitions and detect your USB drive:

```bash
lsblk

```

Look for a drive that matches the size of your USB drive (for example, `sdb1`, `sdc1`, etc.).

**Step 2: Mount the USB to access the files**
Ubuntu Server sometimes mounts them automatically, but if it hasn't, you can mount it manually by creating a temporary folder:

Create a folder where to "open" the USB:

```bash
sudo mkdir -p /mnt/usb

```

Mount it (replace `sdb1` with the actual name that appeared in `lsblk`):

```bash
sudo mount /dev/sdb1 /mnt/usb

```

(If your USB was formatted in NTFS and gives you some mounting error, make sure you have the NTFS package installed or try mounting it directly, though generally it reads them without issue.)

**Step 3: Go to the right folder**

```bash
cd /mnt/usb/writable/wpasupplicant

```

**Step 4: Install the packages**

```bash
sudo dpkg -i *.deb

```

## Configure network

**Step 1: Open the Netplan file**

```bash
sudo nano /etc/netplan/00-installer-config.yaml

```

(If the file name changes slightly, use `ls /etc/netplan/` to see what yours is named exactly.)

**Step 2: Put your Wi-Fi details**
Modify the file so it has this exact structure (remember to use spaces instead of the Tab key):

```yaml
network:
  version: 2
  wifis:
    'CONNECTION_NAME':
      dhcp4: false
      addresses: [192.168.0.<PORT>/24]
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
      access-points:
        'WIFI_NAME':
          password: 'WIFI_PASSWORD'
      routes:
- to: default
		  via: 192.168.0.1

```

Replace `CONNECTION_NAME` with the network interface that applies to you (you can see them with `ip a`), `WIFI_NAME` with the exact name of your network (SSID), and `WIFI_PASSWORD` with your password.

Save and exit.

**Step 3: Apply the changes and check**
Apply the new configuration by running:

```bash
netplan generate

```

(`netplan generate`: Generates the network configuration for your Ubuntu server based on your Netplan configuration file, and checks for errors in your Netplan configuration file in the process.)

```bash
netplan apply

```

(`netplan apply`: Applies your network configuration.)

Give it about 10 seconds to connect and check if it already has an IP by running:

```bash
ip a

```

If you see that the interface you configured has an IP address assigned, you are already connected to the internet! Test it with a ping:

```bash
ping -c 3 google.com

```

# Configure SSH

## Server

**Step 1: Install the SSH server**

```bash
sudo apt update
sudo apt install openssh-server

```

Check your local IP address on the server by typing `ip a` (note down the IP starting with `192.168...` or similar).

**Step 2: Security configurations**

* Allow traffic only from your local network range:

```bash
sudo ufw allow from xxx.xxx.x.0/24 to any port 22 proto tcp

```

Make sure the firewall is active and blocks everything else:

Replace `xxx.xxx.x.0/24` with the desired local network IP range.

```bash
sudo ufw enable

```

(If it asks whether you want to continue with the SSH connection active, say yes (`y`).)

* Modify the SSH configuration file

Open the configuration file on the server:

```bash
sudo nano /etc/ssh/sshd_config

```

Look for (or add) the following directives to disable insecure access methods (such as direct password login for the `root` user, forcing the use of your normal user):

`PermitRootLogin no` (Prevents anyone from logging in as `root` over SSH.)

`MaxAuthTries 3` (Limits failed password attempts per session.)

It is interesting to understand this file because there is more configuration we can apply. This is a very basic one. Save the changes, close the file, and restart the SSH service to apply the security changes:

```bash
sudo systemctl restart ssh

```

**Step 3: Enable SSH daemon by default**

```bash
sudo systemctl start ssh
sudo systemctl enable ssh

```

## SSH monitoring and control commands

* **Check SSH service status**

```bash
sudo systemctl status ssh

```

* **Check firewall service status**

```bash
sudo ufw status verbose

```

* **Check who is accessing the server on port 22**

```bash
ss -tpn 'sport = :22'

```

* **End connection**

```bash
sudo kill -9 <PID_NUMBER>

```

The PID is obtained with the command before this one.

## Client

**Step 1: Create a shortcut on antiX (so you don't have to type the IP every time)**
To connect from antiX quickly without having to remember the IP or type long commands, you can create an alias or configure a shortcut file:

Open the SSH configuration file on your antiX computer:

```bash
nano ~/.ssh/config

```

Add this block at the end of the file and save it:

```text
Host my_server
    HostName SERVER_IP
    User your_ubuntu_username

```

(Replace `SERVER_IP` with the static IP you gave the server and `your_ubuntu_username` with your username.)

Done! From that moment on, every time you want to control your server from the antiX terminal, you will only have to type a single word and press Enter:

```bash
ssh my_server

```
