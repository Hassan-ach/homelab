# This is a step by step documentation for how i setup and config my homelab server

I use for my server an old mini hp , i installed on it ubuntu server
## Hardware
i used for this project a old HP mini with the following specs:
- CPU: Intel Core i5-6420U @ 2.30GHz
- RAM: 8GB
- Storage: 250GB SSD

## Setup SSH

After installing ubuntu server you want to setup an ssh connection so thta you can access your server via your main laptop/pc, likelly ubuntu cams with a bunsh of tools that a regular server would need so you gonna find ssh server installed and running so what what you have to is to secure it, here how i did it.

* 1. Create a new user with sudo privileges, this is to avoid using the default root user for ssh connection which is a security risk, this step usally done on the installation phase, but if you don't wanna use the default user you can create a new one by running the following command:

```bash
# Create a new user and add it to the sudo group
sudo adduser newuser
sudo usermod -aG sudo newuser
```

* 2. Config SSH server, and here how i did it:

- First create a public/private key pair on your main laptop/pc, and copy the public key to the server, this is to enable passwordless authentication for ssh connection, you can create a new key pair by running the following command on your main laptop/pc:
```bash
ssh-keygen -t ed25519 -C "comment"
ssh-copy-id -i ~/.ssh/id_ed25519.pub newuser@server_ip
```
Test if the ssh connection is working with the new user and the public key authentication by opening new terminal and try to connect to the server.

- Disable root login for ssh connection, and some other stuff in the sshd_config, you can edit the sshd_config file by running the following command:
```bash
nano /etc/ssh/sshd_config.d/50-cloud-init.conf
# or update the main sshd_config file, in latest version of ubuntu any config in the 50-cloud-init.conf file will override the main sshd_config file.
nano /etc/ssh/sshd_config
```

| Setting | Value | Description |
|---------|-------|------------------|
| `PermitRootLogin` | `no` | **Completely disables root login via SSH** |
| `PubkeyAuthentication` | `yes` |  Explicitly enables public key authentication |
| `PasswordAuthentication` | `no` |**Disables password-based authentication** |

Save and exit the file, then restart the ssh service to apply the changes:

```bash
sudo systemctl daemon-reload
sudo systemctl restart sshd
```

- Change the default port for ssh connection to something else, this is to avoid brute force attacks on the default port 22.
So i found that in latest version of ubuntu you can't change the port number from the sshd_config file directly, you have to create a new configuration file for the ssh socket (the service that listens for ssh connections) and change the port number there, here is how i did it:
```bash
# create a new directory for ssh socket configuration
# recommended to not the change the main config
mkdir -p /etc/systemd/system/ssh.socket.d
sudo nano /etc/systemd/system/ssh.socket.d/override.conf

## in the override.conf file add the following lines to change the port number to 2222 for example by adding the following lines:
[Socket]
# for ipv6
ListenStream=[::]:2222
# for ipv4
ListenStream=0.0.0.0:2222
```
now you have to reload the systemd configuration and restart the ssh socket to apply the changes:
```bash
sudo systemctl deamon-reload
sudo systemctl restart ssh.socket
```
to connect to the server using the new port number you have to specify the port number in the ssh command like this:
```bash
ssh -p 2222 newuser@server_ip
# entre you passphrase if you have set one for your private key and you should be able to connect to the server using the new port number.
```

## Setup Firewall(ufw), fail2ban and auto security updates
usally ubuntu with ufw firewall and fail2ban installed by default, but if you don't have them installed you can install them by running the following command:
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install ufw fail2ban -y
```
- 1. Setup ufw firewall.(just for home server)
Now we want to block all incoming connections to the server except what we actually need like ssh port so that we can connect to our server, and also allow outgoing connections from the server, here how i did it:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw enable
# runt this command to check the status of the firewal.
sudo ufw status verbose
```
For OCI i should't install or enable ufw because OCI Ubuntu images come with custom iptables rules that are very important.
I have to make changes into iptables directly use those commands:

```bash
sudo iptables -I INPUT 5 -m state --state NEW -p tcp --dport 80  -j ACCEPT
sudo iptables -I INPUT 5 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT 5 -m state --state NEW -p tcp --dport 2222 -j ACCEPT

# to delete a rule use -D instead of -I
sudo iptables -D INPUT 5 -m state --state NEW -p tcp --dport 2222 -j ACCEPT

# Make persistent
sudo apt update
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

Now disable IPV6 to avoid any security issues related to it
in ufw
```bash
sudo nano /etc/default/ufw
# change the following line to disable ipv6
IPV6=no
```

in systemd-wide
```bash

sudo nano /etc/sysctl.conf
# add the following lines to disable ipv6
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

to apply the changes run the following command:
```bash
sudo sysctl -p
sudo ufw reload
```


- 2. Setup fail2ban.
Now for the fail2ban config, we need to enbale it and configure ssh-jail for a ssh port, here how i did it:
```bash
sudo systemctl enable --now fail2ban

# create a new configuration file
nano /etc/fail2ban/jail.local

#past the following lines in the jail.local file
[sshd]
enabled = true
port = 2222 # ssh port
filter = sshd # use dafault sshd filter
backend = systemd # use systemd backend
maxretry = 3
bantime = 1h
findtime = 10m # time window for counting failed attempts
```
save and exit the file, then restart the fail2ban service to apply the changes
```bash
sudo systemctl restart fail2ban

# run this to see the status of the ssh jail and check if it's working
sudo fail2ban-client status sshd
```

- 3. Setup auto security updates.
Now we want to enable automatic security updates for our server.
we need to install the unattended-upgrades package if it's not already installed, and then configure it to automatically install security updates, here how i did it:
```bash
# install the unattended-upgrades package if it's not already installed
sudo apt install unattended-upgrades -y

# enable automatic updates
sudo dpkg-reconfigure unattended-upgrades
# press yes when prompted to enable automatic updates
```
now we need to configure for security only updates
```bash
nano /etc/apt/apt.conf.d/50unattended-upgrades
```
make the following changes in the file to enable security updates only
in ```Unattended-Upgrade::Allowed-Origins``` section keep just the security origins ```"${distro_id}:${distro_codename}-security";``` comment out everything else, make look like this:
```init
Unattended-Upgrade::Allowed-Origins {
        //"${distro_id}:${distro_codename}";
        "${distro_id}:${distro_codename}-security";
        // Extended Security Maintenance; doesn't necessarily exist for
        // every release and this system may not have it installed, but if
        // available, the policy for updates is such that unattended-upgrades
        // should also install from here by default.
        //"${distro_id}ESMApps:${distro_codename}-apps-security";
        //"${distro_id}ESM:${distro_codename}-infra-security";
        //"${distro_id}:${distro_codename}-updates";
        //"${distro_id}:${distro_codename}-proposed";
        //"${distro_id}:${distro_codename}-backports";
};
```
and change those to look like this (optional) those are just for automatic reboot after installing updates if needed.
```Unattended-Upgrade::Automatic-Reboot "true";```
```Unattended-Upgrade::Automatic-Reboot-Time "03:00";```

## Setup Working Environment

- 1. Config timezone and automatic time synchronization with ntp(network time protocol).
```bash
sudo timezonectl set-timezone UTC # you can change it to your local timezone if you want
sudo systemctl enable --now chrony # maybe its a different ntp service in your case but in latest version of ubuntu its chrony
```

- 2. Install Tailscale
Tailscale is a zero-config VPN that makes it easy to connect to your server from anywhere, you can install it by running the following command:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
# after installation login to your tailscale account and connect your server to your tailscale network
```
to configure your server to act as exitpoint/Tunneling server for your tailscale network you can read this article [vps Tunneling with tailscale](https://mattstein.com/thoughts/vps-ssh-tailscale/)


3. Install Docker (google it)
