# 🚀 Ultimate Production VPS Deployment Guide Using Termius

> Ubuntu Server 24.04 LTS | Termius | Node.js | Express.js | TypeScript | Prisma | MongoDB | Redis | BullMQ | PM2 | Nginx | SSL

A complete, beginner-friendly, step-by-step production deployment guide using **Termius as the only SSH terminal and server management application**.

This guide covers everything from preparing a completely fresh VPS to deploying, securing, monitoring, updating and maintaining a production application.

---

# 📑 Table of Contents

## Phase 1 — Preparation

- [ ] Step 01 — Understand the deployment architecture
- [ ] Step 02 — Prepare required accounts and information
- [ ] Step 03 — Prepare your Node.js application
- [ ] Step 04 — Install and configure Termius
- [ ] Step 05 — Generate an SSH key using Termius
- [ ] Step 06 — Purchase and configure the VPS
- [ ] Step 07 — Configure domain and DNS
- [ ] Step 08 — Connect to the VPS using Termius

## Phase 2 — Server Configuration and Security

- [ ] Step 09 — Verify the server
- [ ] Step 10 — Update Ubuntu
- [ ] Step 11 — Install essential packages
- [ ] Step 12 — Configure timezone
- [ ] Step 13 — Create a non-root deployment user
- [ ] Step 14 — Configure SSH access for the deployment user
- [ ] Step 15 — Create a deployment Host in Termius
- [ ] Step 16 — Configure the firewall
- [ ] Step 17 — Harden SSH security
- [ ] Step 18 — Configure Fail2Ban
- [ ] Step 19 — Configure automatic security updates
- [ ] Step 20 — Configure swap memory

## Phase 3 — Runtime and GitHub

- [ ] Step 21 — Install NVM
- [ ] Step 22 — Install Node.js
- [ ] Step 23 — Install PM2
- [ ] Step 24 — Configure GitHub deployment keys
- [ ] Step 25 — Verify GitHub access

## Phase 4 — Database and Redis

- [ ] Step 26 — Choose MongoDB hosting
- [ ] Step 27 — Configure MongoDB Atlas
- [ ] Step 28 — Install self-hosted MongoDB
- [ ] Step 29 — Configure MongoDB security
- [ ] Step 30 — Configure MongoDB replica set
- [ ] Step 31 — Create MongoDB users
- [ ] Step 32 — Verify MongoDB connectivity
- [ ] Step 33 — Install and configure Redis

## Phase 5 — Application Deployment

- [ ] Step 34 — Create the application directory structure
- [ ] Step 35 — Clone the GitHub repository
- [ ] Step 36 — Inspect application requirements
- [ ] Step 37 — Configure production environment variables
- [ ] Step 38 — Prepare the first application release
- [ ] Step 39 — Install project dependencies
- [ ] Step 40 — Configure Prisma
- [ ] Step 41 — Build the application
- [ ] Step 42 — Start the application with PM2
- [ ] Step 43 — Verify the application
- [ ] Step 44 — Configure BullMQ background workers
- [ ] Step 45 — Configure PM2 automatic startup
- [ ] Step 46 — Configure PM2 log rotation

## Phase 6 — Domain, Nginx and HTTPS

- [ ] Step 47 — Install Nginx
- [ ] Step 48 — Verify DNS propagation
- [ ] Step 49 — Configure Nginx reverse proxy
- [ ] Step 50 — Test HTTP access
- [ ] Step 51 — Install SSL certificates
- [ ] Step 52 — Enable the complete HTTPS API
- [ ] Step 53 — Verify automatic SSL renewal

## Phase 7 — Backup and Production Verification

- [ ] Step 54 — Test application functionality
- [ ] Step 55 — Configure database backups
- [ ] Step 56 — Test database restoration
- [ ] Step 57 — Download backups using Termius SFTP
- [ ] Step 58 — Configure off-server backups
- [ ] Step 59 — Configure monitoring
- [ ] Step 60 — Perform a full server reboot test
- [ ] Step 61 — Complete the production checklist

## Phase 8 — Future Maintenance

- Step 62 — Deploy future GitHub updates
- Step 63 — Roll back a failed deployment
- Step 64 — Update environment variables
- Step 65 — Manage files using Termius SFTP
- Step 66 — Create reusable Termius Snippets
- Step 67 — Maintain the server
- Step 68 — Useful commands
- Step 69 — Troubleshooting
- Step 70 — Production security checklist
- Step 71 — Official documentation

---

# ⚠️ READ THIS BEFORE STARTING

## Who is this guide for?

This guide is designed for someone who:

- Has purchased or plans to purchase a VPS.
- Wants to use Termius for deployment.
- Does not want to use Windows CMD.
- Does not want to use PowerShell.
- Does not want to use Git Bash.
- Does not want to use a separate SSH client.
- Wants to deploy a Node.js backend application from GitHub.
- Wants to follow instructions sequentially.

You will execute all normal server deployment commands inside Termius.

You will still need access to your VPS provider, GitHub, DNS provider and optional MongoDB Atlas dashboards for account-level configuration.

## Mandatory rules

> [!CAUTION]
> Follow Steps 01–61 in order during your first deployment.
>
> Stop if a command produces an unexpected error.
>
> Never execute the entire README as a single script.
>
> Never continue a deployment after a failed security, database or build operation.

1. Copy one command block at a time.
2. Wait for each command to finish.
3. Read the checkpoint before continuing.
4. Replace every placeholder with your actual information.
5. Never paste configuration file contents directly into the shell unless instructed.
6. Never share private SSH keys.
7. Never commit production credentials to GitHub.
8. Never close your working SSH session before verifying another login.
9. Never expose MongoDB or Redis directly to the internet.
10. Never run destructive database commands without a verified backup.
11. Skip optional sections when they do not apply.
12. Keep the VPS provider's recovery console accessible.

---

# 📌 Understand the instruction labels

| Label | Meaning |
|---|---|
| 📱 TERMIUS | Perform an action inside the Termius app |
| 🔴 ROOT | Run the command inside the initial administrator SSH session |
| 🟢 DEPLOY | Run the command inside the deployment user's SSH session |
| 🍃 MONGOSH | Run the command inside MongoDB shell |
| 📝 FILE | Paste the content inside the specified file |
| 🌐 DASHBOARD | Perform an action using a service dashboard |
| 🌍 BROWSER | Verify a URL from an independent browser or device |
| ✅ CHECKPOINT | Verify the result before continuing |
| ⚠️ OPTIONAL | Complete only if required |
| ❌ RECOVERY | Use only when something has failed |

---

# 📌 How to use Termius during deployment

You will create two saved Hosts and occasionally open a third SSH session for testing.

| Session | Termius Host | Username | Purpose |
|---|---|---|---|
| A | VPS Setup | root or ubuntu | Initial server configuration |
| B | VPS Deploy | deploy | Regular deployment and maintenance |
| C | VPS Deploy | deploy | Independent SSH login testing |

After initial server security configuration, you will normally use only:

```text
VPS Deploy
```

## Termius keyboard shortcuts

| Action | Shortcut |
|---|---|
| Cancel running command | Ctrl + C |
| Clear terminal | Ctrl + L |
| Exit SSH session | exit |
| Exit MongoDB shell | exit |
| Exit live logs | Ctrl + C |
| Save Nano file | Ctrl + O |
| Confirm filename | Enter |
| Exit Nano | Ctrl + X |
| Search inside Nano | Ctrl + W |
| Cut current line in Nano | Ctrl + K |

On mobile devices, use the Termius keyboard toolbar to access Ctrl, Esc, Tab and arrow keys.

For example, to save a file in Nano:

1. Tap `Ctrl`.
2. Tap `O`.
3. Press Enter.
4. Tap `Ctrl`.
5. Tap `X`.

When Linux requests a password, the terminal may show no characters while typing.

This is normal.

## Copying multiline commands

Some commands in this guide contain:

```text
<<'EOF'
```

When copying these commands, copy the entire block, including the final `EOF` line.

Do not manually remove quotation marks, backslashes or indentation.

If Termius displays a multiline paste confirmation, review the content before accepting.

Avoid storing passwords, database connection strings or private keys in Termius Snippets.

---

# PHASE 1 — PREPARATION

---

# Step 01 — Understand the deployment architecture

Your deployment will follow this architecture:

```text
                         INTERNET
                             │
                             ▼
                       Domain / DNS
                             │
                             ▼
                     HTTPS — Port 443
                             │
                             ▼
                           NGINX
                       Reverse Proxy
                             │
                             ▼
                     127.0.0.1:5000
                             │
                             ▼
                            PM2
                             │
                             ▼
                  Node.js + Express.js
                             │
                  TypeScript Application
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
          Prisma ORM                      Redis
              │                             │
              ▼                             ▼
           MongoDB                    BullMQ Workers
```

## Technologies used

| Technology | Purpose |
|---|---|
| Termius | SSH connection and server management |
| Ubuntu 24.04 LTS | Server operating system |
| NVM | Node.js version management |
| Node.js | Application runtime |
| Express.js | Backend API |
| TypeScript | Application development |
| Prisma | Database ORM |
| MongoDB | Application database |
| Redis | Caching and message queues |
| BullMQ | Background jobs |
| PM2 | Application process management |
| Nginx | Reverse proxy |
| Certbot | SSL certificate management |
| UFW | Firewall |
| Fail2Ban | Repeated failed login protection |
| GitHub | Source code management |
| SFTP | Secure file transfer |

## Server port configuration

| Port | Service | Publicly accessible |
|---|---|---|
| 22 | SSH | Administrator access |
| 80 | HTTP | Yes |
| 443 | HTTPS | Yes |
| 5000 | Node.js API | No |
| 27017 | MongoDB | No |
| 6379 | Redis | No |
| 3000 | Optional frontend | No |

Nginx will be the public application entry point.

---

# Step 02 — Prepare required accounts and information

## 2.1 Required accounts

Make sure you have:

- [ ] VPS provider account
- [ ] GitHub account
- [ ] GitHub repository access
- [ ] Permission to create deploy keys
- [ ] Registered domain
- [ ] DNS management access
- [ ] Termius app
- [ ] Password manager
- [ ] VPS recovery console access

## 2.2 Recommended VPS specifications

For a small or medium backend application:

| Resource | Recommended starting point |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Architecture | x86_64 |
| CPU | 2 vCPU |
| RAM | 4 GB |
| Storage | 50 GB SSD or NVMe |
| Public IPv4 | Required |
| Provider backups | Recommended |

For MongoDB, Redis, API processes, background workers and application builds running on the same server, consider 8 GB RAM or more.

Actual requirements depend on your workload.

## 2.3 Replace the following placeholders

Before deploying, prepare a private copy of this README.

Replace the following placeholders throughout the guide, or substitute them carefully before pasting each command into Termius.

| Placeholder | Example | Description |
|---|---|---|
| `VPS_IPV4` | `203.0.113.10` | Your actual VPS public IPv4 |
| `API_HOSTNAME` | `api.example.com` | Your backend domain |
| `REPO_SLUG` | `username/my-backend` | GitHub owner and repository |
| `DEPLOY_BRANCH` | `main` | Production branch |
| `ENTRY_FILE` | `dist/server.js` | Compiled application entry file |
| `HEALTH_ROUTE` | `health` | Public health route |
| `CERT_EMAIL` | `admin@example.com` | SSL registration email |

Important:

- Do not include `https://` in `API_HOSTNAME`.
- Do not include `.git` in `REPO_SLUG`.
- Do not include a leading slash in `HEALTH_ROUTE`.
- Do not use spaces or shell operators in replacement values.
- Do not put passwords in this README.

## 2.4 Fixed values used in this guide

For simplicity, keep the following values unchanged.

| Configuration | Value |
|---|---|
| Deployment username | `deploy` |
| Application name | `my-api` |
| Application port | `5000` |
| Application directory | `/home/deploy/app` |
| MongoDB database | `my_database` |
| MongoDB replica set | `rs0` |
| MongoDB administrator | `siteAdmin` |
| MongoDB application user | `appUser` |
| MongoDB backup user | `backupUser` |
| Redis port | `6379` |
| SSH port | `22` |

## 2.5 Credentials you will create

Save these in your password manager during deployment.

- [ ] Termius SSH key passphrase
- [ ] VPS initial administrator credentials
- [ ] Linux deploy user password
- [ ] MongoDB administrator password
- [ ] MongoDB application password
- [ ] MongoDB backup password
- [ ] JWT access token secret
- [ ] JWT refresh token secret
- [ ] Other application secrets

Use unique passwords for each purpose.

---

# Step 03 — Prepare your Node.js application

Before deploying, confirm your application has been tested and pushed to GitHub.

This guide assumes:

- A single backend project at the repository root.
- Node.js 22 compatibility.
- Express.js and TypeScript.
- A production build script.
- A compiled JavaScript entry point.
- Prisma configured for MongoDB.
- One committed package manager lockfile.
- A fresh application database.
- A production entry point that can run directly with Node.js.

## 3.1 Verify package.json

Example:

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node ENTRY_FILE"
  }
}
```

Your application may use a different build command or compiled entry point.

Possible entry paths:

```text
dist/server.js
dist/index.js
dist/app.js
dist/src/server.js
build/server.js
```

Confirm the actual entry point before continuing.

## 3.2 Configure the Express application

Your Express application should read its port from environment variables.

Example:

```typescript
import express from "express";

const app = express();

app.set("trust proxy", "loopback");

app.use(express.json());

app.get("/HEALTH_ROUTE", (_req, res) => {
  res.status(200).json({
    success: true,
    message: "API is running",
  });
});

const PORT = Number(process.env.PORT || 5000);

app.listen(PORT, "127.0.0.1", () => {
  console.log(`Server running on port ${PORT}`);
});
```

Adapt the existing application.

Do not add a second `app.listen()` if one already exists.

Place the health endpoint before authentication middleware and catch-all routes.

The health endpoint should not expose sensitive server information.

## 3.3 Configure Prisma

A conventional Prisma MongoDB datasource resembles:

```prisma
datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}
```

Use the configuration format required by your installed Prisma version.

Confirm the locked Prisma and Prisma Client versions support MongoDB.

Do not automatically upgrade Prisma to the newest major version during deployment.

## 3.4 Verify .gitignore

Your repository should exclude production secrets and generated files.

Example:

```gitignore
node_modules/
dist/
.env
.env.local
.env.production
*.log
```

An example environment file containing no real secrets may be committed.

```text
.env.example
```

## 3.5 Verify package manager

Your repository should contain one intended lockfile.

| Lockfile | Package manager |
|---|---|
| package-lock.json | npm |
| pnpm-lock.yaml | pnpm |
| yarn.lock | Yarn |

For pnpm or Yarn, pin the intended package manager version in `package.json`.

### ✅ CHECKPOINT

- [ ] Application works.
- [ ] Production build works.
- [ ] Correct entry point is known.
- [ ] Health endpoint exists.
- [ ] Required environment variables are known.
- [ ] Production secrets are excluded from Git.
- [ ] Latest code is pushed to GitHub.

---

# Step 04 — Install and configure Termius

📱 TERMIUS

Download Termius from:

https://termius.com/

Termius is available for:

- Windows
- macOS
- Linux
- Android
- iOS

Install and open the application.

Sign in or create an account if required by your selected features.

## 4.1 Understand the Termius interface

| Feature | Purpose |
|---|---|
| Hosts | Saved VPS connections |
| Keychain | SSH keys and identities |
| Terminal | Execute commands on the VPS |
| SFTP | Upload and download files |
| Snippets | Reusable commands |
| Port Forwarding | Optional SSH tunnels |
| Known Hosts | Previously accepted server identities |

Menu labels may vary between desktop, mobile and Termius versions.

## 4.2 Secure Termius

Recommended:

- Enable account multi-factor authentication if available.
- Enable device authentication or application lock.
- Use a private vault for personal production credentials.
- Keep your account recovery information secure.
- Avoid sharing production keys with unrelated users.
- Avoid recording sessions containing secrets.
- Disable automatic command execution on paste if your version provides that option.

### ✅ CHECKPOINT

Termius is installed and ready.

---

# Step 05 — Generate an SSH key using Termius

📱 TERMIUS

You will generate the SSH key directly inside Termius.

No local terminal is required.

## 5.1 Open Keychain

Navigate to:

```text
Termius
→ Keychain
→ Keys
→ New Key or +
→ Generate Key
```

Depending on your version, the menu may simply be called `Keychain` or `Keys`.

## 5.2 Generate the key

Configure:

```text
Label: VPS Production

Type: ED25519

Passphrase: Your strong private passphrase
```

Generate and save the key.

Save the passphrase in your password manager.

Keep a secure recovery method for the key.

## 5.3 Copy the public key

Open:

```text
Keychain
→ VPS Production
→ Copy Public Key
```

On some versions, use:

```text
Share
→ Public Key
```

The copied public key should resemble:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... production
```

It must be one complete line.

> [!CAUTION]
> Never share the private key.
>
> If the copied text begins with `-----BEGIN OPENSSH PRIVATE KEY-----`, you selected the wrong option.
>
> Clear the clipboard and copy the public key instead.

## 5.4 Understand the two SSH keys used in this guide

| Key | Stored in | Purpose |
|---|---|---|
| VPS Production | Termius Keychain | Connect your device to the VPS |
| github_api | VPS | Allow the VPS to clone GitHub repositories |

You will create the second key later.

### ✅ CHECKPOINT

- [ ] Termius SSH key is generated.
- [ ] Private key remains protected.
- [ ] Public key is ready.
- [ ] Passphrase is securely saved.

---

# Step 06 — Purchase and configure the VPS

🌐 VPS PROVIDER DASHBOARD

Create a new VPS.

Choose:

```text
Operating System: Ubuntu Server 24.04 LTS

Architecture: x86_64

CPU: 2 vCPU or higher

RAM: 4 GB or higher

Storage: 50 GB or higher

Public IPv4: Enabled
```

## 6.1 Add your Termius public key

During server creation, look for:

```text
SSH Keys
Add SSH Key
Authentication
Public Key
```

Paste the public key copied from Termius.

Do not paste the private key.

If your provider supplies only an initial root password, you can use that password for your first Termius connection.

You will configure key-based access before disabling password login.

## 6.2 Configure the provider firewall

Allow the following incoming connections:

| Protocol | Port | Source |
|---|---|---|
| TCP | 22 | Your administrative public IP where possible |
| TCP | 80 | Anywhere |
| TCP | 443 | Anywhere |

Keep these ports closed publicly:

```text
5000
27017
6379
3000
```

If you regularly use Termius through changing mobile networks, make sure you can update the administrative IP restriction through your VPS provider.

Allow required outbound connections for DNS, package installation, GitHub, time synchronization and external services.

## 6.3 Enable provider backups

Enable automatic provider backups if available and appropriate for your budget.

Provider snapshots supplement your database backup strategy.

## 6.4 Record the VPS information

Save:

```text
Public IP:
Initial Username:
Initial Password if provided:
Recovery Console:
Server Region:
```

Store credentials in your password manager.

## 6.5 Verify emergency recovery access

Open the VPS provider's recovery console.

Confirm you can access the server independently of Termius.

Find the server SSH host key fingerprints in the provider dashboard.

If the dashboard does not display them, use the trusted provider console to run:

```bash
for key in /etc/ssh/ssh_host_*_key.pub; do
  ssh-keygen -lf "$key"
done
```

Record the fingerprints.

This is an independent server identity check.

### ✅ CHECKPOINT

- [ ] VPS is running.
- [ ] Ubuntu 24.04 is selected.
- [ ] Public IPv4 is available.
- [ ] Termius public key is installed or initial login credentials are available.
- [ ] Recovery console works.
- [ ] Firewall is configured.
- [ ] Server SSH fingerprints are recorded.

---

# Step 07 — Configure domain and DNS

🌐 DOMAIN PROVIDER DASHBOARD

Open your domain DNS management page.

Create an A record.

Example:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | api | VPS_IPV4 | Auto |

Expected hostname:

```text
API_HOSTNAME
```

Example:

```text
api.example.com
```

If using Cloudflare, configure the record as:

```text
DNS Only
```

Use DNS-only mode throughout this initial deployment.

Do not configure an AAAA record unless IPv6 is fully configured and tested.

Resolve conflicting DNS records before continuing.

DNS propagation can take several minutes or longer.

You can continue server configuration while DNS propagates.

### ✅ CHECKPOINT

The API domain A record points to your VPS public IPv4.

---

# Step 08 — Connect to the VPS using Termius

📱 TERMIUS

## 8.1 Create your first Host

Navigate to:

```text
Termius
→ Hosts
→ New Host or +
```

Enter:

| Field | Value |
|---|---|
| Label | VPS Setup |
| Address | VPS_IPV4 |
| Protocol | SSH |
| Port | 22 |
| Username | root |
| Key | VPS Production |
| Agent Forwarding | Disabled |

If your provider uses `ubuntu` as the initial username, use `ubuntu` instead of `root`.

If the provider supplied an initial password instead of SSH key authentication, use that password for this Host only.

Save the Host.

## 8.2 Connect

Open:

```text
Hosts
→ VPS Setup
→ Connect
```

Termius may display a server authenticity warning.

Compare the displayed fingerprint with the matching server fingerprint recorded in Step 06.

Accept only if it matches.

Enter your key passphrase or initial server password when requested.

## 8.3 Verify the connection

🔴 ROOT — SESSION A

```bash
whoami
```

Expected:

```text
root
```

If the result is:

```text
ubuntu
```

Run:

```bash
sudo -i
```

Then verify:

```bash
whoami
```

Expected:

```text
root
```

> [!IMPORTANT]
> Keep this Termius session connected until Step 17 is complete.
>
> On mobile, avoid closing Termius or allowing the device to terminate the app while changing SSH settings.

### ✅ CHECKPOINT

You are connected to your VPS inside Termius with root privileges.

---

# PHASE 2 — SERVER CONFIGURATION AND SECURITY

---

# Step 09 — Verify the server

🔴 ROOT — VPS Setup

Verify Ubuntu version:

```bash
cat /etc/os-release
```

Expected:

```text
Ubuntu 24.04 LTS
```

Verify architecture:

```bash
uname -m
```

Expected for this guide:

```text
x86_64
```

Check CPU:

```bash
nproc
```

Check memory:

```bash
free -h
```

Check disk space:

```bash
df -h /
```

Check existing listening services:

```bash
ss -ltnp
```

Check hostname:

```bash
hostname
```

Verify the current time:

```bash
date
```

### ✅ CHECKPOINT

Confirm you are connected to the correct fresh server.

If the server already contains applications, databases or custom services, stop and prepare a migration plan.

---

# Step 10 — Update Ubuntu

🔴 ROOT — VPS Setup

Update package information:

```bash
apt update
```

Upgrade installed packages:

```bash
apt upgrade
```

Review proposed changes.

Enter:

```text
Y
```

Wait until the upgrade finishes.

Check whether a reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
  echo "REBOOT REQUIRED"
else
  echo "NO REBOOT REQUIRED"
fi
```

If the result is `NO REBOOT REQUIRED`, continue to Step 11.

If the result is `REBOOT REQUIRED`, execute:

```bash
reboot
```

Termius will disconnect.

Wait until the VPS restarts.

📱 TERMIUS

Reconnect:

```text
Hosts
→ VPS Setup
→ Connect
```

If using the ubuntu account, regain root privileges:

```bash
sudo -i
```

Verify:

```bash
whoami
```

Expected:

```text
root
```

### ✅ CHECKPOINT

Ubuntu is updated and any required initial reboot is complete.

---

# Step 11 — Install essential packages

🔴 ROOT — VPS Setup

Copy the complete block:

```bash
apt install -y \
  sudo \
  curl \
  wget \
  git \
  nano \
  unzip \
  zip \
  htop \
  build-essential \
  python3 \
  ca-certificates \
  gnupg \
  openssl \
  ufw \
  fail2ban \
  dnsutils \
  unattended-upgrades \
  apt-listchanges
```

Wait for installation to finish.

Verify Git:

```bash
git --version
```

Verify curl:

```bash
curl --version
```

Verify OpenSSL:

```bash
openssl version
```

Verify Nano:

```bash
nano --version
```

### ✅ CHECKPOINT

All essential packages are installed successfully.

---

# Step 12 — Configure timezone

🔴 ROOT — VPS Setup

UTC is recommended for server logs, database timestamps and scheduled jobs.

Set timezone:

```bash
timedatectl set-timezone UTC
```

Verify:

```bash
timedatectl
```

Expected timezone:

```text
Etc/UTC
```

or:

```text
UTC
```

Verify time synchronization is active.

### ✅ CHECKPOINT

The server uses the correct time and timezone.

---

# Step 13 — Create a non-root deployment user

🔴 ROOT — VPS Setup

Create the deployment user:

```bash
adduser deploy
```

You will be asked to enter:

```text
New password:
Retype new password:
```

Create a strong password.

Save it in your password manager.

This password will be used when executing `sudo` commands.

You may leave the optional profile information empty.

Press Enter for:

```text
Full Name
Room Number
Work Phone
Home Phone
Other
```

Confirm with:

```text
Y
```

Grant sudo privileges:

```bash
usermod -aG sudo deploy
```

Verify:

```bash
id deploy
```

Expected output includes:

```text
sudo
```

Verify the home directory:

```bash
ls -ld /home/deploy
```

### ✅ CHECKPOINT

- [ ] Deploy user exists.
- [ ] Deploy password is securely saved.
- [ ] Deploy user belongs to the sudo group.

---

# Step 14 — Configure SSH access for the deployment user

🔴 ROOT — VPS Setup

Create the SSH directory:

```bash
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
```

Create the authorized keys file:

```bash
touch /home/deploy/.ssh/authorized_keys
```

Set ownership:

```bash
chown deploy:deploy /home/deploy/.ssh/authorized_keys
```

Set permissions:

```bash
chmod 600 /home/deploy/.ssh/authorized_keys
```

Open the file:

```bash
nano /home/deploy/.ssh/authorized_keys
```

📱 TERMIUS

Without disconnecting your SSH session, open:

```text
Keychain
→ VPS Production
→ Copy Public Key
```

Return to the running VPS Setup session.

📝 FILE

Paste the public key into Nano.

The content should resemble:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... production
```

Make sure it is one complete line.

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

Verify permissions:

```bash
ls -la /home/deploy/.ssh
```

Expected:

```text
drwx------ .ssh
-rw------- authorized_keys
```

Verify the key format:

```bash
ssh-keygen -lf /home/deploy/.ssh/authorized_keys
```

Expected output includes an ED25519 fingerprint.

### ✅ CHECKPOINT

The Termius public key is installed for the deploy user.

---

# Step 15 — Create a deployment Host in Termius

> [!CAUTION]
> Keep the existing VPS Setup session open.

📱 TERMIUS

Navigate to:

```text
Hosts
→ New Host
```

Enter:

| Field | Value |
|---|---|
| Label | VPS Deploy |
| Address | VPS_IPV4 |
| Protocol | SSH |
| Port | 22 |
| Username | deploy |
| Password | Leave empty |
| Key | VPS Production |
| Agent Forwarding | Disabled |

Save the Host.

Connect:

```text
Hosts
→ VPS Deploy
→ Connect
```

Open it as a separate session.

This is Session B.

If Termius asks for the private key passphrase, enter it.

If Termius asks for the server login password instead of using the configured key, stop and investigate your SSH key configuration.

🟢 DEPLOY — SESSION B

Verify the current user:

```bash
whoami
```

Expected:

```text
deploy
```

Verify the home directory:

```bash
pwd
```

Expected:

```text
/home/deploy
```

Test sudo:

```bash
sudo whoami
```

Enter the Linux deploy user's password.

Expected:

```text
root
```

### ✅ CHECKPOINT

You now have:

```text
Session A → VPS Setup  → root

Session B → VPS Deploy → deploy
```

Both sessions must remain available.

From now on, execute all normal deployment commands inside `VPS Deploy`.

---

# Step 16 — Configure the firewall

🟢 DEPLOY — VPS Deploy

Verify SSH listening port:

```bash
sudo ss -ltnp | grep ':22 '
```

If SSH is not using port 22, stop and adjust the firewall and Termius connection settings accordingly.

Check existing firewall configuration:

```bash
sudo ufw status verbose
```

Check previously added rules:

```bash
sudo ufw show added
```

On a fresh VPS, there should be no unexpected custom rules.

Set default incoming policy:

```bash
sudo ufw default deny incoming
```

Set outgoing policy:

```bash
sudo ufw default allow outgoing
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Review the rules:

```bash
sudo ufw show added
```

Confirm SSH is allowed before continuing.

Enable UFW:

```bash
sudo ufw enable
```

Enter:

```text
y
```

Verify:

```bash
sudo ufw status verbose
```

Expected:

```text
Status: active

22/tcp      ALLOW IN
80/tcp      ALLOW IN
443/tcp     ALLOW IN
```

## 16.1 Test a new Termius connection

📱 TERMIUS

Keep Sessions A and B open.

Start another independent connection:

```text
Hosts
→ VPS Deploy
→ New Session or Connect
```

This is Session C.

If Termius reopens Session B, create a temporary Host called `VPS Test` using the same credentials.

Make sure a fresh SSH authentication takes place.

Disable connection sharing for this test if your Termius version provides that setting.

🟢 DEPLOY — SESSION C

```bash
whoami
```

Expected:

```text
deploy
```

```bash
sudo whoami
```

Expected:

```text
root
```

Close only Session C:

```bash
exit
```

Return to Session B.

### ✅ CHECKPOINT

- [ ] Firewall is active.
- [ ] New SSH connection works.
- [ ] SSH port is allowed.
- [ ] HTTP and HTTPS are allowed.
- [ ] MongoDB, Redis and application ports remain closed publicly.

---

# Step 17 — Harden SSH security

🟢 DEPLOY — VPS Deploy

> [!CAUTION]
> Continue only after confirming a completely new Termius login with the deployment SSH key.
>
> Keep the original administrator session open.

## 17.1 Back up SSH configuration

```bash
sudo cp -an /etc/ssh/sshd_config /etc/ssh/sshd_config.original
```

## 17.2 Create the SSH security configuration

```bash
sudo nano /etc/ssh/sshd_config.d/00-production.conf
```

📝 FILE

Paste:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 5
```

Save and exit.

## 17.3 Validate configuration

```bash
sudo sshd -t
```

Expected:

```text
No output
```

If an error appears, fix it before continuing.

Verify effective settings:

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitemptypasswords) '
```

Expected:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
permitemptypasswords no
```

If the values differ, inspect existing SSH directives.

```bash
sudo grep -nE 'Include|Match|Authentication|PermitRootLogin' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf
```

Do not continue until the effective settings are correct.

## 17.4 Reload SSH

```bash
sudo sshd -t && sudo systemctl reload ssh
```

## 17.5 Test another independent connection

📱 TERMIUS

Open a new connection to:

```text
VPS Deploy
```

Run:

```bash
whoami
```

Expected:

```text
deploy
```

Test sudo:

```bash
sudo whoami
```

Expected:

```text
root
```

If this fails, keep Sessions A and B connected.

Use the SSH recovery instructions in Step 69.

## 17.6 Close the administrator session

Only after the new connection succeeds, switch to:

```text
VPS Setup
```

Close the original administrator session.

```bash
exit
```

If you initially connected as ubuntu and used `sudo -i`, another `exit` may be required to disconnect completely.

Remove any temporary administrator password saved in Termius.

Do not delete your VPS Production SSH key.

From this point forward, use:

```text
VPS Deploy
```

### ✅ CHECKPOINT

- [ ] Root SSH login is disabled.
- [ ] Password-based SSH authentication is disabled.
- [ ] SSH key authentication works.
- [ ] Deployment user can use sudo.
- [ ] New independent Termius connections work.

---

# Step 18 — Configure Fail2Ban

🟢 DEPLOY — VPS Deploy

Create an SSH jail configuration:

```bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

📝 FILE

```ini
[sshd]
enabled = true
port = 22
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
```

Save and exit.

Validate:

```bash
sudo fail2ban-client -t
```

Enable Fail2Ban:

```bash
sudo systemctl enable fail2ban
```

Restart:

```bash
sudo systemctl restart fail2ban
```

Check status:

```bash
sudo systemctl is-active fail2ban
```

Expected:

```text
active
```

Verify SSH jail:

```bash
sudo fail2ban-client status sshd
```

Avoid repeatedly attempting failed SSH logins, as your IP can be temporarily blocked.

### ✅ CHECKPOINT

Fail2Ban is running and monitoring SSH.

---

# Step 19 — Configure automatic security updates

🟢 DEPLOY — VPS Deploy

Run:

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Use the Termius arrow keys to select:

```text
Yes
```

Press Enter.

Verify:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Expected settings include:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Check timer:

```bash
systemctl list-timers apt-daily-upgrade.timer
```

Test configuration:

```bash
sudo unattended-upgrade --dry-run --debug
```

Wait for completion.

Keep automatic reboots disabled unless planned downtime is acceptable.

### ✅ CHECKPOINT

Automatic Ubuntu security updates are configured.

---

# Step 20 — Configure swap memory

⚠️ OPTIONAL

Swap can help prevent memory exhaustion during application compilation.

Check existing swap:

```bash
swapon --show
```

Check RAM:

```bash
free -h
```

Check disk:

```bash
df -h /
```

If sufficient swap already exists, continue to Step 21.

For a fresh VPS using ext4 with at least 3 GB free disk space and no existing swap, follow the instructions below.

Verify prerequisites:

```bash
test "$(findmnt -n -o FSTYPE /)" = ext4 && test ! -e /swapfile && test -z "$(swapon --noheadings --show)" && echo "READY"
```

Continue only if the output is:

```text
READY
```

Also confirm your VPS provider permits swap files.

Create a 2 GB swap file:

```bash
sudo fallocate -l 2G /swapfile
```

Set permissions:

```bash
sudo chmod 600 /swapfile
```

Prepare swap:

```bash
sudo mkswap /swapfile
```

Enable swap:

```bash
sudo swapon /swapfile
```

Verify:

```bash
swapon --show
```

Expected:

```text
/swapfile    file    2G
```

Only after successful activation, make swap persistent:

```bash
grep -qE '^/swapfile[[:space:]]' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Validate filesystem configuration:

```bash
sudo findmnt --verify
```

Check memory:

```bash
free -h
```

### ✅ CHECKPOINT

Swap is active and configured to return after reboot.

---

# PHASE 3 — RUNTIME AND GITHUB

---

# Step 21 — Install NVM

🟢 DEPLOY — VPS Deploy

Verify the current user:

```bash
whoami
```

Expected:

```text
deploy
```

Return to the home directory:

```bash
cd ~
```

Install NVM using a pinned release:

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

Add NVM to your Bash configuration:

```bash
cat >> ~/.bashrc <<'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
EOF
```

Load NVM:

```bash
export NVM_DIR="$HOME/.nvm"
```

```bash
. "$NVM_DIR/nvm.sh"
```

Verify:

```bash
nvm --version
```

### ✅ CHECKPOINT

NVM displays its installed version.

Do not install NVM as root.

---

# Step 22 — Install Node.js

🟢 DEPLOY — VPS Deploy

This guide uses Node.js 22.

Confirm that the application's dependencies and Prisma version support this Node.js major release.

Install:

```bash
nvm install 22
```

Activate:

```bash
nvm use 22
```

Set the installed version as default:

```bash
nvm alias default "$(node -v)"
```

Verify Node.js:

```bash
node -v
```

Expected:

```text
v22.x.x
```

Verify npm:

```bash
npm -v
```

Verify installation path:

```bash
command -v node
```

Expected path begins with:

```text
/home/deploy/.nvm/
```

Check installed Node.js versions:

```bash
nvm list
```

### ✅ CHECKPOINT

Node.js and npm are installed under the deploy user.

---

# Step 23 — Install PM2

🟢 DEPLOY — VPS Deploy

Install PM2 globally:

```bash
npm install -g pm2
```

Verify:

```bash
pm2 -v
```

Check process list:

```bash
pm2 status
```

The initial process list should be empty.

Do not run:

```text
sudo npm install -g pm2
```

## 23.1 Verify a new Termius login

📱 TERMIUS

Open a separate fresh connection to:

```text
VPS Deploy
```

Run:

```bash
node -v
```

```bash
npm -v
```

```bash
pm2 -v
```

If all commands work, close only the test session:

```bash
exit
```

Return to your main VPS Deploy session.

### ✅ CHECKPOINT

Node.js, npm and PM2 remain available after reconnecting through Termius.

---

# Step 24 — Configure GitHub deployment keys

🟢 DEPLOY — VPS Deploy

You will now create a separate SSH key on the VPS.

This key allows the VPS to pull your application from GitHub.

It is different from the Termius VPS Production key.

## 24.1 Generate a GitHub key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_api -C "production-read-only"
```

For unattended read-only repository access, press Enter twice when prompted for a passphrase.

Do not overwrite an existing key.

## 24.2 Display the public key

```bash
cat ~/.ssh/github_api.pub
```

Select and copy the entire public key from the Termius terminal.

The output should begin with:

```text
ssh-ed25519
```

Do not copy the contents of the private key.

## 24.3 Add the public key to GitHub

🌐 GITHUB DASHBOARD

Open:

```text
GitHub
→ Your Repository
→ Settings
→ Deploy keys
→ Add deploy key
```

Enter:

```text
Title: Production VPS

Key: Paste the public key copied from Termius
```

Leave the following unchecked:

```text
Allow write access
```

Click:

```text
Add key
```

If your organization disables deploy keys, obtain an approved read-only repository credential.

## 24.4 Configure GitHub SSH settings

🟢 DEPLOY — VPS Deploy

Open:

```bash
nano ~/.ssh/config
```

📝 FILE

Add:

```text
Host github-api
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_api
    IdentitiesOnly yes
```

Save and exit.

Set permissions:

```bash
chmod 700 ~/.ssh
```

```bash
chmod 600 ~/.ssh/config
```

```bash
chmod 600 ~/.ssh/github_api
```

```bash
chmod 644 ~/.ssh/github_api.pub
```

### ✅ CHECKPOINT

GitHub has the VPS deployment public key.

---

# Step 25 — Verify GitHub access

🟢 DEPLOY — VPS Deploy

Run:

```bash
git ls-remote --exit-code github-api:REPO_SLUG.git refs/heads/DEPLOY_BRANCH
```

On the first connection, GitHub will present an SSH fingerprint.

Compare it with GitHub's official published fingerprints:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

Accept only if the fingerprint matches.

Expected:

```text
COMMIT_HASH    refs/heads/DEPLOY_BRANCH
```

If GitHub reports permission denied, stop and check the deployment key configuration.

### ✅ CHECKPOINT

Your VPS can securely access the intended GitHub repository and branch.

---

# PHASE 4 — DATABASE AND REDIS

---

# Step 26 — Choose MongoDB hosting

Choose one database hosting option.

| Feature | MongoDB Atlas | Self-hosted MongoDB |
|---|---|---|
| Installation | Managed | Manual |
| Maintenance | Managed | Your responsibility |
| VPS resources | Separate | Uses VPS resources |
| Backups | Depends on cluster tier | Configure manually |
| Replica set | Managed | Configure manually |
| Infrastructure failover | Depends on deployment | Single VPS provides no failover |

## Option A — MongoDB Atlas

Follow:

```text
Step 27
↓
Step 33
```

Skip Steps 28–32.

## Option B — Self-hosted MongoDB

Follow:

```text
Step 28
↓
Step 29
↓
Step 30
↓
Step 31
↓
Step 32
↓
Step 33
```

Skip Step 27.

> Do not configure both database options unless your application specifically requires multiple databases.

---

# Step 27 — Configure MongoDB Atlas

⚠️ ONLY FOR MONGODB ATLAS USERS

If you are hosting MongoDB on your VPS, skip directly to Step 28.

<details>
<summary>Click to expand MongoDB Atlas configuration</summary>

🌐 MONGODB ATLAS DASHBOARD

Open:

https://cloud.mongodb.com/

## 27.1 Create a cluster

Create a project.

Create a cluster supporting database transactions.

Choose a region close to your VPS.

## 27.2 Create an application user

Navigate to:

```text
Security
→ Database Access
→ Add New Database User
```

Configure:

```text
Username: appUser

Password: Generate a unique secure password
```

Grant:

```text
readWrite on my_database
```

Avoid granting administrative privileges to your application.

## 27.3 Configure network access

Navigate to:

```text
Security
→ Network Access
→ Add IP Address
```

Add your VPS outbound public IPv4.

For a VPS with direct public IPv4, this will generally be:

```text
VPS_IPV4/32
```

Verify the actual outbound address if your provider uses NAT.

Do not allow all internet addresses:

```text
0.0.0.0/0
```

## 27.4 Obtain the connection string

Navigate to:

```text
Cluster
→ Connect
→ Drivers
→ Node.js
```

Copy your connection string.

Example format:

```text
mongodb+srv://appUser:PASSWORD@YOUR_CLUSTER_HOST/my_database?retryWrites=true&w=majority
```

Preserve the actual hostname and connection options supplied by Atlas.

Encode special characters in the username and password correctly.

A randomly generated hexadecimal password avoids URL encoding complications.

Save the completed URI securely.

## 27.5 Configure backups

Enable backups on a supported tier.

Configure backup frequency and retention.

Confirm that you can restore to a separate test cluster.

### ✅ CHECKPOINT

- [ ] Atlas cluster is running.
- [ ] Database user exists.
- [ ] VPS outbound IP is authorized.
- [ ] Connection string is securely saved.
- [ ] Backup strategy is configured.

Continue directly to Step 33.

</details>

---

# Step 28 — Install self-hosted MongoDB

⚠️ ONLY FOR SELF-HOSTED MONGODB

🟢 DEPLOY — VPS Deploy

This guide uses MongoDB Community Edition 8.0.

Prisma requires replica set support for operations involving transactions.

You will configure a single-member replica set.

## 28.1 Verify CPU compatibility

```bash
dpkg --print-architecture
```

Expected:

```text
amd64
```

Check CPU features:

```bash
lscpu | grep -E 'Architecture|avx'
```

For x86_64, confirm AVX support.

If the VPS CPU does not support AVX, use a compatible VPS or MongoDB Atlas.

## 28.2 Download the MongoDB signing key

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc -o ~/mongo-8.asc
```

Inspect the key:

```bash
gpg --show-keys --fingerprint ~/mongo-8.asc
```

Expected MongoDB 8.0 release signing fingerprint at preparation time:

```text
4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05
```

Verify against the official MongoDB documentation.

Stop if the fingerprint unexpectedly differs.

## 28.3 Install the signing key

```bash
gpg --dearmor < ~/mongo-8.asc | sudo tee /usr/share/keyrings/mongodb-server-8.0.gpg >/dev/null
```

```bash
sudo chmod 644 /usr/share/keyrings/mongodb-server-8.0.gpg
```

## 28.4 Add MongoDB repository

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Update packages:

```bash
sudo apt update
```

## 28.5 Install MongoDB

```bash
sudo apt install -y mongodb-org
```

Verify:

```bash
mongod --version
```

```bash
mongosh --version
```

Verify backup tools:

```bash
mongodump --version
```

```bash
mongorestore --version
```

Stop MongoDB before configuration:

```bash
sudo systemctl stop mongod
```

### ✅ CHECKPOINT

MongoDB and database tools are installed.

---

# Step 29 — Configure MongoDB security

🟢 DEPLOY — VPS Deploy

## 29.1 Back up MongoDB configuration

```bash
sudo cp -an /etc/mongod.conf /etc/mongod.conf.original
```

## 29.2 Generate a replica set keyfile

```bash
sudo sh -c 'set -Ce; umask 077; openssl rand -base64 756 > /etc/mongodb-keyfile'
```

Set ownership:

```bash
sudo chown mongodb:mongodb /etc/mongodb-keyfile
```

Restrict permissions:

```bash
sudo chmod 400 /etc/mongodb-keyfile
```

Verify:

```bash
sudo ls -l /etc/mongodb-keyfile
```

Expected:

```text
-r-------- mongodb mongodb
```

Never regenerate an existing replica set keyfile without a planned key rotation procedure.

## 29.3 Configure MongoDB

Open:

```bash
sudo nano /etc/mongod.conf
```

Find the existing `net` section.

📝 FILE

Configure:

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
```

Find or add the security section:

```yaml
security:
  authorization: enabled
  keyFile: /etc/mongodb-keyfile
```

Find or add the replication section:

```yaml
replication:
  replSetName: rs0
```

Important:

- Preserve existing storage configuration.
- Preserve existing logging configuration.
- Do not duplicate top-level YAML keys.
- Uncomment existing sections where necessary.
- Use spaces instead of tabs.
- Never configure `bindIp: 0.0.0.0`.

Save and exit.

## 29.4 Start MongoDB

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now mongod
```

Verify:

```bash
sudo systemctl is-active mongod
```

Expected:

```text
active
```

Verify listening address:

```bash
sudo ss -ltnp | grep 27017
```

Expected:

```text
127.0.0.1:27017
```

If MongoDB fails, inspect:

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

```bash
sudo tail -100 /var/log/mongodb/mongod.log
```

### ✅ CHECKPOINT

MongoDB is running with authentication enabled and listening only on localhost.

---

# Step 30 — Configure MongoDB replica set

🟢 DEPLOY — VPS Deploy

Open MongoDB shell:

```bash
mongosh --host 127.0.0.1
```

Your Termius terminal is now inside MongoDB shell.

The prompt will change.

🍃 MONGOSH

Run this command exactly once on the new installation:

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    {
      _id: 0,
      host: "localhost:27017"
    }
  ]
})
```

Expected result includes:

```text
ok: 1
```

Wait approximately 10 seconds.

Check primary status:

```javascript
db.hello().isWritablePrimary
```

Expected:

```text
true
```

If it returns false, wait several seconds and repeat only the primary status command.

Do not run `rs.initiate()` again.

Keep MongoDB shell open.

### ✅ CHECKPOINT

The MongoDB replica set has been initialized and is writable.

---

# Step 31 — Create MongoDB users

🍃 MONGOSH

Prepare three different secure passwords using your password manager.

Recommended format:

```text
64 random hexadecimal characters per password
```

| Username | Purpose |
|---|---|
| siteAdmin | Database administration |
| appUser | Application access |
| backupUser | Read-only backups |

Do not paste the passwords directly into JavaScript commands.

Use the interactive password prompts shown below.

## 31.1 Create the administrator

```javascript
use admin
```

```javascript
db.createUser({
  user: "siteAdmin",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "root",
      db: "admin"
    }
  ]
})
```

Enter the administrator password when requested.

Authenticate:

```javascript
db.auth("siteAdmin", passwordPrompt())
```

Enter the administrator password again.

Verify:

```javascript
rs.status()
```

Expected replica state:

```text
PRIMARY
```

## 31.2 Create the application user

```javascript
use my_database
```

```javascript
db.createUser({
  user: "appUser",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "readWrite",
      db: "my_database"
    }
  ]
})
```

Enter the application user's password.

## 31.3 Create the backup user

```javascript
db.createUser({
  user: "backupUser",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "read",
      db: "my_database"
    }
  ]
})
```

Enter the backup user's password.

## 31.4 Verify users

```javascript
db.getUsers()
```

Expected users include:

```text
appUser
backupUser
```

Exit MongoDB shell:

```javascript
exit
```

You should now return to the normal Termius Linux terminal.

### ✅ CHECKPOINT

- [ ] Database administrator is created.
- [ ] Application user is created.
- [ ] Backup user is created.
- [ ] All passwords are securely stored.

---

# Step 32 — Verify MongoDB connectivity

🟢 DEPLOY — VPS Deploy

Run an authenticated connection test:

```bash
mongosh 'mongodb://127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0' -u appUser --eval 'db.getCollectionNames()' -p
```

Enter the application user's password.

Expected output for an empty database:

```text
[]
```

A list of collections is also valid if collections already exist as expected.

## 32.1 Prepare the database URL

The production database connection string will follow this format:

```text
mongodb://appUser:YOUR_APP_PASSWORD@127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0
```

Replace `YOUR_APP_PASSWORD` with the actual application password.

Save the completed URL in your password manager.

Never use the administrator password in your application.

### ✅ CHECKPOINT

- [ ] MongoDB authentication works.
- [ ] Application database URL is prepared.
- [ ] Replica set is operational.
- [ ] MongoDB is not publicly exposed.

---

# Step 33 — Install and configure Redis

⚠️ OPTIONAL

Complete this step if your application uses:

- Redis
- BullMQ
- Background jobs
- Redis-based caching
- Redis-based session storage

Otherwise, continue directly to Step 34.

<details>
<summary>Click to expand Redis installation</summary>

🟢 DEPLOY — VPS Deploy

Install Redis:

```bash
sudo apt install -y redis-server
```

Back up configuration:

```bash
sudo cp -an /etc/redis/redis.conf /etc/redis/redis.conf.original
```

Edit:

```bash
sudo nano /etc/redis/redis.conf
```

Find the existing directives and update them.

📝 FILE

```text
bind 127.0.0.1
protected-mode yes
supervised systemd
```

For BullMQ, configure persistence and memory policy:

```text
appendonly yes
appendfsync everysec
maxmemory-policy noeviction
```

Do not unnecessarily duplicate existing configuration directives.

Save and exit.

Enable Redis:

```bash
sudo systemctl enable redis-server
```

Restart:

```bash
sudo systemctl restart redis-server
```

Check service status:

```bash
sudo systemctl is-active redis-server
```

Expected:

```text
active
```

Test connectivity:

```bash
redis-cli ping
```

Expected:

```text
PONG
```

Verify memory policy:

```bash
redis-cli CONFIG GET maxmemory-policy
```

Expected for BullMQ:

```text
noeviction
```

Verify listening address:

```bash
sudo ss -ltnp | grep 6379
```

Expected:

```text
127.0.0.1:6379
```

This configuration assumes a dedicated VPS with trusted local users.

For shared servers, configure Redis ACL credentials and update all application clients.

Monitor Redis memory and disk usage.

Append-only persistence can still lose recent writes during a failure.

### ✅ CHECKPOINT

- [ ] Redis is active.
- [ ] Redis returns PONG.
- [ ] Redis listens only on localhost.
- [ ] BullMQ memory policy is configured.
- [ ] Persistence is configured where required.

</details>

---

# PHASE 5 — APPLICATION DEPLOYMENT

---

# Step 34 — Create the application directory structure

🟢 DEPLOY — VPS Deploy

Return to your home directory:

```bash
cd ~
```

Create the main directory:

```bash
install -d -m 700 ~/app
```

Create the releases directory:

```bash
install -d -m 700 ~/app/releases
```

Create the shared configuration directory:

```bash
install -d -m 700 ~/app/shared
```

Verify:

```bash
ls -la ~/app
```

Your deployment directory will eventually look like:

```text
/home/deploy/app/
│
├── source/
│   └── GitHub repository
│
├── releases/
│   ├── 20260101T120000Z-abc1234567/
│   └── 20260102T120000Z-def1234567/
│
├── shared/
│   ├── .env
│   └── dump.yml
│
├── prepare
├── install-dependencies
├── build
├── activate
├── backup
├── candidate
├── live
└── previous
```

## Why this structure is used

| Directory or file | Purpose |
|---|---|
| source | Stores the GitHub repository |
| releases | Stores separate application builds |
| shared | Stores persistent configuration |
| prepare | Creates a new release |
| install-dependencies | Installs locked dependencies |
| build | Builds the application |
| activate | Starts a selected release |
| candidate | Identifies the release being prepared |
| live | Identifies the current working release |
| previous | Identifies the rollback release |

Persistent uploads must be stored outside release directories.

### ✅ CHECKPOINT

The application directory structure exists.

---

# Step 35 — Clone the GitHub repository

🟢 DEPLOY — VPS Deploy

Clone your repository:

```bash
git clone --branch DEPLOY_BRANCH --single-branch github-api:REPO_SLUG.git ~/app/source
```

Enter the repository:

```bash
cd ~/app/source
```

Verify location:

```bash
pwd
```

Expected:

```text
/home/deploy/app/source
```

Check branch:

```bash
git branch --show-current
```

Check Git status:

```bash
git status
```

Check latest commit:

```bash
git log -1 --oneline
```

List files:

```bash
ls -la
```

### ✅ CHECKPOINT

The correct repository and branch have been cloned successfully.

---

# Step 36 — Inspect application requirements

🟢 DEPLOY — VPS Deploy

```bash
cd ~/app/source
```

Inspect package.json:

```bash
cat package.json
```

Check:

- Build command
- Production entry point
- Node.js version requirements
- Prisma dependencies
- Installation scripts
- Post-installation scripts
- Background worker entry points

Check lockfiles:

```bash
ls -1 package-lock.json pnpm-lock.yaml yarn.lock 2>/dev/null
```

Check Prisma directory:

```bash
ls -la prisma
```

Inspect schema:

```bash
cat prisma/schema.prisma
```

Check available environment files:

```bash
ls -la .env*
```

A missing file message is acceptable if no example file exists.

If `.env.example` exists:

```bash
cat .env.example
```

Check whether production secrets are tracked:

```bash
git ls-files '.env' '.env.production' '.env.local'
```

Expected:

```text
No output
```

Verify `.env` is ignored:

```bash
git check-ignore .env
```

Expected:

```text
.env
```

If credentials have been committed, rotate them and correct the repository before continuing.

Review all dependency installation and build scripts for automatic database changes.

### ✅ CHECKPOINT

You understand the application's production requirements.

---

# Step 37 — Configure production environment variables

🟢 DEPLOY — VPS Deploy

## 37.1 Create a protected environment file

```bash
umask 077
```

```bash
touch ~/app/shared/.env
```

```bash
chmod 600 ~/app/shared/.env
```

## 37.2 Generate secure application secrets

Prefer a password manager.

Alternatively, generate a secure secret inside Termius:

```bash
openssl rand -hex 64
```

Copy the generated value into your password manager.

Generate another independent secret:

```bash
openssl rand -hex 64
```

Never reuse database passwords as JWT secrets.

Avoid storing generated secrets in Termius Snippets or shared session logs.

## 37.3 Edit the environment file

```bash
nano ~/app/shared/.env
```

📝 FILE

Example configuration:

```env
NODE_ENV=production
PORT=5000
HOST=127.0.0.1

DATABASE_URL="mongodb://appUser:CHANGE_ME@127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0"

JWT_SECRET="CHANGE_ME"
JWT_REFRESH_SECRET="CHANGE_ME"

REDIS_HOST=127.0.0.1
REDIS_PORT=6379

API_URL="https://API_HOSTNAME"
```

Replace every `CHANGE_ME` value.

For MongoDB Atlas, replace the entire `DATABASE_URL` with the completed Atlas URI from Step 27.

For projects without Redis, remove unnecessary Redis settings.

Use the exact variable names required by your project.

Add any required application-specific settings:

```text
Frontend URL
CORS origins
Email credentials
Cloud storage credentials
Payment credentials
OAuth credentials
Webhook signing secrets
```

Use simple `KEY=value` formatting compatible with Node.js and Prisma.

Save and exit.

## 37.4 Verify permissions

```bash
stat -c '%a %U' ~/app/shared/.env
```

Expected:

```text
600 deploy
```

## 37.5 Check for unfinished placeholders

```bash
if grep -qE 'CHANGE_ME|YOUR_APP_PASSWORD|YOUR_CLUSTER_HOST' ~/app/shared/.env; then
  echo "ERROR: Replace all remaining placeholders"
else
  echo "No known placeholders found"
fi
```

## 37.6 Verify Node.js can load the file

```bash
node --env-file="$HOME/app/shared/.env" -e '
if (!process.env.DATABASE_URL) {
  throw new Error("DATABASE_URL is missing");
}
if (process.env.NODE_ENV !== "production") {
  throw new Error("NODE_ENV must be production");
}
if (process.env.PORT !== "5000") {
  throw new Error("Unexpected application port");
}
console.log("Basic environment validation passed");
'
```

Expected:

```text
Basic environment validation passed
```

This check verifies basic configuration only.

Confirm that every application-specific required variable is present.

### ✅ CHECKPOINT

- [ ] Production configuration is complete.
- [ ] No example passwords remain.
- [ ] Database connection string is correct.
- [ ] Environment file permissions are restricted.
- [ ] Recovery copy is stored securely.

---

# Step 38 — Prepare the first application release

🟢 DEPLOY — VPS Deploy

This step creates a reusable deployment script.

Future deployments will use this script to prepare new releases without modifying the currently running application.

## 38.1 Create the preparation script

Copy the entire block into Termius.

```bash
cat > ~/app/prepare <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

cd "$HOME/app/source"

git fetch origin DEPLOY_BRANCH

sha=$(git rev-parse FETCH_HEAD)

dir="$HOME/app/releases/$(date -u +%Y%m%dT%H%M%SZ)-${sha:0:10}"

git worktree add --detach "$dir" "$sha"

cd "$dir"

if [[ -e .env || -L .env ]]; then
  echo "ERROR: Unexpected .env file found"
  exit 1
fi

ln -s "$HOME/app/shared/.env" .env

printf '%s\n' "$dir" > "$HOME/app/candidate"

echo "Release directory:"
pwd

echo "Release commit:"
git log -1 --oneline
EOF
```

Make executable:

```bash
chmod 700 ~/app/prepare
```

Validate the script:

```bash
bash -n ~/app/prepare
```

Expected:

```text
No output
```

## 38.2 Prepare the first release

```bash
~/app/prepare
```

Verify the displayed Git commit against the intended GitHub commit.

Stop if it differs.

Enter the new release:

```bash
cd "$(cat ~/app/candidate)"
```

Verify:

```bash
pwd
```

Expected path format:

```text
/home/deploy/app/releases/TIMESTAMP-COMMIT
```

Verify environment file link:

```bash
ls -l .env
```

Expected target:

```text
/home/deploy/app/shared/.env
```

### ✅ CHECKPOINT

The first release directory exists and contains the intended application code.

---

# Step 39 — Install project dependencies

🟢 DEPLOY — VPS Deploy

This helper automatically selects npm, pnpm or Yarn based on the committed lockfile.

For pnpm and Yarn, ensure the repository specifies the intended package manager version.

This guide assumes conventional `node_modules` installations.

## 39.1 Create the dependency installation script

```bash
cat > ~/app/install-dependencies <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

cd "$(cat "$HOME/app/candidate")"

[[ "$PWD" == "$HOME/app/releases/"* ]]

test -r .env

files=()

for f in package-lock.json pnpm-lock.yaml yarn.lock; do
  if [[ -f "$f" ]]; then
    files+=("$f")
  fi
done

if [[ ${#files[@]} != 1 ]]; then
  echo "ERROR: Expected exactly one supported lockfile"
  exit 1
fi

case "${files[0]}" in

  package-lock.json)
    echo "Installing npm dependencies"
    npm ci --include=dev
    ;;

  pnpm-lock.yaml)
    echo "Installing pnpm dependencies"

    node -e 'if (!require("./package.json").packageManager) process.exit(1)'

    corepack enable

    pnpm install --frozen-lockfile
    ;;

  yarn.lock)
    echo "Installing Yarn dependencies"

    node -e 'if (!require("./package.json").packageManager) process.exit(1)'

    corepack enable

    case "$(yarn --version)" in
      1.*)
        yarn install --frozen-lockfile
        ;;
      *)
        yarn install --immutable
        ;;
    esac
    ;;

esac

echo "DEPENDENCIES INSTALLED SUCCESSFULLY"
EOF
```

Make executable:

```bash
chmod 700 ~/app/install-dependencies
```

Validate:

```bash
bash -n ~/app/install-dependencies
```

## 39.2 Install dependencies

```bash
~/app/install-dependencies
```

Wait for installation to finish.

Expected final output:

```text
DEPENDENCIES INSTALLED SUCCESSFULLY
```

Do not omit development dependencies before building.

TypeScript and Prisma CLI are commonly installed as development dependencies.

If Corepack is missing for a pnpm or Yarn project, install a Corepack release compatible with your Node.js version before retrying.

### ✅ CHECKPOINT

All required dependencies are installed successfully.

---

# Step 40 — Configure Prisma

🟢 DEPLOY — VPS Deploy

Enter the prepared release:

```bash
cd "$(cat ~/app/candidate)"
```

## 40.1 Verify Prisma installation

```bash
./node_modules/.bin/prisma -v
```

Verify the installed versions match the project's expected versions.

## 40.2 Validate Prisma schema

```bash
./node_modules/.bin/prisma validate
```

Expected output indicates that the Prisma schema is valid.

## 40.3 Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

Expected output indicates successful Prisma Client generation.

## 40.4 Verify the database destination

```bash
node --env-file=.env -e '
const url = new URL(process.env.DATABASE_URL);
console.log("Database host:", url.hostname);
console.log("Database name:", url.pathname);
'
```

Expected for local MongoDB:

```text
Database host: 127.0.0.1
Database name: /my_database
```

For Atlas, expect the correct cluster hostname.

Confirm the Prisma configuration actually uses this DATABASE_URL without a separate override.

> [!CAUTION]
> Continue only if this is your intended new application database.
>
> If the database already contains important production data, stop and prepare a reviewed database change plan.

## 40.5 Initialize the new database

```bash
./node_modules/.bin/prisma db push
```

Review proposed changes.

Expected result indicates that the database is synchronized with your Prisma schema.

Do not accept unexpected data-loss warnings.

## Important MongoDB Prisma rules

Do not use relational migration commands for MongoDB:

```text
prisma migrate dev
prisma migrate deploy
prisma migrate reset
```

Do not automatically use:

```text
--accept-data-loss
--force-reset
```

Future database changes require a verified backup, compatibility review and planned data migration where necessary.

### ✅ CHECKPOINT

- [ ] Prisma schema is valid.
- [ ] Prisma Client is generated.
- [ ] Database connection works.
- [ ] Initial database synchronization succeeded.

---

# Step 41 — Build the application

🟢 DEPLOY — VPS Deploy

## 41.1 Create a reusable build script

```bash
cat > ~/app/build <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

cd "$(cat "$HOME/app/candidate")"

[[ "$PWD" == "$HOME/app/releases/"* ]]

test -r .env
test -x ./node_modules/.bin/prisma

echo "Validating Prisma schema"

./node_modules/.bin/prisma validate

echo "Generating Prisma Client"

./node_modules/.bin/prisma generate

echo "Building application"

if [[ -f package-lock.json ]]; then

  npm run build

elif [[ -f pnpm-lock.yaml ]]; then

  pnpm run build

elif [[ -f yarn.lock ]]; then

  yarn build

else

  echo "ERROR: No supported lockfile found"
  exit 1

fi

test -s ENTRY_FILE

node --check ENTRY_FILE

echo "BUILD SUCCESSFUL"
EOF
```

Make executable:

```bash
chmod 700 ~/app/build
```

Validate:

```bash
bash -n ~/app/build
```

## 41.2 Build the application

```bash
~/app/build
```

Expected final output:

```text
BUILD SUCCESSFUL
```

## 41.3 Verify compiled files

```bash
cd "$(cat ~/app/candidate)"
```

```bash
ls -lh ENTRY_FILE
```

If your entry file is missing, inspect the build output:

```bash
find dist -type f -name "*.js" | head -30
```

Correct the entry path if necessary.

Do not proceed with a failed build.

### ✅ CHECKPOINT

- [ ] TypeScript compilation succeeded.
- [ ] Prisma Client generation succeeded.
- [ ] Production entry file exists.
- [ ] JavaScript syntax validation succeeded.

---

# Step 42 — Start the application with PM2

🟢 DEPLOY — VPS Deploy

## 42.1 Create the application activation script

```bash
cat > ~/app/activate <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

dir=$(realpath -e "${1:?Specify a release directory}")

[[ "$dir" == "$HOME/app/releases/"* ]]

cd "$dir"

test -s ENTRY_FILE
test -r .env

node --check ENTRY_FILE

if pm2 describe my-api >/dev/null 2>&1; then
  pm2 delete my-api
fi

pm2 start "$dir/ENTRY_FILE" \
  --name my-api \
  --cwd "$dir" \
  --node-args="--env-file=$HOME/app/shared/.env" \
  --time \
  --restart-delay 3000

echo "APPLICATION START REQUESTED"
EOF
```

Make executable:

```bash
chmod 700 ~/app/activate
```

Validate:

```bash
bash -n ~/app/activate
```

## 42.2 Start the prepared release

```bash
~/app/activate "$(cat ~/app/candidate)"
```

Wait approximately 10 seconds.

Check PM2:

```bash
pm2 status
```

Expected:

```text
my-api    online
```

### ✅ CHECKPOINT

PM2 has started your application.

Continue to Step 43 to verify that it actually works.

---

# Step 43 — Verify the application

🟢 DEPLOY — VPS Deploy

## 43.1 Check application logs

```bash
pm2 logs my-api --lines 100 --nostream
```

Check for:

- Missing environment variables
- Database connection errors
- Redis connection errors
- Port conflicts
- Application exceptions
- Repeated restarts

## 43.2 Check the application port

```bash
sudo ss -ltnp | grep ':5000 '
```

Expected:

```text
127.0.0.1:5000
```

If the application listens on `0.0.0.0:5000` or `[::]:5000`, correct the Express listener before proceeding.

## 43.3 Test the health endpoint

```bash
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

Example response:

```json
{
  "success": true,
  "message": "API is running"
}
```

## 43.4 Verify process stability

Wait approximately 15 seconds.

```bash
pm2 status
```

Confirm:

- Status remains online.
- Restart count remains stable.
- Memory usage is reasonable.

## 43.5 Record the working release

Only after successful verification:

```bash
cp ~/app/candidate ~/app/live
```

Verify:

```bash
cat ~/app/live
```

### ✅ CHECKPOINT

Your backend is running successfully inside the VPS.

It is not yet publicly exposed through Nginx.

---

# Step 44 — Configure BullMQ background workers

⚠️ OPTIONAL

Skip to Step 45 if your application does not run independent background workers.

<details>
<summary>Click to expand BullMQ worker deployment</summary>

🟢 DEPLOY — VPS Deploy

Verify Redis:

```bash
redis-cli ping
```

Expected:

```text
PONG
```

Set the application directory:

```bash
dir=$(cat ~/app/live)
```

Set the actual compiled worker entry path.

Example:

```bash
worker=dist/workers/reminder.worker.js
```

Verify:

```bash
ls -lh "$dir/$worker"
```

Do not continue if the worker file does not exist.

Start the worker:

```bash
pm2 start "$dir/$worker" \
  --name my-api-worker \
  --cwd "$dir" \
  --node-args="--env-file=$HOME/app/shared/.env" \
  --time \
  --restart-delay 3000
```

Check PM2:

```bash
pm2 status
```

Expected:

```text
my-api           online
my-api-worker    online
```

Check worker logs:

```bash
pm2 logs my-api-worker --lines 50 --nostream
```

Verify:

- Redis connectivity
- Correct queue name
- Correct queue prefix
- Successful test job execution
- Stable restart count

For additional workers, use unique PM2 names and their actual compiled entry files.

Implement graceful shutdown and safe retries in your worker code.

### ✅ CHECKPOINT

The background worker is running and successfully processing jobs.

</details>

---

# Step 45 — Configure PM2 automatic startup

🟢 DEPLOY — VPS Deploy

This step ensures your application returns automatically after a VPS reboot.

## 45.1 Generate startup configuration

```bash
pm2 startup systemd
```

PM2 will print a generated command beginning with something similar to:

```text
sudo env PATH=...
```

The generated command includes your actual Node.js installation path.

## 45.2 Copy the generated command inside Termius

Select the entire generated sudo command from the Termius terminal.

Verify it contains:

```text
-u deploy --hp /home/deploy
```

Copy it.

Paste it back into the same Termius terminal.

Execute it.

Do not use a Node.js path copied from another server or tutorial.

## 45.3 Save running processes

```bash
pm2 save
```

## 45.4 Verify the startup service

```bash
sudo systemctl is-enabled pm2-deploy
```

Expected:

```text
enabled
```

Verify the saved process list:

```bash
ls -lh ~/.pm2/dump.pm2
```

### ✅ CHECKPOINT

PM2 is configured to restore application processes after reboot.

---

# Step 46 — Configure PM2 log rotation

🟢 DEPLOY — VPS Deploy

Install the PM2 log rotation module:

```bash
pm2 install pm2-logrotate
```

Set maximum log size:

```bash
pm2 set pm2-logrotate:max_size 10M
```

Keep seven rotated files:

```bash
pm2 set pm2-logrotate:retain 7
```

Enable compression:

```bash
pm2 set pm2-logrotate:compress true
```

Set daily rotation:

```bash
pm2 set pm2-logrotate:rotateInterval '0 0 * * *'
```

Verify:

```bash
pm2 status
```

Save:

```bash
pm2 save
```

Check log directory size:

```bash
du -sh ~/.pm2/logs
```

Avoid logging passwords, access tokens, payment information or sensitive user data.

### ✅ CHECKPOINT

PM2 log rotation is installed and running.

---

# PHASE 6 — DOMAIN, NGINX AND HTTPS

---

# Step 47 — Install Nginx

🟢 DEPLOY — VPS Deploy

Update package information:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install -y nginx
```

Enable and start:

```bash
sudo systemctl enable --now nginx
```

Check status:

```bash
sudo systemctl is-active nginx
```

Expected:

```text
active
```

Verify version:

```bash
nginx -v
```

Validate configuration:

```bash
sudo nginx -t
```

Expected:

```text
syntax is ok
test is successful
```

### ✅ CHECKPOINT

Nginx is installed and running.

---

# Step 48 — Verify DNS propagation

🟢 DEPLOY — VPS Deploy

Check DNS using Cloudflare's public resolver:

```bash
dig +short A API_HOSTNAME @1.1.1.1
```

Check DNS using Google's public resolver:

```bash
dig +short A API_HOSTNAME @8.8.8.8
```

Both should return:

```text
VPS_IPV4
```

Check IPv6 records:

```bash
dig +short AAAA API_HOSTNAME
```

For this IPv4-only setup, no result is expected.

If the result contains a wrong IP address:

1. Open the DNS provider dashboard.
2. Verify your A record.
3. Check for conflicting records.
4. Verify Cloudflare DNS-only mode.
5. Wait for DNS propagation.
6. Repeat the commands.

Do not proceed with SSL issuance while DNS is incorrect.

### ✅ CHECKPOINT

Your API hostname resolves to the correct VPS.

---

# Step 49 — Configure Nginx reverse proxy

🟢 DEPLOY — VPS Deploy

You will initially expose only your health endpoint over HTTP.

The remaining API routes will be enabled after HTTPS is working.

## 49.1 Create the Nginx configuration

```bash
sudo nano /etc/nginx/sites-available/my-api
```

📝 FILE

Paste the full configuration:

```nginx
map $http_upgrade $api_connection {
    default upgrade;
    '' close;
}

server {
    listen 80;

    server_name API_HOSTNAME;

    client_max_body_size 10m;

    location / {
        return 404;
    }

    location = /HEALTH_ROUTE {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $api_connection;

        proxy_connect_timeout 10s;
        proxy_send_timeout 90s;
        proxy_read_timeout 90s;
    }
}
```

Save and exit.

This configuration assumes Nginx is the single public reverse proxy.

It supports WebSocket upgrades.

Adjust upload limits and timeouts according to your application's requirements.

## 49.2 Enable the application site

```bash
sudo ln -s /etc/nginx/sites-available/my-api /etc/nginx/sites-enabled/my-api
```

## 49.3 Verify configuration

```bash
sudo nginx -t
```

Expected:

```text
syntax is ok
test is successful
```

Only after successful validation:

```bash
sudo systemctl reload nginx
```

Verify enabled sites:

```bash
ls -la /etc/nginx/sites-enabled/
```

### ✅ CHECKPOINT

Nginx has successfully loaded the application configuration.

---

# Step 50 — Test HTTP access

🟢 DEPLOY — VPS Deploy

Test Node.js directly:

```bash
curl -i http://127.0.0.1:5000/HEALTH_ROUTE
```

Test Nginx routing:

```bash
curl -i -H "Host: API_HOSTNAME" http://127.0.0.1/HEALTH_ROUTE
```

Test the public hostname from the VPS:

```bash
curl -i --max-time 15 http://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

The response should contain your application's health information.

🌍 BROWSER OR EXTERNAL MONITOR

Open:

```text
http://API_HOSTNAME/HEALTH_ROUTE
```

Verify the same response from outside the VPS.

A successful request originating from the VPS alone cannot verify all external firewall and routing rules.

If you have another independent server saved in Termius, you can also test the public URL from that server.

Do not submit credentials over HTTP.

### ✅ CHECKPOINT

- [ ] Direct Node.js endpoint works.
- [ ] Nginx routing works.
- [ ] External public HTTP endpoint works.
- [ ] Other application routes remain restricted until HTTPS is configured.

---

# Step 51 — Install SSL certificates

🟢 DEPLOY — VPS Deploy

## 51.1 Install Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
```

Verify:

```bash
certbot --version
```

## 51.2 Back up Nginx configuration

```bash
sudo cp -an /etc/nginx/sites-available/my-api /root/my-api.before-tls
```

## 51.3 Request the SSL certificate

```bash
sudo certbot --nginx -d API_HOSTNAME --email CERT_EMAIL --redirect
```

Review the Let's Encrypt terms.

Accept them when appropriate.

Choose your email communication preference if prompted.

Certbot will request the certificate and update Nginx.

Expected output indicates successful certificate installation.

## 51.4 Verify certificate

```bash
sudo certbot certificates
```

Check Nginx:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

## 51.5 Test HTTPS

```bash
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

HTTP/2 200 is also acceptable.

Test HTTP redirection:

```bash
curl -I http://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
301 Moved Permanently
```

HTTP 308 is also acceptable.

### ✅ CHECKPOINT

- [ ] SSL certificate is installed.
- [ ] HTTPS works.
- [ ] HTTP redirects to HTTPS.
- [ ] No certificate validation errors.

---

# Step 52 — Enable the complete HTTPS API

🟢 DEPLOY — VPS Deploy

Before exposing the entire API, confirm:

- Production authentication is enabled.
- Authorization rules are configured.
- Required CORS settings are correct.
- Secure cookies are configured if used.
- Development-only endpoints are disabled.
- Application secrets are correct.

Back up the working HTTPS configuration:

```bash
sudo cp -an /etc/nginx/sites-available/my-api /root/my-api.health-only
```

Open:

```bash
sudo nano /etc/nginx/sites-available/my-api
```

Find the following lines inside the server block containing the SSL certificate:

```nginx
location / {
    return 404;
}

location = /HEALTH_ROUTE {
```

Replace those lines with:

```nginx
location / {
```

Keep the existing proxy settings below this line.

Keep Certbot's SSL configuration, certificate paths, redirect rules and remaining braces unchanged.

The completed proxy location should resemble:

```nginx
location / {
    proxy_pass http://127.0.0.1:5000;

    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $api_connection;

    proxy_connect_timeout 10s;
    proxy_send_timeout 90s;
    proxy_read_timeout 90s;
}
```

Save and exit.

Validate:

```bash
sudo nginx -t
```

Only after successful validation:

```bash
sudo systemctl reload nginx
```

Test:

```bash
curl -i https://API_HOSTNAME/HEALTH_ROUTE
```

Test redirection:

```bash
curl -I http://API_HOSTNAME/HEALTH_ROUTE
```

Verify a separate API endpoint using your application.

Confirm protected endpoints reject unauthorized requests.

### ✅ CHECKPOINT

Your entire backend API is available securely through HTTPS.

---

# Step 53 — Verify automatic SSL renewal

🟢 DEPLOY — VPS Deploy

Enable the Certbot timer:

```bash
sudo systemctl enable --now certbot.timer
```

Verify:

```bash
systemctl list-timers certbot.timer
```

Test automatic renewal:

```bash
sudo certbot renew --dry-run
```

Expected output indicates successful simulated renewal.

Verify certificates:

```bash
sudo certbot certificates
```

Keep port 80 available for redirects and HTTP validation.

Configure an independent certificate expiry alert.

### ✅ CHECKPOINT

SSL automatic renewal is enabled and successfully tested.

---

# PHASE 7 — BACKUP AND PRODUCTION VERIFICATION

---

# Step 54 — Test application functionality

Before accepting real users, perform functional testing.

Use your application's normal frontend or intended client.

## 54.1 Authentication

- [ ] Create a test account if registration is supported.
- [ ] Log in.
- [ ] Verify access tokens.
- [ ] Verify token refresh.
- [ ] Verify unauthorized requests are rejected.
- [ ] Verify logout.

## 54.2 Database

- [ ] Create a harmless test record.
- [ ] Read the record.
- [ ] Update the record.
- [ ] Confirm changes are saved.

Keep this test record temporarily.

You will use it during the backup restoration test.

Record its collection name and identifier.

## 54.3 Additional features

Test applicable features:

- [ ] Email delivery
- [ ] Password reset
- [ ] File uploads
- [ ] Payment sandbox integration
- [ ] Webhooks
- [ ] Redis cache
- [ ] BullMQ jobs
- [ ] WebSockets
- [ ] CORS
- [ ] Secure cookies

Do not submit real financial transactions or real customer data during initial testing.

### ✅ CHECKPOINT

The API works beyond the basic health endpoint.

---

# Step 55 — Configure database backups

> [!IMPORTANT]
> Do not accept production data until your backup and recovery procedure has been tested.

## Option A — MongoDB Atlas

<details>
<summary>Click to expand Atlas backup configuration</summary>

🌐 MONGODB ATLAS DASHBOARD

Open the cluster Backup section.

Verify:

- [ ] Backups are enabled.
- [ ] A successful backup exists.
- [ ] Retention is configured.
- [ ] Backup frequency meets your recovery requirements.
- [ ] Restore permissions are available.

Create an on-demand snapshot if supported.

Continue to Step 56, Option A.

</details>

## Option B — Self-hosted MongoDB

<details>
<summary>Click to expand automatic local MongoDB backup configuration</summary>

🟢 DEPLOY — VPS Deploy

The following script backs up the `my_database` application database.

It does not include database users, uploaded files, Redis or production configuration.

For consistent backups involving related writes across collections, pause application writers and background workers during the backup or implement an appropriate consistent snapshot strategy.

## 55.1 Create backup directory

```bash
mkdir -p ~/backups
```

```bash
chmod 700 ~/backups
```

## 55.2 Create protected backup credentials

```bash
touch ~/app/shared/dump.yml
```

```bash
chmod 600 ~/app/shared/dump.yml
```

```bash
nano ~/app/shared/dump.yml
```

📝 FILE

```yaml
password: "CHANGE_ME"
```

Replace `CHANGE_ME` with the MongoDB `backupUser` password created in Step 31.

Save and exit.

## 55.3 Create backup script

```bash
cat > ~/app/backup <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

umask 077

BACKUP_DIR="$HOME/backups"

TIMESTAMP=$(date -u +%Y%m%dT%H%M%SZ)

ARCHIVE="$BACKUP_DIR/my_database-$TIMESTAMP.gz"

mkdir -p "$BACKUP_DIR"

mongodump \
  --config="$HOME/app/shared/dump.yml" \
  --host=127.0.0.1 \
  --port=27017 \
  --username=backupUser \
  --authenticationDatabase=my_database \
  --db=my_database \
  --gzip \
  --archive="$ARCHIVE.partial"

gzip -t "$ARCHIVE.partial"

mv "$ARCHIVE.partial" "$ARCHIVE"

echo "BACKUP COMPLETED SUCCESSFULLY"
echo "$ARCHIVE"
EOF
```

Make executable:

```bash
chmod 700 ~/app/backup
```

Validate:

```bash
bash -n ~/app/backup
```

## 55.4 Run the first manual backup

```bash
~/app/backup
```

Expected:

```text
BACKUP COMPLETED SUCCESSFULLY
```

Check backup files:

```bash
ls -lh ~/backups
```

Expected file format:

```text
my_database-20260101T120000Z.gz
```

## 55.5 Create automatic backup service

```bash
sudo nano /etc/systemd/system/api-backup.service
```

📝 FILE

```ini
[Unit]
Description=Application MongoDB Backup
After=mongod.service

[Service]
Type=oneshot
User=deploy
ExecStart=/home/deploy/app/backup
```

Save and exit.

## 55.6 Create automatic backup timer

```bash
sudo nano /etc/systemd/system/api-backup.timer
```

📝 FILE

```ini
[Unit]
Description=Daily Application MongoDB Backup

[Timer]
OnCalendar=*-*-* 02:15:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
```

Save and exit.

## 55.7 Enable the backup timer

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now api-backup.timer
```

Test the backup service:

```bash
sudo systemctl start api-backup.service
```

Check logs:

```bash
sudo journalctl -u api-backup.service -n 30 --no-pager
```

Verify timer:

```bash
systemctl list-timers api-backup.timer
```

Expected:

```text
A future scheduled execution time
```

The backup runs daily at 02:15 UTC.

Adjust the schedule to match your application's quiet period.

### ✅ CHECKPOINT

- [ ] Manual backup works.
- [ ] Automatic backup service works.
- [ ] Backup timer is enabled.
- [ ] Backup files exist.
- [ ] Backup credentials are protected.

</details>

---

# Step 56 — Test database restoration

A successful backup message does not guarantee successful restoration.

Always test recovery.

## Option A — MongoDB Atlas

<details>
<summary>Click to expand Atlas restoration instructions</summary>

🌐 MONGODB ATLAS DASHBOARD

1. Select the latest successful snapshot.
2. Choose the restore option.
3. Restore into a separate test cluster.
4. Wait for restoration.
5. Verify your known test record.
6. Verify collection counts and important indexes.
7. Record the restoration time.

Do not overwrite your production cluster during a test.

Verify potential additional charges before creating a test cluster.

</details>

## Option B — Self-hosted MongoDB

<details>
<summary>Click to expand MongoDB restoration test</summary>

🟢 DEPLOY — VPS Deploy

Prefer a separate recovery server when available.

For an initial rehearsal, restore into a new database on the same VPS.

Check free space:

```bash
df -h /
```

Select the latest completed archive:

```bash
archive=$(ls -1t "$HOME"/backups/my_database-*.gz | head -1)
```

Verify:

```bash
echo "$archive"
```

Create a unique restoration database name:

```bash
drill="restore_$(date -u +%Y%m%dT%H%M%SZ)"
```

Verify:

```bash
echo "$drill"
```

Expected:

```text
restore_YYYYMMDDTHHMMSSZ
```

The target database must begin with `restore_`.

Run the restoration in the same Termius session:

```bash
test -s "$archive" && mongorestore \
  --host 127.0.0.1 \
  --username siteAdmin \
  --authenticationDatabase admin \
  --gzip \
  --archive="$archive" \
  --nsInclude='my_database.*' \
  --nsFrom='my_database.*' \
  --nsTo="$drill.*" \
  --stopOnError
```

Enter the administrator password when prompted.

Expected:

```text
Documents restored successfully
0 documents failed to restore
```

Inspect restored collection counts and indexes:

```bash
mongosh "mongodb://127.0.0.1:27017/$drill?authSource=admin" \
  -u siteAdmin \
  --eval 'for (const c of db.getCollectionNames()) print(c, db.getCollection(c).countDocuments(), db.getCollection(c).getIndexes().length)' \
  -p
```

Open the restored database:

```bash
mongosh "mongodb://127.0.0.1:27017/$drill?authSource=admin" -u siteAdmin -p
```

🍃 MONGOSH

Verify database name:

```javascript
db.getName()
```

Verify your known test record from Step 54.

Example for a MongoDB ObjectId:

```javascript
db.getCollection("COLLECTION_NAME").findOne({
  _id: ObjectId("TEST_ID")
})
```

Replace `COLLECTION_NAME` and `TEST_ID`.

If your application uses string identifiers, use the appropriate string value instead of `ObjectId()`.

Exit:

```javascript
exit
```

Never use `--drop` against your production database during this rehearsal.

Remove the restoration database only after independently confirming the exact test database name.

### ✅ CHECKPOINT

- [ ] Database restoration succeeded.
- [ ] Zero documents failed to restore.
- [ ] Expected collections exist.
- [ ] Expected indexes exist.
- [ ] Known test record was recovered.

</details>

---

# Step 57 — Download backups using Termius SFTP

⚠️ Applicable to self-hosted MongoDB backups.

📱 TERMIUS

You do not need SCP commands, PowerShell or another file transfer application.

## 57.1 Open SFTP

Navigate to:

```text
Termius
→ SFTP
→ Select Host
→ VPS Deploy
```

Depending on your version, you may also access SFTP from the active SSH session's menu.

Confirm that the remote account is:

```text
deploy
```

## 57.2 Navigate to the backup folder

Remote directory:

```text
/home/deploy/backups
```

You should see files similar to:

```text
my_database-20260101T021500Z.gz
my_database-20260102T021500Z.gz
my_database-20260103T021500Z.gz
```

Do not download unfinished files ending with:

```text
.partial
```

## 57.3 Download the latest completed backup

Select the newest completed `.gz` file.

Choose:

```text
Download
```

or the equivalent file transfer action.

Select a protected, encrypted location on your device.

On desktop versions, you may be able to transfer files between local and remote panels.

On mobile versions, choose an available secure Files destination if supported.

If your Termius edition does not support local downloads, use a separate trusted SFTP backup destination or a managed encrypted backup service.

## 57.4 Verify the download

Confirm:

- [ ] Transfer completed.
- [ ] Correct filename.
- [ ] Downloaded file size matches the server copy.
- [ ] Backup is stored outside the VPS.
- [ ] Backup is protected against unauthorized access.

A second folder on the same VPS is not an off-server backup.

### ✅ CHECKPOINT

You have a completed backup stored outside your VPS.

---

# Step 58 — Configure off-server backups

> [!WARNING]
> The local backup timer created in Step 55 does not automatically transfer backups outside the VPS or delete old files.

Choose an appropriate remote backup service.

Examples:

- Encrypted object storage
- Separate backup VPS
- Managed database backups
- Provider-managed backups
- Encrypted remote backup repository

Configure the selected service's supported automatic backup client through your VPS Deploy Termius session where applicable.

Use a restricted backup credential.

Prefer an independent destination with versioning or protected retention.

## Recommended retention policy

| Frequency | Example retention |
|---|---|
| Daily | 7 days |
| Weekly | 4 weeks |
| Monthly | 3 months |

Adjust retention according to your recovery and legal requirements.

Verify a completed remote backup exists before deleting any local backup.

Test restoration from a remote backup on an independent host.

## Additional data to protect

- [ ] Production environment variables
- [ ] Database credentials
- [ ] MongoDB keyfile
- [ ] Persistent uploaded files
- [ ] Redis persistence files if required
- [ ] Nginx configuration
- [ ] Deployment scripts
- [ ] Provider recovery credentials
- [ ] Termius SSH key recovery information

Store sensitive configuration in encrypted storage separately from application source code.

### ✅ CHECKPOINT

- [ ] Automatic local or managed database backups work.
- [ ] A verified backup exists outside the VPS.
- [ ] Scheduled remote backups are configured.
- [ ] Backup retention is defined.
- [ ] Remote recovery has been tested.
- [ ] Old backups cannot fill the VPS disk unnoticed.

---

# Step 59 — Configure monitoring

🟢 DEPLOY — VPS Deploy

## 59.1 Check server resources

```bash
free -h
```

```bash
df -h
```

```bash
uptime
```

```bash
htop
```

Press `F10` or `q` to exit htop.

## 59.2 Monitor PM2

```bash
pm2 status
```

```bash
pm2 monit
```

Press Ctrl + C to exit PM2 monitoring.

## 59.3 Check failed services

```bash
systemctl --failed
```

## 59.4 Configure external uptime monitoring

🌐 MONITORING DASHBOARD

Use an external monitoring service capable of checking HTTPS endpoints.

Configure:

```text
Monitor Type: HTTPS

URL: https://API_HOSTNAME/HEALTH_ROUTE

Expected Status: 200

Check Interval: 1–5 minutes
```

Enable notifications for:

- Application downtime
- SSL certificate expiration
- Slow response time

Configure server monitoring for:

- CPU usage
- Memory usage
- Disk usage
- Repeated PM2 restarts
- Database availability
- Redis memory usage
- Background job failures
- Backup failures
- Age of the latest off-server backup

Test alert delivery.

A monitor running only on the same VPS cannot report a complete VPS outage reliably.

### ✅ CHECKPOINT

External monitoring and alert delivery are configured.

---

# Step 60 — Perform a full server reboot test

🟢 DEPLOY — VPS Deploy

This is one of the most important steps.

Perform it before accepting real production traffic.

## 60.1 Save PM2 processes

```bash
pm2 save
```

## 60.2 Verify startup services

```bash
sudo systemctl is-enabled nginx
```

```bash
sudo systemctl is-enabled pm2-deploy
```

If using self-hosted MongoDB:

```bash
sudo systemctl is-enabled mongod
```

If using Redis:

```bash
sudo systemctl is-enabled redis-server
```

If using the local backup timer:

```bash
sudo systemctl is-enabled api-backup.timer
```

Expected for required services:

```text
enabled
```

## 60.3 Reboot

Confirm your provider recovery console is accessible.

Run:

```bash
sudo reboot
```

Termius will disconnect.

This is expected.

Wait until your VPS finishes restarting.

## 60.4 Reconnect using Termius

📱 TERMIUS

Navigate to:

```text
Hosts
→ VPS Deploy
→ Connect
```

If the connection is temporarily refused during startup, wait and retry.

Do not accept an unexpected changed host fingerprint simply because the server rebooted.

Verify:

```bash
whoami
```

Expected:

```text
deploy
```

## 60.5 Check core services

```bash
systemctl is-active nginx
```

Expected:

```text
active
```

```bash
systemctl is-active pm2-deploy
```

Expected:

```text
active
```

If PM2 startup is inactive, inspect its logs before manually starting PM2.

Check failed services:

```bash
systemctl --failed
```

## 60.6 Check application processes

```bash
pm2 status
```

Expected:

```text
my-api    online
```

If using workers:

```text
my-api-worker    online
```

Verify logs:

```bash
pm2 logs my-api --lines 50 --nostream
```

## 60.7 Check MongoDB

Only if self-hosted:

```bash
systemctl is-active mongod
```

Expected:

```text
active
```

## 60.8 Check Redis

Only if installed:

```bash
redis-cli ping
```

Expected:

```text
PONG
```

## 60.9 Check firewall

```bash
sudo ufw status verbose
```

Verify listening services:

```bash
sudo ss -ltnp
```

## 60.10 Check application health

```bash
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

```bash
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
HTTP 200
```

## 60.11 Check automatic backups

If using local backups:

```bash
systemctl list-timers api-backup.timer
```

## 60.12 Verify external access

🌍 BROWSER OR EXTERNAL MONITOR

Visit:

```text
https://API_HOSTNAME/HEALTH_ROUTE
```

Verify the website or API works from outside the VPS.

Log in to your application.

Confirm the test record created in Step 54 still exists.

Remove the harmless test record through your application after completing all verification.

### ✅ CHECKPOINT

Your complete production stack successfully recovered after a server reboot.

---

# Step 61 — Complete the production checklist

## Server

- [ ] Ubuntu 24.04 LTS is installed.
- [ ] Security updates are configured.
- [ ] Server timezone is correct.
- [ ] Available RAM is sufficient.
- [ ] Available disk space is sufficient.
- [ ] Swap is configured if required.
- [ ] No unexpected failed services exist.

## Termius and SSH

- [ ] Termius VPS Deploy Host works.
- [ ] SSH private key is protected.
- [ ] SSH key recovery method exists.
- [ ] Root SSH login is disabled.
- [ ] SSH password authentication is disabled.
- [ ] Deploy user has sudo access.
- [ ] Provider recovery console works.
- [ ] Termius SFTP works if required.

## Security

- [ ] Provider firewall is configured.
- [ ] UFW is active.
- [ ] Fail2Ban is active.
- [ ] Only required public ports are accessible.
- [ ] Production secrets are excluded from GitHub.
- [ ] Environment file permissions are restricted.

## Application

- [ ] Correct GitHub branch is deployed.
- [ ] Correct Git commit is deployed.
- [ ] Dependencies installed successfully.
- [ ] Prisma Client generated successfully.
- [ ] TypeScript build succeeded.
- [ ] PM2 process is online.
- [ ] Application restart count is stable.
- [ ] Application listens on localhost.
- [ ] Health endpoint returns HTTP 200.
- [ ] PM2 startup is enabled.
- [ ] PM2 log rotation is enabled.

## Database

- [ ] MongoDB authentication works.
- [ ] Application uses a restricted database account.
- [ ] Replica set works if self-hosted.
- [ ] Database is not publicly exposed.
- [ ] Database read operations work.
- [ ] Database write operations work.
- [ ] Database updates work.
- [ ] Database deletion works as expected.
- [ ] Database persistence survives reboot.

## Redis and BullMQ

- [ ] Redis responds with PONG.
- [ ] Redis listens only on localhost.
- [ ] Required persistence is configured.
- [ ] Worker processes are online.
- [ ] Queue jobs execute successfully.
- [ ] Failed jobs are monitored.

## Nginx and HTTPS

- [ ] DNS points to the VPS.
- [ ] Nginx configuration is valid.
- [ ] HTTPS works.
- [ ] HTTP redirects to HTTPS.
- [ ] SSL renewal dry run succeeds.
- [ ] WebSockets work if used.
- [ ] Upload size limits are appropriate.

## Backup and recovery

- [ ] Automatic backups work.
- [ ] Backup files are protected.
- [ ] Off-server backups exist.
- [ ] Restoration has been tested.
- [ ] Backup retention is configured.
- [ ] Recovery credentials are available.
- [ ] Full server reboot test succeeded.

## Monitoring

- [ ] External uptime monitor is active.
- [ ] SSL expiration alerts are configured.
- [ ] Disk usage alerts are configured.
- [ ] Backup failure alerts are configured.
- [ ] Application errors are monitored.

## Record deployment information

🟢 DEPLOY — VPS Deploy

Display the live release:

```bash
cat ~/app/live
```

Display the deployed commit:

```bash
git -C "$(cat ~/app/live)" log -1 --oneline
```

Display deployment time:

```bash
date -u
```

Record the release directory, Git commit, deployment date and verification results.

---

# 🎉 CONGRATULATIONS — YOUR APPLICATION IS LIVE

Your production API:

```text
https://API_HOSTNAME
```

Your health endpoint:

```text
https://API_HOSTNAME/HEALTH_ROUTE
```

Your deployment architecture:

```text
Internet
    ↓
HTTPS
    ↓
Nginx
    ↓
PM2
    ↓
Node.js + Express + TypeScript
    ↓
Prisma
    ↓
MongoDB
```

Optional services:

```text
Redis
    ↓
BullMQ
    ↓
Background Workers
```

Your regular server management connection:

```text
Termius
→ Hosts
→ VPS Deploy
→ Connect
```

> [!IMPORTANT]
> STOP HERE.
>
> Your initial deployment is complete once all applicable checks have passed.
>
> Do not execute the following sections during a successful first deployment.
>
> The remaining sections are for future updates, maintenance, recovery and troubleshooting.

---

# PHASE 8 — FUTURE UPDATES AND MAINTENANCE

---

# Step 62 — Deploy future GitHub updates

Use this procedure whenever you intentionally deploy a new GitHub commit.

You do not need to repeat the complete server installation.

This procedure creates a separate release before replacing the currently running application.

A brief interruption occurs during application replacement.

## 62.1 Connect using Termius

📱 TERMIUS

```text
Hosts
→ VPS Deploy
→ Connect
```

Verify:

```bash
whoami
```

Expected:

```text
deploy
```

## 62.2 Verify current deployment

```bash
pm2 status
```

```bash
cat ~/app/live
```

```bash
git -C "$(cat ~/app/live)" log -1 --oneline
```

Check resources:

```bash
free -h
```

```bash
df -h /
```

## 62.3 Create a backup

For self-hosted MongoDB:

```bash
~/app/backup
```

Verify:

```bash
ls -lht ~/backups | head
```

For Atlas, verify the latest snapshot or create an on-demand snapshot.

If environment variables are changing, preserve the previous values securely.

## 62.4 Prepare the new release

```bash
~/app/prepare
```

Enter the candidate release:

```bash
cd "$(cat ~/app/candidate)"
```

Check commit:

```bash
git log -1 --oneline
```

Confirm it matches the intended GitHub commit.

## 62.5 Install dependencies

```bash
~/app/install-dependencies
```

Expected:

```text
DEPENDENCIES INSTALLED SUCCESSFULLY
```

## 62.6 Build the release

```bash
~/app/build
```

Expected:

```text
BUILD SUCCESSFUL
```

If installation or build fails, stop.

Your previous application should still be running.

## 62.7 Review database changes

Compare the live and candidate Prisma schemas:

```bash
diff -u "$(cat ~/app/live)/prisma/schema.prisma" "$(cat ~/app/candidate)/prisma/schema.prisma"
```

A difference produces exit status 1. This is expected when files differ.

If no relevant database changes exist, skip database synchronization.

If database changes are required:

1. Verify your backup.
2. Review changes.
3. Confirm compatibility with the previous release.
4. Check existing data for conflicts.
5. Test in a separate environment.
6. Pause application writes if necessary.
7. Prepare a recovery plan.

Only after this review:

```bash
cd "$(cat ~/app/candidate)"
```

```bash
./node_modules/.bin/prisma db push
```

Never automatically accept unexpected data-loss warnings.

## 62.8 Save the previous release path

```bash
cp ~/app/live ~/app/previous
```

Verify:

```bash
cat ~/app/previous
```

## 62.9 Activate the new release

```bash
~/app/activate "$(cat ~/app/candidate)"
```

## 62.10 Verify the new release

```bash
pm2 status
```

```bash
pm2 logs my-api --lines 50 --nostream
```

```bash
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

```bash
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

Test an actual database-backed application operation.

If verification fails, proceed to Step 63.

## 62.11 Update background workers

Only if your application uses separate workers.

Drain active jobs safely before replacing workers.

Set the new release directory:

```bash
dir=$(cat ~/app/candidate)
```

Set your actual worker path:

```bash
worker=dist/workers/reminder.worker.js
```

Verify the worker exists:

```bash
test -s "$dir/$worker" && echo "Worker file exists"
```

Only after successful verification:

```bash
pm2 delete my-api-worker
```

```bash
pm2 start "$dir/$worker" \
  --name my-api-worker \
  --cwd "$dir" \
  --node-args="--env-file=$HOME/app/shared/.env" \
  --time \
  --restart-delay 3000
```

Verify:

```bash
pm2 logs my-api-worker --lines 50 --nostream
```

Confirm a harmless job executes successfully.

## 62.12 Record the successful release

Only after every applicable check succeeds:

```bash
cp ~/app/candidate ~/app/live
```

```bash
pm2 save
```

Verify:

```bash
cat ~/app/live
```

```bash
pm2 status
```

### ✅ UPDATE COMPLETE

Your latest GitHub code is deployed.

Keep the previous release available for rollback.

---

# Step 63 — Roll back a failed deployment

❌ RECOVERY ONLY

Use this section only if a new deployment has failed.

## 63.1 Connect to the VPS

📱 TERMIUS

```text
Hosts
→ VPS Deploy
→ Connect
```

## 63.2 Verify previous release

```bash
cat ~/app/previous
```

```bash
git -C "$(cat ~/app/previous)" log -1 --oneline
```

Confirm that this is the intended previous working release.

## 63.3 Check database compatibility

Before rolling back:

- Confirm previous application code supports the current database schema.
- Restore compatible environment variables if needed.
- Verify compatibility with any recent data modifications.
- Pause writes if database recovery requires it.

Rolling back application code does not reverse database changes.

Do not overwrite live production data with a backup without a reviewed recovery procedure.

## 63.4 Activate the previous release

```bash
~/app/activate "$(cat ~/app/previous)"
```

## 63.5 Verify recovery

```bash
pm2 status
```

```bash
pm2 logs my-api --lines 100 --nostream
```

```bash
curl -i http://127.0.0.1:5000/HEALTH_ROUTE
```

```bash
curl -i https://API_HOSTNAME/HEALTH_ROUTE
```

## 63.6 Restore matching workers

If using background workers, repeat the worker replacement procedure from Step 62 using:

```bash
dir=$(cat ~/app/previous)
```

Verify worker operation.

## 63.7 Save the recovered release

Only after successful verification:

```bash
cp ~/app/previous ~/app/live
```

```bash
pm2 save
```

### ✅ ROLLBACK COMPLETE

The previous application release is running again.

---

# Step 64 — Update environment variables

📱 TERMIUS

Connect:

```text
Hosts
→ VPS Deploy
→ Connect
```

Preserve previous environment values in your password manager.

Open:

```bash
nano ~/app/shared/.env
```

Edit the required variables.

Save and exit.

Verify permissions:

```bash
chmod 600 ~/app/shared/.env
```

Check for unfinished values:

```bash
if grep -q 'CHANGE_ME' ~/app/shared/.env; then
  echo "ERROR: Unfinished configuration"
else
  echo "No known placeholders found"
fi
```

Restart the API:

```bash
pm2 restart my-api
```

If using workers:

```bash
pm2 restart my-api-worker
```

Verify:

```bash
pm2 status
```

```bash
pm2 logs my-api --lines 50 --nostream
```

```bash
curl -i https://API_HOSTNAME/HEALTH_ROUTE
```

Save PM2 configuration:

```bash
pm2 save
```

If the modified settings are read during compilation, perform a complete new application build using Step 62.

---

# Step 65 — Manage files using Termius SFTP

📱 TERMIUS

Open:

```text
Termius
→ SFTP
→ VPS Deploy
```

## Important server directories

| Directory | Purpose |
|---|---|
| `/home/deploy/` | Deployment user home |
| `/home/deploy/app/` | Main application directory |
| `/home/deploy/app/source/` | Git repository |
| `/home/deploy/app/releases/` | Application releases |
| `/home/deploy/app/shared/` | Persistent configuration |
| `/home/deploy/backups/` | MongoDB backups |
| `/home/deploy/.pm2/logs/` | PM2 application logs |
| `/etc/nginx/sites-available/` | Nginx configuration |
| `/var/log/nginx/` | Nginx logs |
| `/var/log/mongodb/` | MongoDB logs |

Some system directories require elevated privileges.

Termius SFTP normally uses the permissions of the connected deployment user.

Use `sudo nano` through the SSH terminal to edit protected system configuration files.

Do not weaken system file permissions simply to make SFTP editing easier.

## Download application logs

Navigate to:

```text
/home/deploy/.pm2/logs/
```

Select the required log file.

Download it using the available transfer action.

Redact credentials and sensitive data before sharing.

## Upload persistent application files

If your project requires persistent uploads, create a dedicated directory:

```bash
install -d -m 700 ~/app/shared/uploads
```

Configure your application to use:

```text
/home/deploy/app/shared/uploads
```

Then upload files through Termius SFTP into that directory.

Avoid storing persistent uploads inside release directories.

## Important SFTP rules

- Never upload your local `node_modules` directory.
- Never upload private SSH keys unnecessarily.
- Never overwrite production environment files without a recovery copy.
- Never edit compiled production code manually as a normal deployment method.
- Deploy application changes through GitHub and the release procedure.
- Never use `chmod 777` to resolve SFTP permissions.

---

# Step 66 — Create reusable Termius Snippets

📱 TERMIUS

Termius Snippets allow you to save frequently used commands.

Navigate to:

```text
Termius
→ Snippets
→ New Snippet
```

Depending on the app version, Snippets may appear inside the terminal toolbar or vault.

Create the following snippets individually.

Avoid storing sensitive values in snippets.

## Snippet 01 — Server Status

Name:

```text
Production - Server Status
```

Command:

```bash
echo "=== SERVER UPTIME ==="
uptime

echo "=== MEMORY ==="
free -h

echo "=== DISK ==="
df -h /

echo "=== PM2 ==="
pm2 status

echo "=== FAILED SERVICES ==="
systemctl --failed
```

## Snippet 02 — API Logs

Name:

```text
Production - API Logs
```

Command:

```bash
pm2 logs my-api --lines 100 --nostream
```

## Snippet 03 — Live API Logs

Name:

```text
Production - Live API Logs
```

Command:

```bash
pm2 logs my-api
```

Press Ctrl + C to exit live logs.

## Snippet 04 — Worker Logs

Name:

```text
Production - Worker Logs
```

Command:

```bash
pm2 logs my-api-worker --lines 100 --nostream
```

Create this only if a worker exists.

## Snippet 05 — API Health Check

Name:

```text
Production - API Health
```

Command:

```bash
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

## Snippet 06 — Public HTTPS Check

Name:

```text
Production - HTTPS Check
```

Command:

```bash
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

## Snippet 07 — Nginx Status

Name:

```text
Production - Nginx Status
```

Command:

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
```

## Snippet 08 — Current Release

Name:

```text
Production - Current Release
```

Command:

```bash
cat ~/app/live
git -C "$(cat ~/app/live)" log -1 --oneline
```

## Snippet 09 — Backup Status

Name:

```text
Production - Backup Status
```

Command:

```bash
ls -lht ~/backups | head
systemctl list-timers api-backup.timer
```

For self-hosted MongoDB only.

## Snippet 10 — Security Status

Name:

```text
Production - Security Status
```

Command:

```bash
sudo ufw status verbose
sudo fail2ban-client status sshd
sudo ss -ltnp
```

## Snippet 11 — Prepare New Release

Name:

```text
Production - Prepare Release
```

Command:

```bash
~/app/prepare && cd "$(cat ~/app/candidate)" && git log -1 --oneline
```

Verify the commit before executing the next snippet.

## Snippet 12 — Install and Build

Name:

```text
Production - Install and Build
```

Command:

```bash
~/app/install-dependencies && ~/app/build
```

Use this only after verifying the candidate commit.

## Snippet safety

Avoid creating one-click snippets that automatically:

- Delete releases.
- Reset databases.
- Accept database data loss.
- Disable firewalls.
- Replace SSH configuration.
- Restore production databases.
- Deploy unreviewed code.
- Reboot the server.

Keep high-impact operations as deliberate, separately verified actions.

---

# Step 67 — Maintain the server

## Daily checks

Connect using:

```text
Termius → VPS Deploy
```

Run:

```bash
pm2 status
```

```bash
df -h /
```

```bash
free -h
```

```bash
systemctl --failed
```

For local database backups:

```bash
ls -lht ~/backups | head
```

## Weekly checks

Review Ubuntu updates:

```bash
sudo apt update
```

```bash
apt list --upgradable
```

Review logs:

```bash
pm2 logs --lines 100 --nostream
```

Review Fail2Ban:

```bash
sudo fail2ban-client status sshd
```

Review release disk usage:

```bash
du -sh ~/app/releases/*
```

Review release worktrees:

```bash
git -C ~/app/source worktree list
```

Preserve:

- Current live release
- Previous known working release
- Any release used by background workers
- Any release required for recovery

Retire unused releases only after verifying all process paths and persistent data.

## Monthly checks

- [ ] Review Ubuntu updates.
- [ ] Review Node.js security support.
- [ ] Review npm dependency vulnerabilities.
- [ ] Review MongoDB updates.
- [ ] Review Redis updates.
- [ ] Review PM2 updates.
- [ ] Test backup restoration.
- [ ] Verify certificate renewal.
- [ ] Review SSH keys.
- [ ] Review Termius account security.
- [ ] Test monitoring alerts.
- [ ] Verify recovery credentials.
- [ ] Review server capacity.

## Updating Ubuntu

Schedule a maintenance window.

```bash
sudo apt update
```

```bash
sudo apt upgrade
```

Review proposed changes before confirming.

Check for reboot requirement:

```bash
if [ -f /var/run/reboot-required ]; then
  echo "REBOOT REQUIRED"
else
  echo "NO REBOOT REQUIRED"
fi
```

If a reboot is required, follow Step 60.

## Updating Node.js

Before changing Node.js versions:

1. Confirm project compatibility.
2. Confirm Prisma compatibility.
3. Test the target version outside production.
4. Preserve your working release.
5. Preserve the existing Node.js installation.
6. Install the selected supported Node.js version using NVM.
7. Reinstall PM2 for the new Node.js version.
8. Rebuild application dependencies.
9. Regenerate PM2 startup configuration.
10. Perform the complete reboot test.

Changing the Node.js installation path may break an existing PM2 startup service.

---

# Step 68 — Useful commands

These commands are a reference.

Do not run every command sequentially.

## General server commands

Current user:

```bash
whoami
```

Current directory:

```bash
pwd
```

Return home:

```bash
cd ~
```

List files:

```bash
ls -la
```

Clear terminal:

```bash
clear
```

Disconnect from Termius SSH session:

```bash
exit
```

## Application commands

Enter live release:

```bash
cd "$(cat ~/app/live)"
```

Enter candidate release:

```bash
cd "$(cat ~/app/candidate)"
```

View current release:

```bash
cat ~/app/live
```

View previous release:

```bash
cat ~/app/previous
```

View active Git commit:

```bash
git -C "$(cat ~/app/live)" log -1 --oneline
```

## PM2 commands

View processes:

```bash
pm2 status
```

View application details:

```bash
pm2 describe my-api
```

View live application logs:

```bash
pm2 logs my-api
```

View recent application logs:

```bash
pm2 logs my-api --lines 100 --nostream
```

Monitor application resources:

```bash
pm2 monit
```

Restart application:

```bash
pm2 restart my-api
```

Stop application:

```bash
pm2 stop my-api
```

Start previously stopped application:

```bash
pm2 start my-api
```

Save process list:

```bash
pm2 save
```

## Nginx commands

Check Nginx:

```bash
sudo systemctl status nginx --no-pager
```

Validate configuration:

```bash
sudo nginx -t
```

Safely reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Edit application configuration:

```bash
sudo nano /etc/nginx/sites-available/my-api
```

View error logs:

```bash
sudo tail -100 /var/log/nginx/error.log
```

View live access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

## MongoDB commands

Check status:

```bash
sudo systemctl status mongod --no-pager
```

View logs:

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

Open administrator shell:

```bash
mongosh --host 127.0.0.1 -u siteAdmin --authenticationDatabase admin -p
```

Inside MongoDB:

Check replica status:

```javascript
rs.status()
```

Check primary status:

```javascript
db.hello().isWritablePrimary
```

List databases:

```javascript
show dbs
```

Select application database:

```javascript
use my_database
```

List collections:

```javascript
show collections
```

Exit MongoDB:

```javascript
exit
```

## Redis commands

Test connectivity:

```bash
redis-cli ping
```

Check memory:

```bash
redis-cli INFO memory
```

Check persistence:

```bash
redis-cli INFO persistence
```

Check service:

```bash
sudo systemctl status redis-server --no-pager
```

## SSL commands

List certificates:

```bash
sudo certbot certificates
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

Check renewal timer:

```bash
systemctl list-timers certbot.timer
```

## Firewall commands

View rules:

```bash
sudo ufw status numbered
```

Check SSH jail:

```bash
sudo fail2ban-client status sshd
```

## Server resource commands

Memory:

```bash
free -h
```

Disk:

```bash
df -h
```

CPU and processes:

```bash
htop
```

Uptime:

```bash
uptime
```

Listening ports:

```bash
sudo ss -ltnp
```

Failed services:

```bash
systemctl --failed
```

Application storage:

```bash
du -h --max-depth=1 ~/app | sort -h
```

## Backup commands

Create a backup:

```bash
~/app/backup
```

List backups:

```bash
ls -lht ~/backups
```

Check backup timer:

```bash
systemctl list-timers api-backup.timer
```

View backup logs:

```bash
sudo journalctl -u api-backup.service -n 50 --no-pager
```

---

# Step 69 — Troubleshooting

## Problem 01 — Termius connection timed out

Check the saved Host:

```text
Address: VPS_IPV4
Port: 22
Protocol: SSH
Username: deploy
Key: VPS Production
```

Verify:

- Correct VPS IP.
- Server is running.
- Provider firewall allows your current public IP.
- UFW allows port 22.
- Your network permits outbound SSH.
- Fail2Ban has not temporarily blocked your IP.

Use the provider recovery console if no SSH connection is available.

Check SSH:

```bash
sudo systemctl status ssh --no-pager
```

Check listening ports:

```bash
sudo ss -ltnp
```

Check firewall:

```bash
sudo ufw status verbose
```

---

## Problem 02 — Termius reports Permission Denied

Verify:

```text
Host: VPS Deploy
Username: deploy
Key: VPS Production
Password: Empty
```

Confirm you selected the correct key from Termius Keychain.

If another administrator session is available, inspect:

```bash
sudo ls -la /home/deploy/.ssh
```

Correct permissions if required:

```bash
sudo chown -R deploy:deploy /home/deploy/.ssh
```

```bash
sudo chmod 700 /home/deploy/.ssh
```

```bash
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

Verify the authorized public key:

```bash
sudo ssh-keygen -lf /home/deploy/.ssh/authorized_keys
```

Compare it with the intended Termius key.

---

## Problem 03 — Locked out after SSH hardening

❌ RECOVERY ONLY

Use the original administrator session or trusted VPS provider recovery console.

Move the new configuration aside:

```bash
sudo mv /etc/ssh/sshd_config.d/00-production.conf /root/production.conf.disabled
```

Validate and reload:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

Restore the SSH firewall allowance if required:

```bash
sudo ufw allow 22/tcp
```

Test a fresh Termius VPS Deploy connection.

Resolve the underlying key authentication problem before reapplying SSH hardening.

---

## Problem 04 — Termius shows a changed host fingerprint

Do not automatically accept the new fingerprint.

Possible causes:

- VPS was rebuilt.
- Public IP was reassigned.
- Server host keys changed.
- You are connecting to an unintended server.
- The connection is being intercepted.

Verify the fingerprint through your provider's trusted console.

Update Termius Known Hosts only after confirming the new server identity.

---

## Problem 05 — Termius disconnects during deployment

Reconnect:

```text
Termius
→ Hosts
→ VPS Deploy
→ Connect
```

Verify:

```bash
whoami
```

Check whether the application is running:

```bash
pm2 status
```

Check the latest candidate:

```bash
cat ~/app/candidate
```

Return to the candidate directory:

```bash
cd "$(cat ~/app/candidate)"
```

Verify its commit:

```bash
git log -1 --oneline
```

Determine the last successfully completed step.

Do not blindly repeat database initialization, user creation, key generation or schema changes.

For long-running administrative tasks, consider using a persistent terminal session manager such as tmux.

---

## Problem 06 — GitHub permission denied

Check GitHub access:

```bash
git ls-remote github-api:REPO_SLUG.git
```

Inspect SSH directory:

```bash
ls -la ~/.ssh
```

Verify:

- Correct deployment SSH public key.
- Correct GitHub repository.
- Correct repository deploy key.
- Correct SSH IdentityFile.
- Correct deployment branch.
- Private key permissions.

Do not disable SSH host verification to bypass an error.

---

## Problem 07 — npm or Node.js command not found

```bash
source ~/.bashrc
```

```bash
nvm use default
```

```bash
node -v
```

```bash
npm -v
```

Check user:

```bash
whoami
```

Expected:

```text
deploy
```

Ensure you connected to the VPS Deploy Host rather than the administrator Host.

---

## Problem 08 — npm installation fails

Check:

```bash
node -v
```

```bash
npm -v
```

```bash
free -h
```

```bash
df -h /
```

Verify:

- Correct Node.js version.
- Correct lockfile.
- Correct package manager.
- Required private registry access.
- Native build prerequisites.

Do not blindly use:

```text
npm install --force
npm audit fix --force
npm install --legacy-peer-deps
```

Resolve dependency problems in the project and commit the corrected lockfile.

---

## Problem 09 — Prisma Client is missing

Enter the correct release:

```bash
cd "$(cat ~/app/candidate)"
```

Validate:

```bash
./node_modules/.bin/prisma validate
```

Generate:

```bash
./node_modules/.bin/prisma generate
```

Build again:

```bash
~/app/build
```

---

## Problem 10 — TypeScript build fails

Check:

- TypeScript compiler errors.
- Missing development dependencies.
- Missing generated Prisma Client.
- Incorrect path aliases.
- Case-sensitive imports.
- Missing environment variables.
- Incorrect Node.js version.

Linux filenames are case-sensitive.

Run:

```bash
~/app/build
```

Read the first actual compilation error and correct it before retrying.

---

## Problem 11 — Build process is killed

Check RAM:

```bash
free -h
```

Check swap:

```bash
swapon --show
```

Check out-of-memory events:

```bash
sudo journalctl -k -g "Out of memory"
```

Possible solutions:

- Increase VPS RAM.
- Configure supported swap.
- Reduce simultaneous build tasks.
- Build application artifacts using a compatible CI environment.

---

## Problem 12 — PM2 repeatedly restarts the application

```bash
pm2 status
```

```bash
pm2 logs my-api --lines 150 --nostream
```

```bash
pm2 describe my-api
```

Check:

- Missing environment variables.
- Incorrect database credentials.
- Redis connection failures.
- Missing compiled entry point.
- Port already in use.
- Unhandled exceptions.

Verify the application port:

```bash
sudo ss -ltnp | grep ':5000 '
```

Temporarily stop a crash loop if required:

```bash
pm2 stop my-api
```

After fixing the cause:

```bash
pm2 restart my-api
```

---

## Problem 13 — Nginx returns 502 Bad Gateway

Test Node.js directly:

```bash
curl -i http://127.0.0.1:5000/HEALTH_ROUTE
```

If the direct request fails, fix the application first.

Check PM2:

```bash
pm2 status
```

Check Nginx:

```bash
sudo nginx -t
```

Check errors:

```bash
sudo tail -100 /var/log/nginx/error.log
```

Verify the proxy target:

```nginx
proxy_pass http://127.0.0.1:5000;
```

Reload safely:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## Problem 14 — Nginx displays its welcome page

Check enabled sites:

```bash
ls -la /etc/nginx/sites-enabled/
```

Check configured server names:

```bash
sudo nginx -T | grep server_name
```

Test routing:

```bash
curl -i -H "Host: API_HOSTNAME" http://127.0.0.1/HEALTH_ROUTE
```

Check DNS:

```bash
dig +short A API_HOSTNAME
```

Verify the application configuration is enabled and the hostname matches.

---

## Problem 15 — MongoDB does not start

```bash
sudo systemctl status mongod --no-pager
```

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

```bash
sudo tail -100 /var/log/mongodb/mongod.log
```

Check keyfile permissions:

```bash
sudo ls -l /etc/mongodb-keyfile
```

Expected owner:

```text
mongodb mongodb
```

Expected permissions:

```text
400
```

Inspect configuration:

```bash
sudo cat /etc/mongod.conf
```

Verify:

- Correct YAML indentation.
- Correct keyfile path.
- Correct keyfile ownership.
- Supported CPU instructions.
- Sufficient disk space.
- Correct replica set name.

Never delete the MongoDB data directory as a troubleshooting shortcut.

---

## Problem 16 — Prisma cannot connect to MongoDB

Check:

- Database hostname.
- Database username.
- Database password.
- Database name.
- `authSource`.
- Replica set name.
- Atlas IP permissions.
- Prisma version compatibility.

Test self-hosted MongoDB:

```bash
mongosh 'mongodb://127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0' -u appUser --eval 'db.getCollectionNames()' -p
```

Verify replica status:

```bash
mongosh --host 127.0.0.1 -u siteAdmin --authenticationDatabase admin -p
```

Inside MongoDB:

```javascript
rs.status()
```

```javascript
db.hello().isWritablePrimary
```

Expected:

```text
true
```

Exit:

```javascript
exit
```

---

## Problem 17 — Redis connection refused

```bash
sudo systemctl status redis-server --no-pager
```

```bash
redis-cli ping
```

Check listening address:

```bash
sudo ss -ltnp | grep 6379
```

Verify your environment configuration:

```env
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

If Redis requires authentication, confirm the application provides the correct credentials.

---

## Problem 18 — BullMQ worker is not processing jobs

Check PM2:

```bash
pm2 status
```

Check worker logs:

```bash
pm2 logs my-api-worker --lines 100 --nostream
```

Check Redis:

```bash
redis-cli ping
```

Verify:

- Queue name.
- Queue prefix.
- Redis database number.
- Redis credentials.
- Worker entry point.
- Worker environment variables.
- Job retry configuration.
- Worker concurrency.
- Failed and delayed jobs.

Do not clear the production Redis database to resolve queue issues.

---

## Problem 19 — SSL certificate issuance fails

Check DNS:

```bash
dig +short A API_HOSTNAME @1.1.1.1
```

```bash
dig +short AAAA API_HOSTNAME
```

Check firewall:

```bash
sudo ufw status
```

Check Nginx:

```bash
sudo nginx -t
```

Check HTTP:

```bash
curl -I http://API_HOSTNAME/HEALTH_ROUTE
```

Inspect Certbot logs:

```bash
sudo tail -100 /var/log/letsencrypt/letsencrypt.log
```

Common causes:

- Incorrect DNS records.
- DNS propagation delay.
- Incorrect IPv6 record.
- Blocked port 80.
- Cloudflare proxy configuration.
- Invalid Nginx configuration.
- Restrictive CAA records.
- Certificate authority rate limits.

Resolve the cause before retrying certificate issuance.

---

## Problem 20 — Application disappears after reboot

Check the PM2 startup service first:

```bash
sudo systemctl status pm2-deploy --no-pager
```

Inspect startup logs:

```bash
sudo journalctl -u pm2-deploy -b --no-pager
```

Verify saved process list:

```bash
ls -lh ~/.pm2/dump.pm2
```

Check current Node.js:

```bash
node -v
```

Verify PM2 installation path:

```bash
command -v pm2
```

If the saved process list is correct and no duplicate application instance is running, restore it:

```bash
pm2 resurrect
```

Verify:

```bash
pm2 status
```

Regenerate startup configuration if the Node.js installation path changed.

Repeat Steps 45 and 60.

---

## Problem 21 — Disk space is full

Check disk:

```bash
df -h
```

Check application directories:

```bash
du -h --max-depth=1 ~/app | sort -h
```

Check PM2 logs:

```bash
du -sh ~/.pm2/logs
```

Check backups:

```bash
du -sh ~/backups
```

Check system journal:

```bash
sudo journalctl --disk-usage
```

Review:

- Old release directories.
- Application logs.
- Database backups.
- User uploads.
- Redis persistence.
- MongoDB storage.
- System logs.

Never blindly delete database files.

Preserve verified backups, active application releases and rollback releases.

---

## Problem 22 — Forgot deploy user password

If SSH key login still works but sudo requires a forgotten password, use your trusted provider recovery console with administrator access.

Reset the deployment user's Linux password:

```bash
passwd deploy
```

Save the new password securely.

Reconnect using Termius and test:

```bash
sudo whoami
```

Changing the Linux password does not change the SSH private key passphrase.

---

# Step 70 — Production security checklist

## Never do these things

- Never expose MongoDB port 27017 publicly.
- Never expose Redis port 6379 publicly.
- Never expose internal application ports unnecessarily.
- Never run the application as root.
- Never commit production `.env` files.
- Never share private SSH keys.
- Never upload your Termius private key to GitHub.
- Never store passwords in shared Termius Snippets.
- Never use `chmod 777` as a general permission fix.
- Never permanently disable UFW to resolve connectivity.
- Never bypass SSH fingerprint verification.
- Never disable certificate validation to hide TLS errors.
- Never use MongoDB administrator credentials in your application.
- Never automatically accept database data loss.
- Never run database reset operations against production.
- Never rely exclusively on backups stored on the VPS.
- Never assume a running process means the application is healthy.
- Never remove a previously working release before verifying its replacement.
- Never publish logs containing credentials or user data.

## Recommended future improvements

As the application grows, consider:

- Dedicated runtime user without sudo.
- Separate deployment and application credentials.
- Managed database infrastructure.
- Encrypted automatic off-site backups.
- CI/CD deployment pipelines.
- Centralized logging.
- Application error tracking.
- Infrastructure monitoring.
- Application rate limiting.
- Request validation.
- Secure HTTP headers.
- Secrets management.
- Dependency security scanning.
- Multiple application instances.
- Load balancing.
- High-availability database infrastructure.
- Automated recovery testing.

## Understand the limitations

This guide describes a production-oriented single-server deployment.

The deployment account has sudo privileges and runs trusted application code.

A compromised application could expose files and credentials available to that account.

For stronger isolation, separate application runtime privileges from deployment and backup credentials.

A single VPS remains a single point of failure.

PM2 process recovery and a single-member MongoDB replica set do not provide full infrastructure high availability.

---

# Step 71 — Official documentation

## Termius

- https://termius.com/
- https://support.termius.com/

## Ubuntu

- https://ubuntu.com/server/docs
- https://documentation.ubuntu.com/server/how-to/security/openssh-server/
- https://documentation.ubuntu.com/server/how-to/security/firewalls/

## Node.js

- https://nodejs.org/
- https://nodejs.org/en/about/previous-releases

## NVM

- https://github.com/nvm-sh/nvm

## npm

- https://docs.npmjs.com/

## Express.js

- https://expressjs.com/
- https://expressjs.com/en/guide/behind-proxies.html

## TypeScript

- https://www.typescriptlang.org/docs/

## GitHub

- https://docs.github.com/
- https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys

## Prisma

- https://www.prisma.io/docs/
- https://www.prisma.io/docs/orm/overview/databases/mongodb

## MongoDB

- https://www.mongodb.com/docs/
- https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/
- https://www.mongodb.com/docs/v8.0/tutorial/deploy-replica-set-with-keyfile-access-control/

## MongoDB Atlas

- https://www.mongodb.com/docs/atlas/

## MongoDB Backup Tools

- https://www.mongodb.com/docs/database-tools/mongodump/
- https://www.mongodb.com/docs/database-tools/mongorestore/

## Redis

- https://redis.io/docs/

## BullMQ

- https://docs.bullmq.io/
- https://docs.bullmq.io/guide/going-to-production

## PM2

- https://pm2.keymetrics.io/docs/usage/quick-start/
- https://pm2.keymetrics.io/docs/usage/startup/

## Nginx

- https://nginx.org/en/docs/
- https://nginx.org/en/docs/http/websocket.html

## Certbot

- https://certbot.eff.org/

## Let's Encrypt

- https://letsencrypt.org/docs/

---

# 📌 Quick Deployment Reference

## First-time deployment

```text
Install Termius
       ↓
Generate Termius SSH key
       ↓
Purchase Ubuntu VPS
       ↓
Add SSH public key
       ↓
Configure domain DNS
       ↓
Create VPS Setup Host
       ↓
Connect as administrator
       ↓
Update Ubuntu
       ↓
Install essential packages
       ↓
Create deploy user
       ↓
Add Termius public key
       ↓
Create VPS Deploy Host
       ↓
Verify deployment login
       ↓
Configure firewall
       ↓
Secure SSH
       ↓
Configure Fail2Ban
       ↓
Configure security updates
       ↓
Configure swap if required
       ↓
Install NVM
       ↓
Install Node.js
       ↓
Install PM2
       ↓
Configure GitHub deployment key
       ↓
Configure MongoDB
       ↓
Configure Redis if required
       ↓
Clone GitHub repository
       ↓
Configure environment variables
       ↓
Prepare application release
       ↓
Install dependencies
       ↓
Generate Prisma Client
       ↓
Initialize database
       ↓
Build application
       ↓
Start application with PM2
       ↓
Start background workers
       ↓
Configure automatic startup
       ↓
Configure log rotation
       ↓
Install Nginx
       ↓
Verify DNS
       ↓
Configure reverse proxy
       ↓
Install SSL certificate
       ↓
Enable complete HTTPS API
       ↓
Test application functionality
       ↓
Configure database backups
       ↓
Test database restoration
       ↓
Download backup using Termius SFTP
       ↓
Configure automatic remote backups
       ↓
Configure external monitoring
       ↓
Reboot VPS
       ↓
Reconnect using Termius
       ↓
Complete final verification
       ↓
PRODUCTION LIVE
```

---

# 📌 Quick Future Deployment Reference

Always follow Step 62 for the complete procedure.

## 1. Connect

```text
Termius → Hosts → VPS Deploy
```

## 2. Verify the current application

```bash
pm2 status
```

## 3. Create a database backup

For self-hosted MongoDB:

```bash
~/app/backup
```

For Atlas, verify the managed snapshot.

## 4. Prepare the new release

```bash
~/app/prepare
```

## 5. Verify the commit

```bash
git -C "$(cat ~/app/candidate)" log -1 --oneline
```

## 6. Install and build

```bash
~/app/install-dependencies && ~/app/build
```

## 7. Review database changes

Complete any required database review from Step 62.

## 8. Preserve the previous release

```bash
cp ~/app/live ~/app/previous
```

## 9. Activate the new release

```bash
~/app/activate "$(cat ~/app/candidate)"
```

## 10. Verify application health

```bash
pm2 status
```

```bash
curl -i https://API_HOSTNAME/HEALTH_ROUTE
```

```bash
pm2 logs my-api --lines 50 --nostream
```

Update and verify workers if required.

## 11. Save the successful release

Only after complete verification:

```bash
cp ~/app/candidate ~/app/live && pm2 save
```

---

# 📌 Important Production Paths

| Resource | Path |
|---|---|
| Application root | `/home/deploy/app` |
| Git repository | `/home/deploy/app/source` |
| Application releases | `/home/deploy/app/releases` |
| Production environment file | `/home/deploy/app/shared/.env` |
| Backup credentials | `/home/deploy/app/shared/dump.yml` |
| Database backups | `/home/deploy/backups` |
| Current release reference | `/home/deploy/app/live` |
| Previous release reference | `/home/deploy/app/previous` |
| Candidate release reference | `/home/deploy/app/candidate` |
| PM2 logs | `/home/deploy/.pm2/logs` |
| PM2 saved processes | `/home/deploy/.pm2/dump.pm2` |
| Nginx configuration | `/etc/nginx/sites-available/my-api` |
| Nginx logs | `/var/log/nginx` |
| MongoDB configuration | `/etc/mongod.conf` |
| MongoDB logs | `/var/log/mongodb/mongod.log` |
| MongoDB replica key | `/etc/mongodb-keyfile` |
| Redis configuration | `/etc/redis/redis.conf` |
| SSH security configuration | `/etc/ssh/sshd_config.d/00-production.conf` |
| Fail2Ban configuration | `/etc/fail2ban/jail.d/sshd.local` |
| SSL certificates | `/etc/letsencrypt/live/` |
| Backup service | `/etc/systemd/system/api-backup.service` |
| Backup timer | `/etc/systemd/system/api-backup.timer` |

---

# 📌 Final Production Checklist

```text
[ ] Termius connection working
[ ] SSH key authentication working
[ ] Root SSH login disabled
[ ] SSH password authentication disabled
[ ] Firewall enabled
[ ] Fail2Ban enabled
[ ] Security updates enabled
[ ] Node.js installed
[ ] PM2 installed
[ ] GitHub connected
[ ] MongoDB configured
[ ] Replica set working if self-hosted
[ ] Redis configured if required
[ ] Environment variables protected
[ ] Dependencies installed
[ ] Prisma Client generated
[ ] Database initialized
[ ] Application built
[ ] Application online
[ ] Workers online if required
[ ] Log rotation enabled
[ ] PM2 startup enabled
[ ] Nginx configured
[ ] Domain connected
[ ] HTTPS working
[ ] SSL renewal tested
[ ] Application functionality tested
[ ] Database backup successful
[ ] Database restoration successful
[ ] Off-server backups verified
[ ] Monitoring enabled
[ ] Full reboot test successful
[ ] Public API verified
[ ] Production deployment complete
```

---

# Final reminder

A production deployment is complete when:

- The application is accessible through HTTPS.
- Authentication and database operations work.
- Internal services are protected from public access.
- Production credentials are secure.
- Background jobs execute correctly.
- The application automatically recovers after a reboot.
- Backups can be restored successfully.
- Monitoring can detect application and infrastructure failures.
- A previous working release is available for recovery after future updates.

This guide assumes a fresh Ubuntu 24.04 VPS and a compatible application. Individual project requirements, provider settings and Termius interface options may differ.

The procedure has not been executed against your actual VPS or application.

Always verify every checkpoint before proceeding.

---

# 🚀 Happy Deploying!

**Your regular server management workflow**

Termius → VPS Deploy → Connect → Manage your application.
