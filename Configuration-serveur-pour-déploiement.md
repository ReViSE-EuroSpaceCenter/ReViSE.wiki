Pour Ubuntu

## Update

```bash 
apt update && apt upgrade -y
```

## Datetime

```bash
sudo timedatectl set-timezone Europe/Paris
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
│   └── nginx.conf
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

## DNS config

Ajouter les entrées: 

- domaine.com.         A     (IP)
- www.domaine.com.     A     (IP)

## NGINX config

Fichier: nginx/nginx.conf

```
events {}

http {
  server {
    listen 80;
    server_name test-revise.org www.test-revise.org;

    location /.well-known/acme-challenge/ {
      root /var/www/certbot;
    }

    location / {
      return 301 https://$host$request_uri;
    }
  }

  server {
    listen 443 ssl http2;
    server_name test-revise.org www.test-revise.org;

    ssl_certificate     /etc/letsencrypt/live/test-revise.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/test-revise.org/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy strict-origin always;

    # Frontend
    location / {
      proxy_pass http://frontend:3000;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Redirection simple pour /api sans slash
    location = /api {
      return 301 /api/;
    }

    # Proxy pour /api/
    location /api/ {
      proxy_pass http://backend:8080;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy pour Grafana
    location = /grafana {
      return 301 /grafana/;
    }

    location /grafana/ {
      proxy_pass http://grafana:3000/;

      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto https;

      proxy_redirect off;
    }

    # WebSocket /ws (sans slash) - nécessaire pour l'init SockJS
    location /ws {
      proxy_pass http://backend:8080/ws;

      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";

      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-Proto https;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

      proxy_read_timeout 3600;
    }

    # WebSocket & SockJS sous-routes: /ws/... (ex: /ws/info, /ws/<session>/xhr, ...)
    location /ws/ {
      proxy_pass http://backend:8080;

      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";

      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-Proto https;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

      proxy_read_timeout 3600;
    }
  }
}
```

## HTTPS (Let's Encrypt)

Installer Certbot: 
```bash
sudo apt install certbot -y
```

Générer certificat:
```bash 
sudo certbot certonly --standalone -d {domaine.com}
```




