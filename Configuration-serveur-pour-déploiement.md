Pour Ubuntu

## Update

```bash 
apt update && apt upgrade -y
```

## Sécurité SSH

```bash
adduser revise
usermod -aG sudo revise
```

Copier la clé SSH:
```bash
ssh-copy-id revise@IP_DU_VPS
```

Sécuriser SSH:

```bash
sudo nano /etc/ssh/sshd_config

# Entrées à modifier: 
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes

# Redémarrer 
sudo systemctl restart ssh
```

## Firewall

```bash
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

## Installation Docker & Docker Compose
```bash 
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Installer Docker package
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Source [Docker docs](https://docs.docker.com/engine/install/ubuntu/)

Donner les droits au User:

```bash 
sudo usermod -aG docker revise
newgrp docker
```

## Architecture du projet
```bash
/opt/app
│
├── docker-compose.yml
├── nginx/
│   ├── nginx.conf
│   └── certbot/
│
├── ReViSE-Backend/
│   └── Dockerfile
│
└── ReViSE-Frontend/
    └── Dockerfile
```

Création dossier: 

```bash
sudo mkdir -p /opt/app
sudo chown revise:revise /opt/app
cd /opt/app
```

## NGINX config

## HTTPS (Let's Encrypt)




