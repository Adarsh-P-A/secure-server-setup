# Secure Server Setup Documentation

## 1. Overview

This document outlines the configuration and hardening of an Ubuntu-based virtual machine deployed on Microsoft Azure. The system has been secured using best practices including SSH hardening, firewall configuration, user management, and secure application deployment.




## 2. System Setup

* **Platform:** Microsoft Azure
* **Operating System:** Ubuntu 22.04
* **Public IP Address:** `20.196.146.170`
* **Domain:**  [dorpnack.sslnitc.site](https://dorpnack.sslnitc.site/)




## 3. System Updates

* Installed and configured **unattended-upgrades**
* Security updates are automatically installed




## 4. SSH Security Hardening

**Config file:** `/etc/ssh/sshd_config`

### Key Settings

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

### Fail2Ban Configuration

**File:** `/etc/fail2ban/jail.local`

```
[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
maxretry = 5
bantime = 3600
findtime = 600
```

* 5 failed attempts within 10 minutes → banned
* Ban duration: 1 hour

### Multi-Factor Authentication (MFA)

* Implemented via Google Authenticator (PAM)

**Login Flow:**

1. SSH Key Authentication
2. OTP Verification
3. Access Granted




## 5. Firewall Configuration

### UFW Setup

```
sudo ufw reset
```

**Default Policies:**

* Allow outgoing
* Deny incoming

### Allowed Ports

```
2222/tcp  # SSH
80/tcp    # HTTP
443/tcp   # HTTPS
```

### Additional Security

* Rate limiting enabled on port `2222`
* Logging enabled → `/var/log/ufw.log`

I was unable to do ssh into my VM and later found that *hostel network is blocking non-standard ports like 2222*.<br>
Use a VPN if the network blocks 2222.




## 6. User and Permission Management

### Users Created

* `exam_1`
* `exam_2`

```
chmod 700 /home/<user>
```

### Admin User

```
sudo usermod -aG sudo examadmin
```

### Auditor Role

```
groupadd homeaudit
usermod -aG homeaudit <user>
chgrp homeaudit /home/<user>
chmod 750 /home/<user>
```

* Auditor: `examauditor`
* Can read all user directories




### Backup Configuration

**Script:** `/usr/local/bin/exam_backup.sh`

* Compresses home directories

**Cron Job:**

```
00 02 * * * /usr/local/bin/exam_backup.sh
```

* Runs daily at 02:00 AM




## 7. Web Server Deployment and Security

### Nginx Setup

```
sudo nginx -t
sudo systemctl restart nginx
```

* Config: `/etc/nginx/sites-available/my_app`
* Removed default config




### Application Deployment

#### App1

```
wget https://do.edvinbasil.com/ssl/app -O app1
wget https://do.edvinbasil.com/ssl/app.sha256 -O app1.sha256
sha256sum -c app1.sha256
```
* Create a non privileged user with no home directory, and give it the ownership of app1

```
sudo adduser --system --group --no-create-home webapp-runner
chmod +x app1
chown webapp-runner:webapp-runner app1
```

* Runs on port **8008**




#### App2

* Installed Node.js and npm
* Runs on port **3000**




### Reverse Proxy

```
/server1/ → http://127.0.0.1:8008/
/server2/ → http://127.0.0.1:3000/
/sslopen  → http://127.0.0.1:3000
```




### Environment Variable
* inside /etc/systemd/system/issslopen.service
```
Environment=EDIT_TOKEN=Adarsh:<secret_token>
```
* inside /opt/app2/issslopen/.env

### Systemd service
```
ADMINS= Adarsh:<secret_token>
```


### Network Security

* Blocked external access to:

  * `3000`
  * `8008`
* Only accessible via Nginx

###  HTTPS (Certbot)
```
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d dorpnack.sslnitc.site
```
* Enables HTTPS using Let’s Encrypt
* Automatically updates Nginx config
* Sets up auto-renewal

Test renewal:
```
sudo certbot renew --dry-run
```


## 8. Database Security

### Install MariaDB

Install enable and secure mariaDB

```
sudo apt install mariadb-server -y
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```

### Database Setup
* Created Database and an user. Granted all privileges to the user.

```
CREATE DATABASE secure_onboarding;
CREATE USER 'onboarding_user'@'localhost' IDENTIFIED BY 'arrowroot';
GRANT ALL PRIVILEGES ON secure_onboarding.* TO 'onboarding_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```




### Secure Configuration
* Made the database listen to only local loopback address
* Disabled remote root login. Prevented root from connecting via anything other than a local socket

```
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

```
bind-address = 127.0.0.1
skip-networking = 0
```

```
sudo systemctl restart mariadb
```




### Database Backup Script
* Created a directory for backups and handover ownership to user.
  ```
  sudo mkdir -p /var/backups/mariadb
  sudo chown adarsh:adarsh /var/backups/mariadb
  ```
* Created the script file `nano ~/db_backup.sh`
   * My script can dump the database to a compressed file and delete backups older than 7 days to save space.
* Made the scipt file executable.
* Open the crontab editor with `crontab -e` and paste this line at the end<br>
`0 0 * * * /home/adarsh/db_backup.sh`
. This will backup database daily 12:00am. <br>

The script:

```
#!/bin/bash
BACKUP_DIR="/var/backups/mariadb"
DATE=$(date +%Y-%m-%d_%H%M)
DB_NAME="secure_onboarding"

mysqldump -u root $DB_NAME | gzip > $BACKUP_DIR/${DB_NAME}_$DATE.sql.gz

find $BACKUP_DIR -type f -mtime +7 -name "*.sql.gz" -delete
```


## 9. VPN Configuration (WireGuard)

### Installation

```
sudo apt install wireguard -y
```

### Key Generation
Create one set of keys for the server and one for each of your the two users. Give a name (ending with .key) for the keys while creating.
```
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
```

## Server configuration

* Create server configuration file `sudo nano /etc/wireguard/wg0.conf`
```
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = <USER1_PUBLIC_KEY>
AllowedIPs = 10.0.0.2/32

[Peer]
PublicKey = <USER2_PUBLIC_KEY>
AllowedIPs = 10.0.0.3/32
```
`note:` Replace the Private key and publicKey with real content of keys generated just before.
* Create one configuration file `examadmin.config`for the user `examadmin` also
```
[Interface]
PrivateKey = <ADMIN_PRIVATE_KEY>
Address = 10.0.0.3/32
DNS = 1.1.1.1

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>

Endpoint = 20.196.146.170:51820

AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```
`note`: The port we used, `51820` should be added as an inbound port rule in azure portal of VM.

### Enable IP Forwarding

```
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```




### Firewall Rule

```
sudo ufw allow 51820/udp
```




## 10. Docker Setup & Portfolio Deployment

### Install Docker
Install from the official Docker repository to ensure you get the latest stable version

  ```
  sudo apt update
  sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
  ```
Add the GPG key for the official Docker repository to system
  ```
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
  ```
Add the Docker repository to APT sources
  ```
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  ```
Install now
  ```
  sudo apt update
  sudo apt install docker-ce -y
  ```

### Non-root Access

```
sudo usermod -aG docker $USER
newgrp docker
```




### Portfolio Deployment

made a portfolio website and dockerized it. 

```
docker run -d \
  --name portfolio-site \
  --restart always \
  --cap-add=NET_ADMIN \
  -v /home/examadmin/portfolio:/usr/share/nginx/html \
  -p 8080:80 \
  nginx:alpine
```



### Nginx Reverse Proxy (Host)

```
location / {
    proxy_pass http://127.0.0.1:8080/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

```
sudo nginx -t
sudo systemctl reload nginx
```
## 11. Ansible Automation in Dockerized Lab Environment

### Create docker network
```
docker network create ansible-net
```
### Target containers
The follwing command will create container target 1 with root password `rootpass` and enable root login via SSH. Repeat the same for target2.

```
docker run -d \
  --name target1 \
  --network ansible-net \
  ubuntu:22.04 \
  sh -c "
    apt update && 
    apt install -y openssh-server && 
    mkdir -p /var/run/sshd && 
    echo 'root:rootpass' | chpasswd && 
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config && 
    /usr/sbin/sshd -D
  "
```
### Deploy and Setup Control Container

* The following command will run  the `ansible-control` container and enter its shell
  ```
  docker run -it --name ansible-control --network ansible-net ubuntu:22.04 bash
  ```
* inside the Control Container, install Ansible and the SSH client:
  ```
  apt update && apt install -y ansible ssh iputils-ping
  ```
### Configure SSH Key-Based Authentication
* Re-enter the ansible container if exited and generate key pair using
  ```
  ssh-keygen -t rsa -b 4096 -N "" -f ~/.ssh/id_rsa
  ```
* Copy the public key to the targets using the current password rootpass. Repeat the same for target2
  ```
  ssh-copy-id root@target1
  ```
* To verify passwordless login. The same for target2
  ```
  ssh root@target1 "hostname"
  ```
### Create inventory file
* Create one inventory file `hosts.ini` inside the directory `ansible-lab` (make a new) and add a new group.

    ```
    [managed_nodes]
    target1
    target2
    ```
* Write a basic playbook(I named it check_system.yml)
* Run it (inside ansible-lab folder). This will execute all the tasks wrote in playbook.
  ```
  ansible-playbook -i hosts.ini check_system.yml
  ```
### My first playbook: Lab Configuration Management
In this stage I realised my 1 GB memory is not enough to install packages by running ansible playbook. So i upgraded to 4 GB RAM <br>
I learnt to write ansible playbook with a neat structure.
It consists of a header, variables, tasks and handlers. <br>
**Header**: A description and targets groups of playbook.<br>
**Variables**: Define data that can change. <br>
**Task**: The actual list of actions to perform. Mention the modules and variables to be used and the desired state.<br>

* Write the required playbook and store it in `ansible-lab` directory in the name lab_configuration.
*  Add a new group in `hosts.ini` file if needed. <br>
* Execute the playbook with 
  ```
  ansible-playbook -i hosts.ini check_system.yml
  ```

`note`: During the implementation of security policies, I encountered a permission error when enabling UFW inside Docker containers. This is because standard containers lack the NET_ADMIN capability required to modify kernel iptables. I resolved this by enabling the NET_ADMIN capability. Add the following label while creating(recreating) the container.
  ```
  --cap-add=NET_ADMIN
  ```
### Role 1: Lab base
* We have to create directories in the following formats. First createa directory `roles ` and use ansible galaxy to create the structure of each role.<br>
`ansible-galaxy init lab-base` <br>

  ```
  ~/ansible-lab/
  ├── hosts.ini                <-- Inventory
  ├── site.yml                 <-- THE MAIN PLAYBOOK (The entry point)
  └── roles/                   <-- The Directory containing roles
      ├── lab-base/            <-- The "lab-base" Role folder
      │   ├── tasks/
      │   │   └── main.yml
      │   └── handlers/
      │       └── main.yml
      └── Role 2..and so on
      
  ```
* Make one more roles `student-workstation` using ansible-galaxy.
* Write the tasks of roles in their `tasks/main.yml` and make the `site.yml` to use that tasks. 
  ```
  - name: Deploy Full Lab Environment
    hosts: managed_nodes
    become: yes
    roles:
      - lab-base
      - student-workstation
  ```
* Now execute it from `ansible-lab` folder using:
  ```
  ansible-playbook -i hosts.ini site.yml
  ```
The errors I faced in this stage are:<br>
1. **Error**: `System has not been booted with systemd` <br>
   **Cause**: Docker lacks systemd init<br>
   **Solution**: Manually created symlinks for timezone and used `echo` for hostname.

2.  **Error**: `Device or resource busy` <br>
   **Cause**: /etc/hosts is a Docker mount<br>
   **Solution**: mount	Added `unsafe_writes`: yes to the `lineinfile` module.

## Checks from browser
Sample Porfolio: https://dorpnack.sslnitc.site/

IsSSLopen: https://dorpnack.sslnitc.site/sslopen

server1: https://dorpnack.sslnitc.site/server1/

##  Summary
* Implemented a defense-in-depth security architecture on an Ubuntu cloud server
* Hardened SSH using key-based authentication + MFA, with Fail2Ban for intrusion prevention
* Enforced network security via UFW firewall with strict rules and rate limiting
* Applied user role separation and least-privilege permissions for controlled access
* Deployed applications securely using Nginx reverse proxy with HTTPS (Certbot)
* Isolated backend services by blocking direct external access to application ports
* Secured database with restricted access, safe configuration, and automated backups
* Enabled secure remote access using WireGuard VPN
* Used Docker for containerized deployment ensuring isolation and portability
* Automated setup and configuration using Ansible for consistency and reproducibility

