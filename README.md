# Production VPS Setup & Deployment Guide

A step-by-step guide to setting up an Ubuntu VPS and deploying production applications using Node.js, Express.js, Next.js, MongoDB, MySQL, Redis, PM2, Nginx, GitHub SSH, and SSL.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [SSH Login](#2-ssh-login)
3. [Update Ubuntu & Install Essential Packages](#3-update-ubuntu--install-essential-packages)
4. [Create a Dedicated Deploy User](#4-create-a-dedicated-deploy-user)
5. [Configure SSH Authentication](#5-configure-ssh-authentication)
6. [Configure UFW Firewall](#6-configure-ufw-firewall)
7. [Install Fail2ban & Automatic Security Updates](#7-install-fail2ban--automatic-security-updates)
8. [Install NVM & Node.js](#8-install-nvm--nodejs)
9. [Configure GitHub SSH Connection](#9-configure-github-ssh-connection)
10. [Install Nginx](#10-install-nginx)
11. [Install MongoDB (Optional)](#11-install-mongodb-optional)
12. [Install MySQL (Optional)](#12-install-mysql-optional)
13. [Install Redis (Optional)](#13-install-redis-optional)
14. [Create MongoDB Replica Set (Optional)](#14-create-mongodb-replica-set-optional)
15. [Configure Nginx Reverse Proxy](#15-configure-nginx-reverse-proxy)
16. [Clone & Deploy Your Project](#16-clone--deploy-your-project)
17. [Configure PM2 Process Manager](#17-configure-pm2-process-manager)
18. [Configure Domain & DNS](#18-configure-domain--dns)
19. [Install SSL Certificate](#19-install-ssl-certificate)
20. [Configure MongoDB Backups](#20-configure-mongodb-backups)
21. [Server Monitoring & Maintenance](#21-server-monitoring--maintenance)
22. [Useful Commands](#22-useful-commands)
23. [Troubleshooting](#23-troubleshooting)
24. [Production Deployment Checklist](#24-production-deployment-checklist)

---

# 1. Prerequisites

Before starting, make sure you have:

- An Ubuntu 24.04 LTS VPS (Ubuntu 22.04 is also supported by the relevant instructions).
- VPS public IP address.
- Root SSH credentials for initial setup.
- A registered domain name.
- Access to your domain DNS settings.
- A GitHub account.
- Access to the project repository.
- SSH client (Windows Terminal, PowerShell, Linux Terminal, or macOS Terminal).

### Recommended VPS specifications

| Resource | Small application | Medium application |
|---|---:|---:|
| CPU | 1–2 vCPU | 2–4 vCPU |
| RAM | 2 GB | 4–8 GB |
| Storage | 30–40 GB SSD | 60–100 GB SSD |
| OS | Ubuntu 24.04 | Ubuntu 24.04 |

Actual requirements depend on application traffic, database size, background workers, and build requirements.

### Default architecture

```text
                    INTERNET
                       |
                       |
                  DOMAIN DNS
                       |
                       |
                  VPS PUBLIC IP
                       |
                       |
                 UFW FIREWALL
                       |
                       |
                     NGINX
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Frontend     Backend      WebSocket
       :3000        :5000        :5008
          |            |            |
          +------------+------------+
                       |
                       v
                 APPLICATIONS
                       |
              +--------+--------+
              |        |        |
              v        v        v
           MongoDB   MySQL    Redis
           :27017    :3306    :6379
```

Only SSH, HTTP, and HTTPS should be publicly accessible in this architecture. Application and database ports should remain private.

---

# 2. SSH Login

Open your terminal and connect to the VPS.

```bash
ssh root@YOUR_SERVER_IP
```

Example:

```bash
ssh root@192.168.1.100
```

Enter the root password when prompted.

**Note:** Replace example IP addresses, usernames, domains, and project names with your actual values.

---

# 3. Update Ubuntu & Install Essential Packages

Update the package list:

```bash
apt update
```

Upgrade installed packages:

```bash
apt upgrade -y
```

Install essential utilities:

```bash
apt install -y \
  curl \
  wget \
  git \
  unzip \
  zip \
  build-essential \
  ca-certificates \
  gnupg \
  software-properties-common \
  lsb-release \
  htop \
  nano \
  ufw
```

Check Ubuntu version:

```bash
lsb_release -a
```

Check system architecture:

```bash
uname -m
```

Check available disk space:

```bash
df -h
```

---

# 4. Create a Dedicated Deploy User

Avoid running applications directly as root.

Create a dedicated user named `deploy`:

```bash
adduser deploy
```

Grant sudo privileges:

```bash
usermod -aG sudo deploy
```

Verify:

```bash
groups deploy
```

Create the application directory:

```bash
mkdir -p /home/deploy/apps
chown -R deploy:deploy /home/deploy/apps
```

Switch to the deploy user:

```bash
su - deploy
```

Verify:

```bash
whoami
```

Expected output:

```text
deploy
```

All subsequent application-related commands should normally run under this user.

---

# 5. Configure SSH Authentication

SSH key authentication is recommended instead of password-based SSH authentication.

## 5.1 Generate SSH key on your local computer

Run this command on your local computer, not on the VPS:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Follow the prompts.

By default, the keys are stored at:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

The first file is your private key. The second is your public key.

## 5.2 Add your public key to the VPS

On the VPS, while logged in as root:

```bash
mkdir -p /home/deploy/.ssh

nano /home/deploy/.ssh/authorized_keys
```

Paste the public key generated on your local computer.

Set permissions:

```bash
chown -R deploy:deploy /home/deploy/.ssh

chmod 700 /home/deploy/.ssh

chmod 600 /home/deploy/.ssh/authorized_keys
```

## 5.3 Test SSH connection

Open a second terminal on your local computer:

```bash
ssh deploy@YOUR_SERVER_IP
```

Make sure you can log in successfully before continuing.

## 5.4 Harden SSH configuration

After confirming key-based login works, edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```ini
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Validate the configuration:

```bash
sudo sshd -t
```

If there are no errors:

```bash
sudo systemctl reload ssh
```

**Important:** Keep your existing SSH session open and test a new connection before closing it. Confirm that your VPS provider offers console recovery before disabling password access.

---

# 6. Configure UFW Firewall

UFW (Uncomplicated Firewall) controls incoming and outgoing network traffic.

Set default firewall policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Alternatively, if SSH uses a custom port:

```bash
sudo ufw allow YOUR_SSH_PORT/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Enable the firewall:

```bash
sudo ufw enable
```

Check firewall status:

```bash
sudo ufw status verbose
```

Expected rules:

```text
22/tcp    ALLOW IN
80/tcp    ALLOW IN
443/tcp   ALLOW IN
```

If you use a custom SSH port, allow that port instead of assuming port 22.

### Important security rules

Do not expose these ports publicly without a specific requirement:

| Port | Service | Recommended access |
|---|---|---|
| 3000 | Next.js | Localhost only |
| 5000 | Express API | Localhost only |
| 5008 | WebSocket | Localhost only |
| 27017 | MongoDB | Localhost only |
| 3306 | MySQL | Localhost only |
| 6379 | Redis | Localhost only |

Do not run:

```bash
sudo ufw allow 3000
sudo ufw allow 27017
sudo ufw allow 3306
sudo ufw allow 6379
```

Nginx will forward public traffic to the internal application ports.

---

# 7. Install Fail2ban & Automatic Security Updates

## 7.1 Install Fail2ban

Fail2ban helps protect SSH against repeated failed authentication attempts.

```bash
sudo apt install fail2ban -y
```

Enable and start:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

Check status:

```bash
sudo systemctl status fail2ban
```

Check SSH protection:

```bash
sudo fail2ban-client status sshd
```

## 7.2 Configure automatic security updates

Install:

```bash
sudo apt install unattended-upgrades -y
```

Configure:

```bash
sudo dpkg-reconfigure unattended-upgrades
```

Choose Yes when prompted to enable automatic updates.

---

# 8. Install NVM & Node.js

NVM (Node Version Manager) allows you to install and manage multiple Node.js versions.

**Run these commands as the deploy user, not root.**

## 8.1 Install NVM

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Load NVM:

```bash
source ~/.bashrc
```

Verify:

```bash
nvm -v
```

If NVM is unavailable, open a new Bash terminal or source the appropriate shell configuration file.

## 8.2 Install Node.js LTS

```bash
nvm install --lts
```

Set the default version:

```bash
nvm alias default 'lts/*'
```

Use the installed version:

```bash
nvm use default
```

Verify:

```bash
node -v
npm -v
```

## 8.3 Install pnpm (Optional)

If your project uses pnpm:

```bash
npm install -g pnpm
```

Verify:

```bash
pnpm -v
```

Do not mix npm, pnpm, and Yarn lockfiles in the same deployment workflow.

---

# 9. Configure GitHub SSH Connection

GitHub SSH authentication allows the VPS to clone private repositories without entering a password every time.

## 9.1 Generate an SSH key on the VPS

Run as deploy:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Use the default location:

```text
/home/deploy/.ssh/id_ed25519
```

Start SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add the key:

```bash
ssh-add ~/.ssh/id_ed25519
```

## 9.2 Copy the public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete public key.

## 9.3 Add the key to GitHub

1. Open GitHub.
2. Navigate to Settings.
3. Open SSH and GPG keys.
4. Click New SSH key.
5. Give it a recognizable name, such as `Production VPS`.
6. Paste the public key.
7. Save the key.

For a server dedicated to one repository, you can also use a repository-specific Deploy Key.

Never upload your private SSH key.

## 9.4 Test GitHub connection

```bash
ssh -T git@github.com
```

Expected response:

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

## 9.5 Clone a repository

```bash
cd ~/apps

git clone git@github.com:USERNAME/REPOSITORY.git

cd REPOSITORY
```

---

# 10. Install Nginx

Nginx acts as a reverse proxy between external visitors and your application servers.

Install:

```bash
sudo apt update

sudo apt install nginx -y
```

Enable Nginx:

```bash
sudo systemctl enable nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Check status:

```bash
sudo systemctl status nginx
```

Verify the installation:

```bash
nginx -v
```

Open your VPS IP in a browser:

```text
http://YOUR_SERVER_IP
```

You should see the default Nginx welcome page.

---

# 11. Install MongoDB (Optional)

Use this section only if your project requires a self-hosted MongoDB database.

This example installs MongoDB 8.0 on Ubuntu 24.04.

For other Ubuntu versions, use the matching repository instructions from the official documentation:

https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/

## 11.1 Import MongoDB public key

```bash
sudo apt-get install gnupg curl -y
```

Import the key:

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | \
sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
--dearmor
```

## 11.2 Add MongoDB repository

For Ubuntu 24.04:

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

For Ubuntu 22.04, replace `noble` with `jammy`.

## 11.3 Install MongoDB

```bash
sudo apt update

sudo apt install mongodb-org -y
```

## 11.4 Start MongoDB

```bash
sudo systemctl start mongod

sudo systemctl enable mongod
```

Check status:

```bash
sudo systemctl status mongod
```

Check MongoDB version:

```bash
mongod --version
```

Connect:

```bash
mongosh
```

Exit:

```javascript
exit
```

By default, MongoDB listens on localhost. Keep this configuration for applications running on the same VPS.

---

# 12. Install MySQL (Optional)

Use this section if your project requires MySQL.

## 12.1 Install MySQL Server

```bash
sudo apt update

sudo apt install mysql-server -y
```

## 12.2 Start MySQL

```bash
sudo systemctl start mysql

sudo systemctl enable mysql
```

Check:

```bash
sudo systemctl status mysql
```

## 12.3 Secure MySQL installation

```bash
sudo mysql_secure_installation
```

Follow the prompts.

## 12.4 Access MySQL

```bash
sudo mysql
```

Create a database:

```sql
CREATE DATABASE myapp;
```

Create a dedicated application user:

```sql
CREATE USER 'myapp_user'@'localhost'
IDENTIFIED BY 'REPLACE_WITH_A_STRONG_PASSWORD';
```

Grant database permissions:

```sql
GRANT ALL PRIVILEGES ON myapp.* TO 'myapp_user'@'localhost';

FLUSH PRIVILEGES;
```

Exit:

```sql
EXIT;
```

Example environment variable:

```env
DATABASE_URL="mysql://myapp_user:YOUR_PASSWORD@localhost:3306/myapp"
```

Use URL-encoded credentials when passwords contain reserved URI characters.

---

# 13. Install Redis (Optional)

Redis is useful for:

- BullMQ background jobs.
- Caching.
- Session storage.
- Rate limiting.
- Queue processing.

Install:

```bash
sudo apt update

sudo apt install redis-server -y
```

Enable and start:

```bash
sudo systemctl enable redis-server

sudo systemctl start redis-server
```

Check:

```bash
sudo systemctl status redis-server
```

Test connection:

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

Check Redis configuration:

```bash
sudo nano /etc/redis/redis.conf
```

For a local-only application, ensure:

```ini
bind 127.0.0.1 ::1
protected-mode yes
```

Restart:

```bash
sudo systemctl restart redis-server
```

Example environment variable:

```env
REDIS_URL="redis://127.0.0.1:6379"
```

Do not expose Redis publicly.

---

# 14. Create MongoDB Replica Set (Optional)

A MongoDB replica set is required for Prisma MongoDB transactions.

A single-node replica set is sufficient for development or a single-VPS deployment that needs replica set functionality. It does not provide high availability.

## 14.1 Edit MongoDB configuration

```bash
sudo nano /etc/mongod.conf
```

Add or update:

```yaml
replication:
  replSetName: "rs0"
```

Keep the existing network configuration:

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
```

Do not replace unrelated existing configuration sections.

## 14.2 Restart MongoDB

```bash
sudo systemctl restart mongod
```

Check:

```bash
sudo systemctl status mongod
```

## 14.3 Initialize the replica set

Connect:

```bash
mongosh
```

Run:

```javascript
rs.initiate()
```

Check:

```javascript
rs.status()
```

Wait until the node becomes PRIMARY.

## 14.4 Create MongoDB administrator

While authorization is still disabled, connect locally:

```bash
mongosh
```

Create the first administrator:

```javascript
use admin

db.createUser({
  user: "siteAdmin",
  pwd: passwordPrompt(),
  roles: [
    { role: "root", db: "admin" }
  ]
})
```

Enter a strong password when prompted.

## 14.5 Enable MongoDB authentication

Edit:

```bash
sudo nano /etc/mongod.conf
```

Add:

```yaml
security:
  authorization: enabled
```

Your relevant configuration should now contain:

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1

replication:
  replSetName: "rs0"

security:
  authorization: enabled
```

Restart:

```bash
sudo systemctl restart mongod
```

## 14.6 Create application database user

Connect using the administrator:

```bash
mongosh -u siteAdmin -p --authenticationDatabase admin
```

Create the application database user:

```javascript
use kumba

db.createUser({
  user: "kumba_app",
  pwd: passwordPrompt(),
  roles: [
    { role: "readWrite", db: "kumba" }
  ]
})
```

## 14.7 Verify authentication

```bash
mongosh -u kumba_app -p --authenticationDatabase kumba
```

Check:

```javascript
db.runCommand({ connectionStatus: 1 })
```

## 14.8 Configure application connection string

Example:

```env
DATABASE_URL="mongodb://kumba_app:YOUR_PASSWORD@127.0.0.1:27017/kumba?authSource=kumba&replicaSet=rs0"
```

Important:

- Replace the username and password.
- URL-encode reserved password characters.
- Keep the connection string private.
- Do not expose port 27017 through UFW.
- Do not commit `.env` files to GitHub.

Official documentation:

https://www.mongodb.com/docs/manual/tutorial/deploy-replica-set/

https://www.mongodb.com/docs/manual/security/

---

# 15. Configure Nginx Reverse Proxy

Nginx receives public HTTP/HTTPS requests and forwards them to the correct application port.

You can use either:

1. `/etc/nginx/sites-available/` and `/etc/nginx/sites-enabled/`.
2. `/etc/nginx/conf.d/`.

This guide uses the first method.

## 15.1 Configure WebSocket connection mapping

Edit:

```bash
sudo nano /etc/nginx/nginx.conf
```

Find the existing `http {}` block.

Inside it, add:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      '';
}
```

Do not create a second `http` block.

## 15.2 Create Nginx site configuration

```bash
sudo nano /etc/nginx/sites-available/yourdomain.com
```

Replace the example domains and ports.

### A. Next.js Frontend

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

### B. Express.js Backend

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name api.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

For Express.js, configure trusted proxy handling according to your deployment topology:

```typescript
app.set("trust proxy", 1);
```

Only use this setting when the application is reachable through the intended trusted proxy chain and cannot be bypassed by untrusted direct clients.

### C. Separate WebSocket Server

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name ws.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:5008;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

You do not need a separate WebSocket subdomain if your WebSocket endpoint is served through your existing backend domain.

## 15.3 Enable the configuration

Create a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/yourdomain.com \
/etc/nginx/sites-enabled/
```

If you are reusing a configuration, check whether the link already exists before creating it.

Remove the default site if it conflicts with your configuration:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

## 15.4 Test Nginx

```bash
sudo nginx -t
```

Expected:

```text
syntax is ok
test is successful
```

Reload:

```bash
sudo systemctl reload nginx
```

---

# 16. Clone & Deploy Your Project

Switch to the deploy user if necessary:

```bash
su - deploy
```

Navigate to the application directory:

```bash
cd ~/apps
```

Clone the project:

```bash
git clone git@github.com:USERNAME/REPOSITORY.git
```

Navigate into the project:

```bash
cd REPOSITORY
```

## 16.1 Configure environment variables

Create:

```bash
nano .env
```

Example backend environment:

```env
NODE_ENV=production
PORT=5000

DATABASE_URL="mongodb://kumba_app:YOUR_PASSWORD@127.0.0.1:27017/kumba?authSource=kumba&replicaSet=rs0"

REDIS_URL="redis://127.0.0.1:6379"

JWT_SECRET="REPLACE_WITH_A_STRONG_RANDOM_SECRET"
```

Restrict permissions:

```bash
chmod 600 .env
```

Ensure `.env` is included in `.gitignore`.

Never commit secrets, credentials, or private keys to GitHub.

## 16.2 Install dependencies

For npm projects:

```bash
npm ci
```

For pnpm projects:

```bash
pnpm install --frozen-lockfile
```

Use the package manager corresponding to your project's committed lockfile.

## 16.3 Build the application

For Next.js:

```bash
npm run build
```

For Express.js with TypeScript:

```bash
npm run build
```

Check your `package.json` to ensure the build script generates the expected output.

For example:

```text
dist/
  server.js
```

## 16.4 Run database migrations or synchronization

For Prisma, use the deployment command appropriate for your schema and Prisma version.

For SQL projects with Prisma migrations:

```bash
npx prisma migrate deploy
```

For MongoDB projects, verify that the database and replica set are available and that your Prisma schema and generated client match the deployed application.

Do not run development-only migration commands such as `prisma migrate dev` on a production database.

For Prisma MongoDB, follow the schema deployment workflow supported by your installed Prisma version.

## 16.5 Test application locally

Before configuring PM2, verify that the application starts correctly.

For a backend:

```bash
npm run start
```

For Next.js:

```bash
npm run start
```

Test locally:

```bash
curl http://127.0.0.1:5000
```

Or:

```bash
curl http://127.0.0.1:3000
```

Stop the manually started process before launching it through PM2.

---

# 17. Configure PM2 Process Manager

PM2 keeps Node.js applications running in the background and restarts them if they crash.

## 17.1 Install PM2

Run as deploy:

```bash
npm install -g pm2
```

Verify:

```bash
pm2 -v
```

## 17.2 Start a Next.js application

```bash
pm2 start npm --name "project-frontend" -- start
```

This assumes your `package.json` contains a production start script, such as:

```json
{
  "scripts": {
    "build": "next build",
    "start": "next start"
  }
}
```

## 17.3 Start an Express.js backend

```bash
pm2 start dist/server.js --name "project-backend"
```

Adjust the script path to match your build output.

## 17.4 Recommended PM2 ecosystem configuration

For multiple applications, use an ecosystem configuration file.

Create:

```bash
nano ecosystem.config.js
```

Example:

```javascript
module.exports = {
  apps: [
    {
      name: "project-frontend",
      cwd: "/home/deploy/apps/project/frontend",
      script: "npm",
      args: "start",

      instances: 1,
      exec_mode: "fork",

      autorestart: true,
      watch: false,

      max_memory_restart: "500M",

      env: {
        NODE_ENV: "production",
        PORT: 3000,
      },
    },

    {
      name: "project-backend",
      cwd: "/home/deploy/apps/project/backend",
      script: "dist/server.js",

      instances: 1,
      exec_mode: "fork",

      autorestart: true,
      watch: false,

      max_memory_restart: "500M",

      env: {
        NODE_ENV: "production",
        PORT: 5000,
      },
    },
  ],
};
```

Adapt the paths and process definitions to your actual repository structure.

Keep secrets in environment files or a dedicated secrets management system, not inside the ecosystem file.

Start applications:

```bash
pm2 start ecosystem.config.js
```

Check status:

```bash
pm2 list
```

View logs:

```bash
pm2 logs
```

## 17.5 Configure PM2 startup

Generate startup configuration:

```bash
pm2 startup
```

PM2 will print a command that must be executed with sudo.

Copy and execute that exact command.

Then save the current process list:

```bash
pm2 save
```

This allows PM2 to restore saved applications after a server reboot.

If you change Node.js versions through NVM, regenerate the PM2 startup configuration.

## 17.6 Useful PM2 commands

```bash
# List applications
pm2 list

# View logs
pm2 logs

# View specific application logs
pm2 logs project-backend

# Restart all applications
pm2 restart all

# Restart a specific application
pm2 restart project-backend

# Reload an application
pm2 reload project-backend

# Stop an application
pm2 stop project-backend

# Delete an application
pm2 delete project-backend

# Monitor resource usage
pm2 monit

# Save current process list
pm2 save
```

## 17.7 Production deployment workflow

For an existing application:

```bash
cd ~/apps/REPOSITORY

git pull origin main

npm ci

npm run build

# Run required production migrations here

pm2 reload ecosystem.config.js --update-env

pm2 save
```

For applications with multiple processes, ensure all required builds and database changes complete successfully before restarting the processes.

For zero-downtime deployments, plan around the application's health checks, migration compatibility, and process reload behavior.

---

# 18. Configure Domain & DNS

Open your domain registrar or DNS provider.

Create the required DNS records.

Example:

| Type | Name | Value |
|---|---|---|
| A | @ | YOUR_VPS_IP |
| A | www | YOUR_VPS_IP |
| A | api | YOUR_VPS_IP |
| A | ws | YOUR_VPS_IP |

Only create records for subdomains that your application uses.

Example:

```text
yourdomain.com
www.yourdomain.com
api.yourdomain.com
ws.yourdomain.com
```

Check DNS resolution:

```bash
dig yourdomain.com +short

dig api.yourdomain.com +short
```

You can also use:

```bash
nslookup yourdomain.com
```

Make sure the returned IP address matches your VPS public IP.

DNS propagation time depends on your provider and TTL settings.

---

# 19. Install SSL Certificate

Certbot automatically configures SSL certificates from Let's Encrypt.

## 19.1 Install Certbot

```bash
sudo apt update

sudo apt install certbot python3-certbot-nginx -y
```

## 19.2 Install SSL for frontend domain

```bash
sudo certbot --nginx \
-d yourdomain.com \
-d www.yourdomain.com
```

## 19.3 Install SSL for API subdomain

```bash
sudo certbot --nginx \
-d api.yourdomain.com
```

## 19.4 Install SSL for WebSocket subdomain

```bash
sudo certbot --nginx \
-d ws.yourdomain.com
```

Only request certificates for DNS records that point to your VPS and have working HTTP validation.

Certbot will update the relevant Nginx configuration.

## 19.5 Verify SSL

Open:

```text
https://yourdomain.com
https://www.yourdomain.com
https://api.yourdomain.com
https://ws.yourdomain.com
```

Check certificate renewal:

```bash
sudo certbot renew --dry-run
```

Check the renewal timer:

```bash
systemctl list-timers | grep certbot
```

Do not manually disable or remove Certbot-managed configuration without checking its renewal setup.

---

# 20. Configure MongoDB Backups

Database backups are essential for production applications.

A backup stored only on the same VPS is not sufficient protection against server failure.

## 20.1 Create backup directory

```bash
sudo mkdir -p /var/backups/mongodb

sudo chown deploy:deploy /var/backups/mongodb

chmod 700 /var/backups/mongodb
```

## 20.2 Create a MongoDB backup

For an authenticated database, configure a protected backup URI in the deploy user's environment or a protected backup configuration file.

Example:

```bash
mongodump \
  --uri="$MONGODB_BACKUP_URI" \
  --out="/var/backups/mongodb/$(date +%F)"
```

Set the backup URI securely before executing the command.

Example URI format:

```text
mongodb://BACKUP_USER:BACKUP_PASSWORD@127.0.0.1:27017/kumba?authSource=admin&replicaSet=rs0
```

Use a dedicated backup user with the appropriate backup privileges rather than using the application user.

## 20.3 Restore a backup

```bash
mongorestore \
  --uri="$MONGODB_RESTORE_URI" \
  /var/backups/mongodb/YYYY-MM-DD
```

Test restoration periodically in a separate database or isolated environment.

## 20.4 Production backup recommendations

- Schedule daily backups.
- Retain backups according to business requirements.
- Store backups outside the VPS.
- Encrypt backup files.
- Restrict backup file permissions.
- Test restoration regularly.
- Monitor backup failures.

For production environments, consider automated backup tools such as restic or another encrypted off-site backup solution.

---

# 21. Server Monitoring & Maintenance

## 21.1 Monitor CPU and memory

```bash
htop
```

Or:

```bash
free -h
```

## 21.2 Monitor disk usage

```bash
df -h
```

Find large directories:

```bash
sudo du -h --max-depth=1 /home/deploy/apps
```

## 21.3 Check running services

```bash
sudo systemctl status nginx

sudo systemctl status mongod

sudo systemctl status mysql

sudo systemctl status redis-server
```

Only check services installed on the VPS.

## 21.4 Check PM2 applications

```bash
pm2 list

pm2 monit
```

## 21.5 Check Nginx logs

```bash
sudo tail -f /var/log/nginx/access.log

sudo tail -f /var/log/nginx/error.log
```

## 21.6 Check MongoDB logs

```bash
sudo tail -f /var/log/mongodb/mongod.log
```

## 21.7 Check system logs

```bash
sudo journalctl -xe

sudo journalctl -u nginx -n 100

sudo journalctl -u mongod -n 100
```

## 21.8 Update Ubuntu

Periodically:

```bash
sudo apt update

sudo apt upgrade -y
```

Review whether a reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
  echo "Server reboot required"
fi
```

Schedule maintenance windows when rebooting production servers.

---

# 22. Useful Commands

## UFW

```bash
sudo ufw status verbose

sudo ufw status numbered

sudo ufw allow 80/tcp

sudo ufw allow 443/tcp

sudo ufw delete allow 3000

sudo ufw reload
```

## Nginx

```bash
sudo nginx -t

sudo systemctl start nginx

sudo systemctl stop nginx

sudo systemctl restart nginx

sudo systemctl reload nginx

sudo systemctl status nginx
```

## PM2

```bash
pm2 list

pm2 logs

pm2 restart all

pm2 stop all

pm2 delete all

pm2 monit

pm2 save
```

## MongoDB

```bash
sudo systemctl status mongod

sudo systemctl restart mongod

mongosh

mongosh --eval "rs.status()"
```

## MySQL

```bash
sudo systemctl status mysql

sudo systemctl restart mysql

sudo mysql
```

## Redis

```bash
sudo systemctl status redis-server

sudo systemctl restart redis-server

redis-cli ping
```

## Linux

```bash
whoami

pwd

ls -la

df -h

free -h

htop

uptime

ip addr

sudo reboot
```

---

# 23. Troubleshooting

## Issue 1: Nginx 502 Bad Gateway

**Possible causes:**

- Node.js application is not running.
- Incorrect `proxy_pass` port.
- Application crashed.
- Application is listening on a different interface or port.

Check:

```bash
pm2 list

pm2 logs

sudo nginx -t

sudo tail -f /var/log/nginx/error.log
```

Test the application:

```bash
curl http://127.0.0.1:5000
```

Make sure the backend is running on the port configured in Nginx.

## Issue 2: Port already in use

Check:

```bash
sudo ss -tulpn
```

Find the process using a port:

```bash
sudo lsof -i :5000
```

Stop or reconfigure the conflicting process.

## Issue 3: NVM command not found

Run:

```bash
source ~/.bashrc

nvm -v
```

Check whether NVM is installed under the current user:

```bash
ls -la ~/.nvm
```

Remember that NVM installations are user-specific.

## Issue 4: GitHub Permission Denied

Check:

```bash
ssh -T git@github.com

ssh-add -l

ls -la ~/.ssh
```

Make sure:

- The correct public key is registered with GitHub.
- The private key is available to the deploy user.
- The repository URL uses SSH rather than HTTPS.
- The key has access to the requested repository.

## Issue 5: MongoDB Replica Set Error

Check:

```bash
sudo systemctl status mongod

mongosh -u siteAdmin -p --authenticationDatabase admin
```

Then:

```javascript
rs.status()
```

Verify:

- Replica set name matches the application connection string.
- MongoDB is running.
- The replica set is initialized.
- Authentication credentials are correct.
- The application is connecting to the correct database.

## Issue 6: SSL Certificate Failed

Check:

```bash
sudo nginx -t

sudo systemctl status nginx

sudo ufw status

dig yourdomain.com +short
```

Ensure:

- DNS points to the correct VPS.
- Port 80 is accessible.
- Nginx is running.
- No other service is blocking HTTP validation.
- The requested domain is included in the Nginx server configuration.

## Issue 7: Application Does Not Restart After Reboot

Check:

```bash
pm2 list

pm2 startup

pm2 save
```

Ensure PM2 is running under the deploy user and its startup service is configured for that user.

---

# 24. Production Deployment Checklist

Use this checklist before considering a VPS deployment complete.

## Initial Server Setup

- [ ] SSH access verified.
- [ ] Ubuntu packages updated.
- [ ] Essential packages installed.
- [ ] Dedicated deploy user created.
- [ ] Deploy user sudo access configured.
- [ ] SSH key authentication tested.
- [ ] Root SSH access disabled after testing.

## Firewall & Security

- [ ] UFW default incoming policy set to deny.
- [ ] SSH port allowed.
- [ ] HTTP port 80 allowed.
- [ ] HTTPS port 443 allowed.
- [ ] UFW enabled and verified.
- [ ] Application ports remain private.
- [ ] Database ports remain private.
- [ ] Fail2ban installed.
- [ ] Automatic security updates configured.

## Runtime & Tools

- [ ] NVM installed under deploy user.
- [ ] Node.js LTS installed.
- [ ] npm or pnpm configured.
- [ ] GitHub SSH connection verified.
- [ ] Nginx installed.
- [ ] PM2 installed.

## Database

- [ ] Required database installed.
- [ ] Database service enabled.
- [ ] Database authentication enabled.
- [ ] Dedicated application database user created.
- [ ] MongoDB Replica Set initialized if required.
- [ ] Database accessible locally.
- [ ] Database port not publicly exposed.
- [ ] Backup strategy configured.

## Application Deployment

- [ ] GitHub repository cloned.
- [ ] Production environment variables configured.
- [ ] `.env` permissions restricted.
- [ ] Dependencies installed.
- [ ] Application built successfully.
- [ ] Database migrations or required synchronization completed.
- [ ] Application tested locally.
- [ ] PM2 processes started.
- [ ] PM2 startup configured.
- [ ] PM2 process list saved.

## Nginx & Domain

- [ ] DNS records configured.
- [ ] Frontend Nginx configuration added.
- [ ] Backend Nginx configuration added.
- [ ] WebSocket configuration added if required.
- [ ] Nginx configuration tested.
- [ ] Nginx reloaded successfully.
- [ ] Frontend accessible.
- [ ] Backend API accessible.

## SSL & Final Verification

- [ ] SSL installed for required domains.
- [ ] HTTPS working.
- [ ] API HTTPS working.
- [ ] WebSocket connection tested if applicable.
- [ ] SSL renewal tested.
- [ ] Application restart tested.
- [ ] Server reboot recovery tested.
- [ ] Database backup tested.
- [ ] Backup restoration tested.
- [ ] Logs and monitoring verified.

---

# Important Notes

1. **Never run production applications as root.** Use the dedicated deploy user.
2. **Never expose database ports publicly** unless there is a specific, secured remote-access requirement.
3. **Never commit `.env` files, SSH private keys, database passwords, or JWT secrets to GitHub.**
4. **Use `npm ci` or `pnpm install --frozen-lockfile`** for reproducible deployments.
5. **Use PM2 to manage long-running Node.js processes.**
6. **Use Nginx as the public reverse proxy.**
7. **Use SSL for all public application domains and subdomains.**
8. **Configure automated off-server backups** for production databases.
9. **Test application and database recovery** before considering deployment complete.
10. **Keep application ports, MongoDB, MySQL, and Redis restricted to localhost** when all services run on the same VPS.

---

# Official Documentation

| Technology | Documentation |
|---|---|
| Ubuntu Server | https://ubuntu.com/server/docs |
| UFW | https://ubuntu.com/server/docs/how-to/security/firewalls/ |
| NVM | https://github.com/nvm-sh/nvm |
| Node.js | https://nodejs.org/en/download |
| GitHub SSH | https://docs.github.com/en/authentication/connecting-to-github-with-ssh |
| Nginx | https://nginx.org/en/docs/ |
| MongoDB | https://www.mongodb.com/docs/manual/ |
| MySQL | https://dev.mysql.com/doc/ |
| Redis | https://redis.io/docs/latest/ |
| PM2 | https://pm2.io/docs/runtime/guide/ |
| Certbot | https://certbot.eff.org/ |
| Prisma | https://www.prisma.io/docs |

---

**End of Production VPS Setup & Deployment Guide.**
