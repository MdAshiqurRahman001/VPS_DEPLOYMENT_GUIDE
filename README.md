# 🚀 Complete Production VPS Deployment Guide

> Ubuntu Server 24.04 LTS · Node.js · Express.js · TypeScript · Prisma · MongoDB · Redis · BullMQ · PM2 · Nginx · HTTPS

A complete, sequential guide for deploying a production Node.js backend application on a fresh Ubuntu VPS, from purchasing the server to maintaining a live application.

Designed for beginners who want to follow instructions one step at a time.

---

# Table of Contents

## Part 1 — First-Time Server Setup

- [ ] Step 01 — Prerequisites and configuration
- [ ] Step 02 — Generate an SSH key
- [ ] Step 03 — Purchase and configure the VPS
- [ ] Step 04 — Configure domain and DNS
- [ ] Step 05 — Connect to the server
- [ ] Step 06 — Update Ubuntu and install essential packages
- [ ] Step 07 — Create a non-root deployment user
- [ ] Step 08 — Configure the firewall
- [ ] Step 09 — Secure SSH access
- [ ] Step 10 — Configure Fail2Ban
- [ ] Step 11 — Configure automatic security updates
- [ ] Step 12 — Configure swap memory
- [ ] Step 13 — Install Node.js using NVM
- [ ] Step 14 — Install PM2
- [ ] Step 15 — Configure GitHub SSH access

## Part 2 — Database and Application Setup

- [ ] Step 16 — Install MongoDB or configure MongoDB Atlas
- [ ] Step 17 — Install Redis
- [ ] Step 18 — Clone the GitHub repository
- [ ] Step 19 — Inspect the application
- [ ] Step 20 — Configure environment variables
- [ ] Step 21 — Install dependencies
- [ ] Step 22 — Configure Prisma
- [ ] Step 23 — Build the application
- [ ] Step 24 — Start the application with PM2
- [ ] Step 25 — Configure background workers
- [ ] Step 26 — Configure PM2 automatic startup
- [ ] Step 27 — Configure log rotation

## Part 3 — Domain and HTTPS

- [ ] Step 28 — Install Nginx
- [ ] Step 29 — Configure Nginx reverse proxy
- [ ] Step 30 — Install SSL certificates
- [ ] Step 31 — Verify automatic SSL renewal

## Part 4 — Production Readiness

- [ ] Step 32 — Configure database backups
- [ ] Step 33 — Test database restoration
- [ ] Step 34 — Configure off-server backups
- [ ] Step 35 — Perform a complete reboot test
- [ ] Step 36 — Complete final production verification

## Part 5 — Future Maintenance

- Step 37 — Deploy new application updates
- Step 38 — Roll back a failed deployment
- Step 39 — Update environment variables
- Step 40 — Maintain the server
- Step 41 — Useful commands
- Step 42 — Troubleshooting
- Step 43 — Production security checklist
- Step 44 — Official documentation

---

# READ THIS BEFORE STARTING

## Important rules

> [!CAUTION]
> Follow Steps 01–36 in order for your first deployment.
>
> Stop immediately if a command produces an unexpected error.
>
> Never continue simply because the next command is available.

1. Run one command block at a time.
2. Read the expected result before continuing.
3. Never paste this entire README into a terminal.
4. Never share passwords, private SSH keys or production environment variables.
5. Never commit production secrets to GitHub.
6. Never close your working SSH connection until a replacement connection has been verified.
7. Never expose MongoDB or Redis directly to the internet.
8. Never apply database schema changes without understanding their impact.
9. Skip explicitly marked optional sections when your project does not require them.
10. Keep your VPS provider's recovery console accessible.

## Where to run commands

Every section identifies where its commands must be executed.

| Label | Meaning |
|---|---|
| 💻 LOCAL | Your personal computer |
| 🖥️ ROOT | VPS logged in as root |
| 🚀 VPS | VPS logged in as deploy |
| 🍃 MONGOSH | Inside the MongoDB shell |
| 📝 FILE | Content to paste inside a file editor |
| 🌐 DASHBOARD | A website or service dashboard |
| ✅ CHECKPOINT | Verify before continuing |
| ⚠️ OPTIONAL | Complete only if applicable |

This guide assumes your local terminal supports Bash.

- Windows users can use WSL.
- macOS users can use Terminal.
- Linux users can use their default terminal.

## How to use Nano

Whenever you see a command beginning with `nano`, it opens a text editor.

| Action | Keyboard shortcut |
|---|---|
| Save | Ctrl + O |
| Confirm filename | Enter |
| Exit | Ctrl + X |
| Search | Ctrl + W |
| Cut current line | Ctrl + K |
| Paste cut line | Ctrl + U |

Whenever you finish editing a file:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

When entering passwords in Linux, nothing may appear on the screen while typing. This is normal.

---

# Deployment Architecture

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
                      PM2 Process
                           │
                           ▼
                 Express + TypeScript
                           │
               ┌───────────┴───────────┐
               │                       │
               ▼                       ▼
          Prisma ORM                 Redis
               │                       │
               ▼                       ▼
            MongoDB               BullMQ Worker
```

## Port configuration

| Port | Service | Public access |
|---|---|---|
| 22 | SSH | Restricted to administrator IP where possible |
| 80 | HTTP | Yes |
| 443 | HTTPS | Yes |
| 5000 | Express API | No |
| 27017 | MongoDB | No |
| 6379 | Redis | No |
| 3000 | Optional frontend | No |

---

# PART 1 — FIRST-TIME SERVER SETUP

---

# Step 01 — Prerequisites and configuration

## 1.1 Required accounts

Make sure you have:

- [ ] A VPS provider account
- [ ] A GitHub account
- [ ] Access to your GitHub repository
- [ ] Permission to create GitHub deploy keys
- [ ] A registered domain name
- [ ] Access to DNS management
- [ ] A password manager
- [ ] Access to the VPS recovery console

## 1.2 Recommended VPS specifications

For a small production backend:

| Resource | Recommended starting point |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Architecture | x86_64 |
| CPU | 2 vCPU |
| RAM | 4 GB |
| Storage | 50 GB SSD or NVMe |
| Public IPv4 | Required |
| Managed backups | Recommended |

If MongoDB, Redis, application builds and background workers all run on the same VPS, consider 8 GB RAM or more.

Actual requirements depend on traffic and workload.

## 1.3 Application requirements

Your application should already:

- Run successfully in development.
- Have a committed `package.json`.
- Have exactly one supported lockfile.
- Support Node.js 22.
- Have a production build script.
- Use environment variables.
- Have a working Prisma MongoDB schema.
- Use a Prisma version supporting MongoDB.
- Have a compiled JavaScript entry point.
- Expose a health-check endpoint.

This guide assumes a single backend project at the repository root.

It assumes a fresh VPS and a new, empty application database.

Existing production servers and databases require a separate migration plan.

## 1.4 Replace these placeholders

Create a private working copy of this README.

Use your editor's **Find and Replace All** feature.

Replace the following placeholders throughout the document.

| Placeholder | Example replacement |
|---|---|
| `VPS_IPV4` | `203.0.113.10` |
| `API_HOSTNAME` | `api.example.com` |
| `REPO_SLUG` | `username/my-backend` |
| `DEPLOY_BRANCH` | `main` |
| `ENTRY_FILE` | `dist/server.js` |
| `HEALTH_ROUTE` | `health` |
| `CERT_EMAIL` | `admin@example.com` |

Use your actual values.

Do not include `https://` in `API_HOSTNAME`.

Do not include `.git` in `REPO_SLUG`.

Do not include a leading slash in `HEALTH_ROUTE`.

Use simple values without spaces, shell operators or quotation marks.

## 1.5 Fixed values used throughout this guide

Keep these values unchanged unless you understand every location where they are used.

| Configuration | Value |
|---|---|
| Deployment user | `deploy` |
| Application name | `my-api` |
| Application directory | `/home/deploy/app` |
| Application port | `5000` |
| MongoDB database | `my_database` |
| MongoDB replica set | `rs0` |
| MongoDB administrator | `siteAdmin` |
| MongoDB application user | `appUser` |
| MongoDB backup user | `backupUser` |
| Redis port | `6379` |
| SSH port | `22` |

## 1.6 Prepare your application

Your application should listen only on localhost.

Example Express configuration:

📝 APPLICATION SOURCE CODE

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

Adapt your existing application.

Do not add a second `app.listen()` if one already exists.

Place the public health route before authentication middleware and catch-all routes.

If your project requires modifications, make them locally, test them and push them to your deployment branch before continuing.

## 1.7 Verify package.json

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

Your actual compiled entry point may be:

```text
dist/server.js
dist/index.js
dist/app.js
dist/src/server.js
build/server.js
```

Verify your actual production entry point.

This guide assumes it can be started directly using Node.js.

### ✅ CHECKPOINT

- [ ] All placeholders have been replaced.
- [ ] The repository is ready.
- [ ] The production build works.
- [ ] The application supports Node.js 22.
- [ ] The production entry point is known.
- [ ] The health endpoint is available.
- [ ] You know whether your project uses Redis and BullMQ.
- [ ] You have chosen local MongoDB or MongoDB Atlas.

---

# Step 02 — Generate an SSH key

💻 LOCAL

## 2.1 Check existing SSH keys

```bash
ls -la ~/.ssh
```

If the directory does not exist, create it:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Check whether the deployment key already exists:

```bash
ls -l ~/.ssh/vps_prod*
```

A missing file message is expected if this is your first deployment.

If the key already exists, do not overwrite it.

## 2.2 Generate a new SSH key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/vps_prod -C "production-vps"
```

Enter a strong passphrase when prompted.

Save the passphrase in your password manager.

This creates:

```text
~/.ssh/vps_prod
~/.ssh/vps_prod.pub
```

| File | Purpose |
|---|---|
| `vps_prod` | Private key. Keep secret. |
| `vps_prod.pub` | Public key. Add to the VPS. |

## 2.3 Display your public key

```bash
cat ~/.ssh/vps_prod.pub
```

Copy the complete line beginning with:

```text
ssh-ed25519
```

### ✅ CHECKPOINT

You have your public SSH key ready.

Never upload or share the private key.

---

# Step 03 — Purchase and configure the VPS

🌐 VPS PROVIDER DASHBOARD

Create a new VPS.

Select:

```text
Operating System: Ubuntu Server 24.04 LTS
Architecture: x86_64
CPU: 2 vCPU or higher
RAM: 4 GB or higher
Storage: 50 GB or higher
Public IPv4: Enabled
```

Add the public SSH key generated in Step 02.

Enable provider backups if available.

Wait until the VPS is running.

Save the following information in your password manager:

- Public IP address
- Provider account details
- Recovery console access
- Initial login username
- Emergency recovery credentials

## 3.1 Configure the provider firewall

If your provider offers a network firewall, allow:

| Protocol | Port | Source |
|---|---|---|
| TCP | 22 | Your administrative public IP where possible |
| TCP | 80 | Anywhere |
| TCP | 443 | Anywhere |

Keep application, MongoDB and Redis ports closed.

Allow required outbound connections for software updates, DNS, GitHub, time synchronization and external services.

## 3.2 Verify recovery console access

Open the VPS provider's recovery console.

Confirm that you can access the server independently of SSH.

Run inside the provider console:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Save the displayed fingerprint for Step 05.

### ✅ CHECKPOINT

- [ ] VPS is running.
- [ ] Ubuntu 24.04 is installed.
- [ ] Public IPv4 is available.
- [ ] SSH public key is installed.
- [ ] Recovery console is accessible.
- [ ] Provider firewall is configured.
- [ ] Server SSH fingerprint has been recorded.

---

# Step 04 — Configure domain and DNS

🌐 DOMAIN PROVIDER DASHBOARD

Open DNS management.

Create an A record.

Example:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | api | VPS_IPV4 | Auto |

The resulting hostname should be:

```text
API_HOSTNAME
```

If you use Cloudflare, select **DNS only** for the initial deployment.

Remove conflicting DNS records only after checking their purpose.

Do not create an AAAA record unless IPv6 is fully configured.

DNS propagation can take several minutes or longer.

💻 LOCAL

Check DNS resolution:

```bash
nslookup API_HOSTNAME
```

If `nslookup` is unavailable locally, continue and verify DNS from the VPS in Step 29.

### ✅ CHECKPOINT

Your DNS record points to the VPS public IPv4 address.

You may continue server setup while DNS propagates.

---

# Step 05 — Connect to the VPS

💻 LOCAL — TERMINAL A

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes root@VPS_IPV4
```

If your provider uses an `ubuntu` login instead of root, use:

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes ubuntu@VPS_IPV4
```

Then become root:

```bash
sudo -i
```

Use only the login method supplied by your provider.

On the first connection, SSH will display a fingerprint.

Compare it with the fingerprint recorded in Step 03.

If it matches, enter:

```text
yes
```

Enter your SSH key passphrase if requested.

🖥️ ROOT — TERMINAL A

Verify the current user:

```bash
whoami
```

Expected output:

```text
root
```

Verify Ubuntu:

```bash
cat /etc/os-release
```

Expected information:

```text
Ubuntu 24.04 LTS
```

Verify server architecture:

```bash
uname -m
```

Check memory:

```bash
free -h
```

Check disk space:

```bash
df -h /
```

### ✅ CHECKPOINT

You are connected to the correct VPS as root.

> Keep Terminal A open until Step 09 is complete.

---

# Step 06 — Update Ubuntu and install essential packages

🖥️ ROOT — TERMINAL A

## 6.1 Update package information

```bash
apt update
```

## 6.2 Upgrade installed packages

```bash
apt upgrade
```

Review the proposed changes.

Enter `Y` if appropriate.

Wait for completion.

## 6.3 Install essential packages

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

## 6.4 Configure timezone

UTC is recommended for server logs and scheduled tasks.

```bash
timedatectl set-timezone UTC
```

Verify:

```bash
timedatectl
```

## 6.5 Check for required reboot

```bash
if [ -f /var/run/reboot-required ]; then
  echo "REBOOT REQUIRED"
else
  echo "NO REBOOT REQUIRED"
fi
```

Only if reboot is required:

```bash
reboot
```

Wait for the server to restart.

Reconnect using Step 05.

### ✅ CHECKPOINT

- [ ] Ubuntu packages are updated.
- [ ] Essential packages are installed.
- [ ] Timezone is UTC.
- [ ] Required reboot has been completed.

---

# Step 07 — Create a non-root deployment user

🖥️ ROOT — TERMINAL A

## 7.1 Create the deploy user

```bash
adduser deploy
```

Enter a strong password.

Save the password in your password manager.

This password will be used for `sudo`.

Press Enter to leave optional profile fields empty.

Confirm the information with `Y`.

## 7.2 Grant sudo privileges

```bash
usermod -aG sudo deploy
```

Verify:

```bash
id deploy
```

Expected output should include:

```text
sudo
```

## 7.3 Create the SSH directory

```bash
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
```

## 7.4 Create the authorized keys file

```bash
touch /home/deploy/.ssh/authorized_keys
```

```bash
chown deploy:deploy /home/deploy/.ssh/authorized_keys
```

```bash
chmod 600 /home/deploy/.ssh/authorized_keys
```

## 7.5 Add your public SSH key

```bash
nano /home/deploy/.ssh/authorized_keys
```

Paste the public key generated in Step 02.

It should be one complete line.

Save and exit.

## 7.6 Verify permissions

```bash
ls -la /home/deploy/.ssh
```

Expected permissions:

```text
drwx------ .ssh
-rw------- authorized_keys
```

## 7.7 Test the deploy user

> [!CAUTION]
> Keep Terminal A open.

💻 LOCAL — OPEN A NEW TERMINAL B

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

🚀 VPS — TERMINAL B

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

Enter the deploy user's password.

Expected:

```text
root
```

### ✅ CHECKPOINT

- [ ] Deploy user exists.
- [ ] SSH key authentication works.
- [ ] Sudo works.
- [ ] Terminal A remains connected.
- [ ] Terminal B is connected as deploy.

All remaining server commands should be executed as `deploy` unless explicitly stated otherwise.

---

# Step 08 — Configure the firewall

🚀 VPS — TERMINAL B

Confirm SSH is listening on port 22:

```bash
sudo ss -ltnp | grep ':22 '
```

If SSH uses a different port, stop and adjust the firewall and connection instructions before proceeding.

Check existing firewall rules:

```bash
sudo ufw status verbose
```

On a fresh VPS, UFW is usually inactive.

Set default incoming policy:

```bash
sudo ufw default deny incoming
```

Set default outgoing policy:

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

Review the configured rules:

```bash
sudo ufw show added
```

Confirm that port 22 is allowed before continuing.

Enable the firewall:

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

22/tcp     ALLOW IN
80/tcp     ALLOW IN
443/tcp    ALLOW IN
```

## Test a new SSH connection

💻 LOCAL — OPEN TERMINAL C

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

Verify:

```bash
sudo whoami
```

Expected:

```text
root
```

Close only Terminal C:

```bash
exit
```

### ✅ CHECKPOINT

- [ ] Firewall is active.
- [ ] SSH still works.
- [ ] Ports 80 and 443 are allowed.
- [ ] Port 5000 is not publicly allowed.
- [ ] Port 27017 is not publicly allowed.
- [ ] Port 6379 is not publicly allowed.

---

# Step 09 — Secure SSH access

🚀 VPS — TERMINAL B

> [!WARNING]
> Do not continue unless the deploy user can connect with an SSH key and run sudo.

## 9.1 Back up SSH configuration

```bash
sudo cp -an /etc/ssh/sshd_config /etc/ssh/sshd_config.original
```

## 9.2 Create SSH security configuration

```bash
sudo nano /etc/ssh/sshd_config.d/00-production.conf
```

📝 FILE

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 5
```

Save and exit.

## 9.3 Validate configuration

```bash
sudo sshd -t
```

Expected result:

```text
No output
```

An error means the configuration must be corrected before continuing.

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

If the effective settings differ, inspect other SSH configuration files before proceeding.

## 9.4 Reload SSH

```bash
sudo sshd -t && sudo systemctl reload ssh
```

## 9.5 Test a completely new connection

💻 LOCAL — OPEN TERMINAL C

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

Verify:

```bash
sudo whoami
```

Expected:

```text
root
```

If this fails, keep Terminals A and B open and use the SSH recovery instructions in Step 42.

If successful, close Terminal C:

```bash
exit
```

Return to Terminal A and close the original root session:

🖥️ ROOT — TERMINAL A

```bash
exit
```

Keep Terminal B connected.

### ✅ CHECKPOINT

- [ ] Root SSH login is disabled.
- [ ] SSH password authentication is disabled.
- [ ] SSH public key authentication works.
- [ ] Deploy user has working sudo access.

---

# Step 10 — Configure Fail2Ban

🚀 VPS

Fail2Ban temporarily blocks IP addresses producing repeated authentication failures.

Create a configuration file:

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

Validate configuration:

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

Verify SSH protection:

```bash
sudo fail2ban-client status sshd
```

### ✅ CHECKPOINT

The SSH jail is active.

---

# Step 11 — Configure automatic security updates

🚀 VPS

Enable automatic security updates:

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Select:

```text
Yes
```

Verify configuration:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Expected settings include:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Check scheduled timers:

```bash
systemctl list-timers apt-daily-upgrade.timer
```

Test automatic upgrades without applying changes:

```bash
sudo unattended-upgrade --dry-run --debug
```

Wait for completion.

Keep automatic reboots disabled unless you have planned for the downtime.

### ✅ CHECKPOINT

Automatic Ubuntu security updates are configured.

Node.js, PM2 and application dependencies still require separate maintenance.

---

# Step 12 — Configure swap memory

🚀 VPS

Swap can help prevent sudden out-of-memory failures during application builds.

It does not replace adequate physical RAM.

Check existing swap:

```bash
swapon --show
```

Check available memory:

```bash
free -h
```

Check available disk space:

```bash
df -h /
```

If sufficient swap already exists, skip to Step 13.

If no swap exists, the server has sufficient disk space and the provider supports swap files, continue.

Verify that `/swapfile` does not already exist:

```bash
ls -l /swapfile
```

A missing file message is expected.

Create a 2 GB swap file:

```bash
sudo fallocate -l 2G /swapfile
```

Restrict permissions:

```bash
sudo chmod 600 /swapfile
```

Create swap:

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

Only after successful activation, make it persistent:

```bash
grep -qE '^/swapfile[[:space:]]' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Validate filesystem configuration:

```bash
sudo findmnt --verify
```

Verify memory:

```bash
free -h
```

### ✅ CHECKPOINT

Approximately 2 GB of swap is available if you created it.

If swap activation fails, do not add it to `/etc/fstab`.

---

# Step 13 — Install Node.js using NVM

🚀 VPS

Confirm the current user:

```bash
whoami
```

Expected:

```text
deploy
```

Do not install NVM as root.

## 13.1 Install NVM

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

Add NVM to your shell configuration:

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

## 13.2 Install Node.js

This guide uses Node.js 22.

Confirm that your application and locked Prisma version support it.

```bash
nvm install 22
```

```bash
nvm use 22
```

Set the installed version as default:

```bash
nvm alias default "$(node -v)"
```

Verify:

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

### ✅ CHECKPOINT

- [ ] NVM is installed.
- [ ] Node.js is installed.
- [ ] npm is installed.
- [ ] Node.js runs under the deploy user.

---

# Step 14 — Install PM2

🚀 VPS

PM2 keeps your application running and restarts it after unexpected crashes.

Install PM2:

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

The process list should initially be empty.

> Do not use `sudo npm install -g pm2` when using NVM.

## Verify a fresh login

💻 LOCAL — NEW TERMINAL

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes deploy@VPS_IPV4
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

Close this test connection:

```bash
exit
```

Return to Terminal B.

### ✅ CHECKPOINT

Node.js, npm and PM2 work after a fresh SSH login.

---

# Step 15 — Configure GitHub SSH access

🚀 VPS

Create a separate SSH key for GitHub.

This key is independent from the SSH key used to access your VPS.

## 15.1 Generate a GitHub deployment key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_api -C "production-read-only"
```

For unattended read-only repository access, press Enter twice to leave the passphrase empty.

Do not overwrite an existing key.

Display the public key:

```bash
cat ~/.ssh/github_api.pub
```

Copy the entire output.

## 15.2 Add the key to GitHub

🌐 GITHUB DASHBOARD

Navigate to:

```text
GitHub
→ Repository
→ Settings
→ Deploy keys
→ Add deploy key
```

Enter:

```text
Title: Production VPS
Key: Paste the public key
```

Leave this option unchecked:

```text
Allow write access
```

Click:

```text
Add key
```

If your organization disables deploy keys, obtain an approved read-only repository credential.

## 15.3 Configure SSH

🚀 VPS

```bash
nano ~/.ssh/config
```

📝 FILE

Add the following configuration:

```text
Host github-api
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_api
    IdentitiesOnly yes
```

Save and exit.

Restrict permissions:

```bash
chmod 600 ~/.ssh/config
```

```bash
chmod 600 ~/.ssh/github_api
```

## 15.4 Test GitHub access

```bash
git ls-remote --exit-code github-api:REPO_SLUG.git refs/heads/DEPLOY_BRANCH
```

On first connection, compare the displayed SSH host fingerprint against GitHub's official fingerprints:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

Accept only if the fingerprint matches.

Expected output:

```text
COMMIT_HASH    refs/heads/DEPLOY_BRANCH
```

### ✅ CHECKPOINT

Your VPS can read the correct GitHub repository and deployment branch.

---

# PART 2 — DATABASE AND APPLICATION SETUP

---

# Step 16 — Configure MongoDB

> [!IMPORTANT]
> Choose exactly one of the following options.
>
> - Option A — MongoDB Atlas
> - Option B — Self-hosted MongoDB
>
> Do not install both unless your application specifically requires both.

| Feature | MongoDB Atlas | Self-hosted MongoDB |
|---|---|---|
| Maintenance | Managed | Your responsibility |
| Server resources | Separate | Uses VPS resources |
| Backups | Depends on cluster tier | Configure manually |
| Replica set | Managed | Configure manually |
| High availability | Depends on deployment | Single VPS has no failover |

---

## Option A — MongoDB Atlas

<details>
<summary>Click to expand MongoDB Atlas instructions</summary>

🌐 MONGODB ATLAS DASHBOARD

### A.1 Create a cluster

Open:

https://cloud.mongodb.com/

Create a project and a cluster supporting transactions.

Choose a region close to your VPS.

### A.2 Create a database user

Navigate to:

```text
Security
→ Database Access
→ Add New Database User
```

Create:

```text
Username: appUser
Password: Generate a unique strong password
```

Grant the user:

```text
readWrite on my_database
```

Avoid granting administrative privileges to your application.

Save the password securely.

### A.3 Configure network access

Navigate to:

```text
Security
→ Network Access
→ Add IP Address
```

Add your VPS's actual outbound IPv4 address.

For a VPS with direct public IPv4, this is generally:

```text
VPS_IPV4/32
```

Confirm with your provider if outbound traffic uses NAT.

Do not allow:

```text
0.0.0.0/0
```

### A.4 Obtain the connection string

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

Use the exact hostname and connection options supplied by Atlas.

Encode special characters in the username and password correctly.

A randomly generated hexadecimal password avoids URL encoding complications.

Save the completed URI in your password manager.

### A.5 Configure Atlas backups

Enable backups on a supported cluster tier.

Configure retention and verify that restoration to a separate cluster is supported.

### ✅ CHECKPOINT

- [ ] Cluster is running.
- [ ] Database user exists.
- [ ] VPS outbound IP is authorized.
- [ ] Connection string is saved.
- [ ] Backup strategy is configured.

Continue to Step 17.

</details>

---

## Option B — Self-hosted MongoDB 8.0

<details>
<summary>Click to expand complete self-hosted MongoDB instructions</summary>

🚀 VPS

Prisma's MongoDB connector requires replica set support for operations involving transactions.

This guide configures a single-member replica set.

A single-member replica set does not provide automatic failover or protection against VPS loss.

### B.1 Verify CPU compatibility

```bash
dpkg --print-architecture
```

```bash
lscpu | grep -E 'Architecture|avx'
```

On x86_64, verify AVX support.

If AVX is unavailable, use a compatible VPS or MongoDB Atlas.

### B.2 Download MongoDB signing key

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc -o ~/mongo-8.asc
```

Inspect the fingerprint:

```bash
gpg --show-keys --fingerprint ~/mongo-8.asc
```

Expected MongoDB 8.0 signing key fingerprint at the time this guide was prepared:

```text
4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05
```

Verify against the official MongoDB installation documentation.

Stop if the fingerprint unexpectedly differs.

### B.3 Install the signing key

```bash
gpg --dearmor < ~/mongo-8.asc | sudo tee /usr/share/keyrings/mongodb-server-8.0.gpg >/dev/null
```

```bash
sudo chmod 644 /usr/share/keyrings/mongodb-server-8.0.gpg
```

### B.4 Add the MongoDB repository

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Update package information:

```bash
sudo apt update
```

### B.5 Install MongoDB

```bash
sudo apt install -y mongodb-org
```

Verify installation:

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

### B.6 Stop MongoDB before configuring it

```bash
sudo systemctl stop mongod
```

### B.7 Back up the default configuration

```bash
sudo cp -an /etc/mongod.conf /etc/mongod.conf.original
```

### B.8 Generate the replica set keyfile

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

Expected permissions:

```text
-r-------- mongodb mongodb
```

Never regenerate an existing replica set keyfile without a planned key rotation procedure.

### B.9 Configure MongoDB

```bash
sudo nano /etc/mongod.conf
```

Locate the existing `net` section.

Make sure it looks like:

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
```

Locate or add the security section:

```yaml
security:
  authorization: enabled
  keyFile: /etc/mongodb-keyfile
```

Locate or add the replication section:

```yaml
replication:
  replSetName: rs0
```

Important:

- Preserve existing storage and logging sections.
- Do not duplicate top-level YAML keys.
- Uncomment existing sections where appropriate.
- Use spaces instead of tabs.
- Never bind MongoDB publicly.

Save and exit.

### B.10 Enable and start MongoDB

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now mongod
```

Check status:

```bash
sudo systemctl is-active mongod
```

Expected:

```text
active
```

Verify the listening address:

```bash
sudo ss -ltnp | grep 27017
```

Expected:

```text
127.0.0.1:27017
```

If MongoDB fails to start, inspect:

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

```bash
sudo tail -100 /var/log/mongodb/mongod.log
```

Do not continue until MongoDB is running correctly.

### B.11 Initialize the replica set

Open MongoDB shell:

```bash
mongosh --host 127.0.0.1
```

🍃 MONGOSH

Run the following exactly once on this new MongoDB installation:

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

Wait several seconds.

Check primary status:

```javascript
db.hello().isWritablePrimary
```

Expected:

```text
true
```

If false, wait and repeat only the primary-status check.

Do not repeat `rs.initiate()`.

### B.12 Prepare database passwords

Using your password manager, generate three different passwords.

| Account | Purpose |
|---|---|
| siteAdmin | Database administration |
| appUser | Application database access |
| backupUser | Database backups |

Use unique 64-character random hexadecimal passwords where possible.

Store them securely.

### B.13 Create the first administrator

🍃 MONGOSH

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

Enter the administrator password when prompted.

Expected result includes:

```text
ok: 1
```

Authenticate:

```javascript
db.auth("siteAdmin", passwordPrompt())
```

Enter the administrator password.

Verify replica set status:

```javascript
rs.status()
```

Expected state:

```text
PRIMARY
```

### B.14 Create application database user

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

### B.15 Create backup user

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

Verify users:

```javascript
db.getUsers()
```

Expected users include:

```text
appUser
backupUser
```

Exit MongoDB:

```javascript
exit
```

### B.16 Test authenticated access

🚀 VPS

```bash
mongosh 'mongodb://127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0' -u appUser --eval 'db.getCollectionNames()' -p
```

Enter the application user's password.

An empty collection list is expected for a new database.

### B.17 Prepare the application connection string

Save the following format in your password manager:

```text
mongodb://appUser:YOUR_APP_PASSWORD@127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0
```

Replace `YOUR_APP_PASSWORD` with the actual application user password.

Do not use the administrator password.

### ✅ CHECKPOINT

- [ ] MongoDB is installed.
- [ ] MongoDB starts automatically.
- [ ] MongoDB listens only on localhost.
- [ ] Authentication is enabled.
- [ ] Replica set is initialized.
- [ ] Replica set is PRIMARY.
- [ ] Administrator exists.
- [ ] Application user exists.
- [ ] Backup user exists.
- [ ] Authenticated connection works.

Continue to Step 17.

</details>

---

# Step 17 — Install Redis

⚠️ OPTIONAL

Complete this step if your application uses Redis, BullMQ, background queues or Redis-based caching.

Otherwise, continue directly to Step 18.

<details>
<summary>Click to expand Redis installation instructions</summary>

🚀 VPS

Install Redis:

```bash
sudo apt install -y redis-server
```

Back up configuration:

```bash
sudo cp -an /etc/redis/redis.conf /etc/redis/redis.conf.original
```

Edit configuration:

```bash
sudo nano /etc/redis/redis.conf
```

Find and update the existing directives.

📝 FILE

```text
bind 127.0.0.1
protected-mode yes
supervised systemd
```

For BullMQ and persistent jobs, configure:

```text
appendonly yes
appendfsync everysec
maxmemory-policy noeviction
```

Do not duplicate configuration directives unnecessarily.

Save and exit.

Enable Redis:

```bash
sudo systemctl enable redis-server
```

Restart Redis:

```bash
sudo systemctl restart redis-server
```

Verify status:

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

For BullMQ, expected:

```text
noeviction
```

Verify the listening address:

```bash
sudo ss -ltnp | grep 6379
```

Expected:

```text
127.0.0.1:6379
```

This configuration assumes a dedicated VPS with trusted local users.

For shared machines, configure Redis ACL authentication and update every application client accordingly.

Monitor Redis memory and disk usage.

Append-only persistence can still lose recent writes during failures.

### ✅ CHECKPOINT

- [ ] Redis is active.
- [ ] Redis responds with PONG.
- [ ] Redis listens only on localhost.
- [ ] BullMQ memory policy is configured if required.

</details>

---

# Step 18 — Clone the GitHub repository

🚀 VPS

## 18.1 Create the application directory structure

```bash
install -d -m 700 ~/app
```

```bash
install -d -m 700 ~/app/releases
```

```bash
install -d -m 700 ~/app/shared
```

The directory structure will be:

```text
/home/deploy/app/
├── source/
├── releases/
└── shared/
    └── .env
```

The source directory stores your Git repository.

Each deployment receives a separate release directory.

The shared directory stores persistent configuration outside the releases.

## 18.2 Clone the repository

```bash
git clone --branch DEPLOY_BRANCH --single-branch github-api:REPO_SLUG.git ~/app/source
```

Enter the repository:

```bash
cd ~/app/source
```

Verify:

```bash
pwd
```

Expected:

```text
/home/deploy/app/source
```

Check Git status:

```bash
git status
```

Check current branch:

```bash
git branch --show-current
```

Check the latest commit:

```bash
git log -1 --oneline
```

List files:

```bash
ls -la
```

### ✅ CHECKPOINT

The correct repository and production branch have been cloned.

---

# Step 19 — Inspect the application

🚀 VPS

Make sure you are inside the repository:

```bash
cd ~/app/source
```

Inspect package.json:

```bash
cat package.json
```

Check:

- Node.js engine requirements
- Production start script
- Build script
- Prisma dependency
- Prisma Client dependency
- Package manager
- Installation scripts
- Background worker scripts

Check lockfiles:

```bash
ls -1 package-lock.json pnpm-lock.yaml yarn.lock 2>/dev/null
```

Identify your package manager.

| Lockfile | Package manager |
|---|---|
| package-lock.json | npm |
| pnpm-lock.yaml | pnpm |
| yarn.lock | Yarn |

Your project should have one intended lockfile.

Check Prisma schema:

```bash
ls -la prisma
```

Inspect schema:

```bash
cat prisma/schema.prisma
```

For a conventional Prisma MongoDB project, the datasource resembles:

```prisma
datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}
```

Use the configuration format required by your installed Prisma version.

Check environment examples:

```bash
ls -la .env*
```

If an example file exists:

```bash
cat .env.example
```

Verify production environment files are not tracked:

```bash
git ls-files '.env' '.env.production' '.env.local'
```

Expected result:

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

If secrets have been committed, stop, rotate them and correct the repository before continuing.

Review all installation and build scripts for unexpected database changes.

### ✅ CHECKPOINT

- [ ] Package manager is identified.
- [ ] Build command is known.
- [ ] Entry point is confirmed.
- [ ] Required environment variables are known.
- [ ] Prisma supports MongoDB.
- [ ] Production credentials are excluded from Git.

---

# Step 20 — Configure production environment variables

🚀 VPS

## 20.1 Create a protected environment file

```bash
umask 077
```

```bash
touch ~/app/shared/.env
```

```bash
chmod 600 ~/app/shared/.env
```

## 20.2 Generate application secrets

Generate independent secrets using a password manager.

Alternatively, generate a secret on your VPS:

```bash
openssl rand -hex 64
```

Copy the generated value into your password manager.

Generate a separate value for every independent signing or encryption secret.

Never reuse your database password as your JWT secret.

## 20.3 Edit the environment file

```bash
nano ~/app/shared/.env
```

📝 FILE

The following is an example template.

Use the exact environment variable names required by your application.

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

For MongoDB Atlas, replace the entire `DATABASE_URL` value with the completed Atlas connection string from Step 16.

For applications without Redis, remove unused Redis variables.

Add all additional required variables, such as:

```text
Frontend URL
CORS origins
Email provider credentials
Cloud storage credentials
Payment provider credentials
OAuth redirect URLs
Webhook signing secrets
```

Do not leave placeholder credentials.

Use simple `KEY=value` formatting compatible with Node.js and Prisma.

Save and exit.

## 20.4 Verify permissions

```bash
stat -c '%a %U' ~/app/shared/.env
```

Expected:

```text
600 deploy
```

## 20.5 Check for unchanged example values

```bash
if grep -qE 'CHANGE_ME|YOUR_APP_PASSWORD|YOUR_CLUSTER_HOST' ~/app/shared/.env; then
  echo "ERROR: Replace remaining placeholders"
else
  echo "No known placeholders found"
fi
```

## 20.6 Verify Node.js can load the configuration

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

### ✅ CHECKPOINT

- [ ] Environment file exists.
- [ ] Permissions are restricted.
- [ ] Production database URL is correct.
- [ ] Application secrets are configured.
- [ ] No placeholder passwords remain.
- [ ] An encrypted recovery copy exists in your password manager.

---

# Step 21 — Prepare a release and install dependencies

🚀 VPS

This deployment strategy keeps every application release in a separate directory.

A failed build will leave the previous running release untouched.

## 21.1 Create the release preparation script

Copy the entire block, including the final `EOF`.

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
  echo "Unexpected .env file found"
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

Make it executable:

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

## 21.2 Create the first release

```bash
~/app/prepare
```

Verify the displayed commit is the intended GitHub commit.

Enter the release directory:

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

Verify the environment file link:

```bash
ls -l .env
```

Expected target:

```text
/home/deploy/app/shared/.env
```

## 21.3 Create the dependency installation script

The following helper automatically identifies npm, pnpm or Yarn.

It expects exactly one lockfile.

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
  echo "ERROR: Expected exactly one package lockfile"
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

echo "Dependencies installed successfully"
EOF
```

Make the script executable:

```bash
chmod 700 ~/app/install-dependencies
```

Validate:

```bash
bash -n ~/app/install-dependencies
```

For pnpm or Yarn projects, ensure that `package.json` specifies the package manager version and Corepack is available.

This guide assumes a conventional `node_modules` installation.

## 21.4 Install dependencies

```bash
~/app/install-dependencies
```

Wait until installation finishes.

Do not install only production dependencies yet.

TypeScript and Prisma CLI are commonly development dependencies required for building.

### ✅ CHECKPOINT

- [ ] Release directory exists.
- [ ] Correct Git commit is checked out.
- [ ] Environment file is linked.
- [ ] Dependencies installed successfully.
- [ ] There are no unresolved installation errors.

---

# Step 22 — Configure Prisma

🚀 VPS

Enter the candidate release:

```bash
cd "$(cat ~/app/candidate)"
```

## 22.1 Verify Prisma installation

```bash
./node_modules/.bin/prisma -v
```

Confirm that Prisma CLI and Prisma Client match the intended project versions.

## 22.2 Validate the schema

```bash
./node_modules/.bin/prisma validate
```

Expected output indicates that the schema is valid.

## 22.3 Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

Expected output indicates that Prisma Client was generated successfully.

## 22.4 Verify the database destination

```bash
node --env-file=.env -e '
const url = new URL(process.env.DATABASE_URL);
console.log("Database host:", url.hostname);
console.log("Database name:", url.pathname);
'
```

For local MongoDB, expected:

```text
Database host: 127.0.0.1
Database name: /my_database
```

For Atlas, expect your actual Atlas hostname.

> [!CAUTION]
> Confirm that the target is your intended new application database.
>
> Stop if the connection points to an existing production database or an unfamiliar host.

## 22.5 Initialize the database

For a confirmed new, empty MongoDB database:

```bash
./node_modules/.bin/prisma db push
```

Review any proposed changes.

Expected output indicates that the database is synchronized with your Prisma schema.

Do not accept unexpected data-loss warnings.

### Important Prisma MongoDB rules

Do not use the following relational migration commands for MongoDB:

```text
prisma migrate dev
prisma migrate deploy
prisma migrate reset
```

Avoid forcing schema changes using:

```text
--accept-data-loss
--force-reset
```

Future schema changes require a verified backup and a separate review.

### ✅ CHECKPOINT

- [ ] Prisma CLI is available.
- [ ] Schema validation succeeds.
- [ ] Prisma Client generation succeeds.
- [ ] Database connection works.
- [ ] Initial database indexes and collections are configured.

---

# Step 23 — Build the application

🚀 VPS

## 23.1 Create a reusable build script

```bash
cat > ~/app/build <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

cd "$(cat "$HOME/app/candidate")"

[[ "$PWD" == "$HOME/app/releases/"* ]]

test -r .env
test -x ./node_modules/.bin/prisma

./node_modules/.bin/prisma validate
./node_modules/.bin/prisma generate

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

Make it executable:

```bash
chmod 700 ~/app/build
```

Validate:

```bash
bash -n ~/app/build
```

## 23.2 Build

```bash
~/app/build
```

Expected final output:

```text
BUILD SUCCESSFUL
```

## 23.3 Verify compiled files

```bash
cd "$(cat ~/app/candidate)"
```

```bash
ls -lh ENTRY_FILE
```

If the expected file is missing, inspect your compiled output:

```bash
find dist -type f -name "*.js" | head -30
```

Correct the entry path in your application configuration and deployment scripts before proceeding.

### ✅ CHECKPOINT

- [ ] No TypeScript errors.
- [ ] Prisma Client generated successfully.
- [ ] Build completed.
- [ ] Compiled production entry file exists.

---

# Step 24 — Start the application with PM2

🚀 VPS

## 24.1 Create an application activation script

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

echo "Application start requested"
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

## 24.2 Start the application

```bash
~/app/activate "$(cat ~/app/candidate)"
```

Wait a few seconds.

Check status:

```bash
pm2 status
```

Expected:

```text
my-api    online
```

## 24.3 Check logs

```bash
pm2 logs my-api --lines 50 --nostream
```

Check for:

- Database connection errors
- Missing environment variables
- Redis connection failures
- Port conflicts
- Unhandled exceptions
- Repeated restarts

## 24.4 Verify listening address

```bash
sudo ss -ltnp | grep ':5000 '
```

Expected:

```text
127.0.0.1:5000
```

If the application listens on `0.0.0.0:5000` or `[::]:5000`, correct the application listener before continuing.

## 24.5 Test the application locally

```bash
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

Example body:

```json
{
  "success": true,
  "message": "API is running"
}
```

Wait approximately 15 seconds.

Check PM2 again:

```bash
pm2 status
```

Confirm that the restart count is stable.

## 24.6 Record the active release

Only after successful health checks:

```bash
cp ~/app/candidate ~/app/live
```

Verify:

```bash
cat ~/app/live
```

### ✅ CHECKPOINT

- [ ] Application is online.
- [ ] Restart count is stable.
- [ ] Application listens on localhost.
- [ ] Health endpoint returns HTTP 200.
- [ ] Live release path is recorded.

---

# Step 25 — Configure background workers

⚠️ OPTIONAL

If your application does not use separate background workers, continue to Step 26.

<details>
<summary>Click to expand BullMQ worker instructions</summary>

🚀 VPS

Verify Redis:

```bash
redis-cli ping
```

Expected:

```text
PONG
```

Set the current release directory:

```bash
dir=$(cat ~/app/live)
```

Set the actual compiled worker path:

```bash
worker=dist/workers/reminder.worker.js
```

Verify the file exists:

```bash
ls -lh "$dir/$worker"
```

Start the worker:

```bash
pm2 start "$dir/$worker" \
  --name my-api-worker \
  --cwd "$dir" \
  --node-args="--env-file=$HOME/app/shared/.env" \
  --time \
  --restart-delay 3000
```

Check status:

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

- Worker is connected to Redis.
- Queue name matches the producer.
- Queue prefix matches the producer.
- A harmless test job completes successfully.
- The worker does not repeatedly restart.

Implement graceful shutdown and safe job retries in your application.

For additional workers, use unique PM2 names and their corresponding compiled entry files.

### ✅ CHECKPOINT

The background worker is running and processing jobs correctly.

</details>

---

# Step 26 — Configure PM2 automatic startup

🚀 VPS

PM2 must restart your application automatically when the VPS reboots.

## 26.1 Generate startup configuration

```bash
pm2 startup systemd
```

PM2 will display a generated command beginning with something similar to:

```text
sudo env PATH=...
```

The command will contain your actual Node.js installation path.

## 26.2 Execute the generated command

Copy the complete command printed by PM2.

Confirm that it references:

```text
-u deploy --hp /home/deploy
```

Paste the generated command into the VPS terminal.

Do not manually copy an example Node.js version from another guide.

## 26.3 Save PM2 processes

```bash
pm2 save
```

## 26.4 Verify startup service

```bash
sudo systemctl is-enabled pm2-deploy
```

Expected:

```text
enabled
```

Check saved process information:

```bash
ls -lh ~/.pm2/dump.pm2
```

### ✅ CHECKPOINT

PM2 is configured to restore saved processes after reboot.

---

# Step 27 — Configure log rotation

🚀 VPS

Without log rotation, application logs can eventually fill the server disk.

Install PM2 log rotation:

```bash
pm2 install pm2-logrotate
```

Configure maximum file size:

```bash
pm2 set pm2-logrotate:max_size 10M
```

Keep seven rotated log files:

```bash
pm2 set pm2-logrotate:retain 7
```

Enable compression:

```bash
pm2 set pm2-logrotate:compress true
```

Configure daily rotation:

```bash
pm2 set pm2-logrotate:rotateInterval '0 0 * * *'
```

Check status:

```bash
pm2 status
```

Save configuration:

```bash
pm2 save
```

Check disk usage:

```bash
du -sh ~/.pm2/logs
```

Never log passwords, authorization headers, payment information or sensitive user data.

### ✅ CHECKPOINT

PM2 log rotation is installed and running.

---

# PART 3 — DOMAIN AND HTTPS

---

# Step 28 — Install Nginx

🚀 VPS

Update packages:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install -y nginx
```

Enable Nginx:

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

# Step 29 — Configure Nginx reverse proxy

🚀 VPS

## 29.1 Verify DNS

```bash
dig +short A API_HOSTNAME @1.1.1.1
```

```bash
dig +short A API_HOSTNAME @8.8.8.8
```

Both should return:

```text
VPS_IPV4
```

Check IPv6:

```bash
dig +short AAAA API_HOSTNAME
```

For this IPv4-only deployment, no result is expected.

If DNS is incorrect, fix it before continuing.

## 29.2 Create the Nginx configuration

Initially expose only the health endpoint over HTTP.

```bash
sudo nano /etc/nginx/sites-available/my-api
```

📝 FILE

Paste:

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

## 29.3 Enable the application site

```bash
sudo ln -s /etc/nginx/sites-available/my-api /etc/nginx/sites-enabled/my-api
```

## 29.4 Validate configuration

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

## 29.5 Test local Nginx routing

```bash
curl -i -H "Host: API_HOSTNAME" http://127.0.0.1/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

## 29.6 Test public HTTP routing

💻 LOCAL — NEW TERMINAL

```bash
curl -i --max-time 15 http://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

You may also visit:

```text
http://API_HOSTNAME/HEALTH_ROUTE
```

Do not submit passwords or application credentials over HTTP.

### ✅ CHECKPOINT

- [ ] DNS resolves correctly.
- [ ] Nginx configuration is valid.
- [ ] Nginx reaches Node.js.
- [ ] Public health endpoint works.
- [ ] Application routes remain restricted until HTTPS is configured.

---

# Step 30 — Install SSL certificates

🚀 VPS

## 30.1 Install Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
```

Verify:

```bash
certbot --version
```

## 30.2 Back up the working Nginx configuration

```bash
sudo cp -an /etc/nginx/sites-available/my-api /root/my-api.before-tls
```

## 30.3 Request the SSL certificate

```bash
sudo certbot --nginx -d API_HOSTNAME --email CERT_EMAIL --redirect
```

Review and accept the Let's Encrypt terms when prompted.

Certbot will request a certificate and configure HTTPS.

Expected output indicates that the certificate was successfully obtained.

## 30.4 Verify certificate installation

```bash
sudo certbot certificates
```

Validate Nginx:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

## 30.5 Test HTTPS

💻 LOCAL

```bash
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
HTTP/1.1 200 OK
```

HTTP/2 200 is also valid.

Test HTTP redirection:

```bash
curl -I http://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
301 Moved Permanently
```

A permanent HTTP 308 redirect is also acceptable.

## 30.6 Enable the entire API over HTTPS

🚀 VPS

Before opening the application, verify production authentication, permissions, CORS and secure cookie settings.

Back up the HTTPS configuration:

```bash
sudo cp -an /etc/nginx/sites-available/my-api /root/my-api.health-only
```

Open the configuration:

```bash
sudo nano /etc/nginx/sites-available/my-api
```

Find the following section inside the HTTPS server block:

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

Keep all the existing proxy settings below this line.

Keep Certbot's certificate paths, HTTPS settings and redirect configuration unchanged.

Save and exit.

Validate and reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 30.7 Test the complete API

💻 LOCAL

```bash
curl -i https://API_HOSTNAME/HEALTH_ROUTE
```

Test your actual API endpoints using your frontend, browser or API client.

Verify that protected endpoints reject unauthorized requests.

### ✅ CHECKPOINT

- [ ] SSL certificate is installed.
- [ ] HTTPS works.
- [ ] HTTP redirects to HTTPS.
- [ ] The complete API is reachable.
- [ ] Protected endpoints enforce authentication.

---

# Step 31 — Verify automatic SSL renewal

🚀 VPS

Enable the Certbot timer:

```bash
sudo systemctl enable --now certbot.timer
```

Verify timer:

```bash
systemctl list-timers certbot.timer
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

Expected output indicates successful simulated renewal.

Check certificates:

```bash
sudo certbot certificates
```

Keep port 80 available for HTTP redirects and certificate validation.

Configure an independent certificate-expiration alert.

### ✅ CHECKPOINT

Automatic certificate renewal is configured and the dry run succeeds.

---

# PART 4 — PRODUCTION READINESS

---

# Step 32 — Configure database backups

> [!CAUTION]
> Do not accept real production data without a tested backup and recovery strategy.

First, create a harmless test record through your application.

Read it back and record its collection name and identifier.

You will verify this record during the restoration test.

## Option A — MongoDB Atlas

<details>
<summary>Click to expand Atlas backup instructions</summary>

🌐 MONGODB ATLAS DASHBOARD

Navigate to your cluster's Backup section.

Verify:

- [ ] Backups are enabled.
- [ ] A successful backup has completed.
- [ ] Backup retention is configured.
- [ ] Backup frequency matches your recovery requirements.
- [ ] Restore permissions are available.

Create an on-demand snapshot if supported.

Continue to Step 33, Option A.

</details>

## Option B — Self-hosted MongoDB

<details>
<summary>Click to expand automated MongoDB backup instructions</summary>

🚀 VPS

The following backup procedure dumps `my_database`.

It does not back up database users, Redis, uploaded files or application configuration.

For a consistent backup involving related writes across multiple collections, pause writers and workers during the backup or use a suitable consistent snapshot strategy.

### B.1 Create a protected backup directory

```bash
mkdir -p ~/backups
```

```bash
chmod 700 ~/backups
```

### B.2 Create protected backup credentials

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

Replace `CHANGE_ME` with the actual `backupUser` password.

Save and exit.

### B.3 Create the automatic backup script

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

echo "Backup completed successfully"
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

### B.4 Run the first backup

```bash
~/app/backup
```

Expected:

```text
Backup completed successfully
```

Verify:

```bash
ls -lh ~/backups
```

Ensure the dump includes your test collection and records.

### B.5 Create a systemd backup service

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

### B.6 Create a daily backup timer

```bash
sudo nano /etc/systemd/system/api-backup.timer
```

📝 FILE

```ini
[Unit]
Description=Daily Application Database Backup

[Timer]
OnCalendar=*-*-* 02:15:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
```

Save and exit.

### B.7 Enable the timer

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now api-backup.timer
```

Test the service:

```bash
sudo systemctl start api-backup.service
```

Check logs:

```bash
sudo journalctl -u api-backup.service -n 30 --no-pager
```

Verify the timer:

```bash
systemctl list-timers api-backup.timer
```

Expected:

```text
A future scheduled execution time
```

The backup now runs daily at 02:15 UTC.

Choose a quiet period appropriate for your application.

### ✅ CHECKPOINT

- [ ] Manual backup succeeds.
- [ ] Automatic backup service succeeds.
- [ ] Backup timer is enabled.
- [ ] Backup files exist.
- [ ] Backup credentials are protected.

</details>

---

# Step 33 — Test database restoration

A backup is only useful if it can be restored.

## Option A — MongoDB Atlas

<details>
<summary>Click to expand Atlas restore verification</summary>

🌐 MONGODB ATLAS DASHBOARD

1. Open your latest successful snapshot.
2. Restore it to a separate test cluster.
3. Wait for restoration to finish.
4. Connect an isolated application or database client.
5. Verify the test record created in Step 32.
6. Verify important collections and indexes.
7. Record the recovery time.

Do not overwrite your production cluster during a restoration test.

Check potential charges before creating additional Atlas resources.

</details>

## Option B — Self-hosted MongoDB

<details>
<summary>Click to expand local restoration verification</summary>

🚀 VPS

Prefer a separate recovery server when available.

For an initial rehearsal, the following commands restore into a separate database on the same VPS.

Verify sufficient free disk space:

```bash
df -h /
```

Find the latest completed backup:

```bash
archive=$(ls -1t "$HOME"/backups/my_database-*.gz | head -1)
```

Print the selected archive:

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

The database name must begin with:

```text
restore_
```

Run the restoration:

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

Expected output indicates successful document restoration with zero failed documents.

Inspect restored collections:

```bash
mongosh "mongodb://127.0.0.1:27017/$drill?authSource=admin" \
  -u siteAdmin \
  --eval 'for (const c of db.getCollectionNames()) print(c, db.getCollection(c).countDocuments(), db.getCollection(c).getIndexes().length)' \
  -p
```

Verify the database contains the expected collection names, counts and indexes.

Open the restored database:

```bash
mongosh "mongodb://127.0.0.1:27017/$drill?authSource=admin" -u siteAdmin -p
```

🍃 MONGOSH

Confirm the selected database:

```javascript
db.getName()
```

Confirm the test record from Step 32.

Example for a MongoDB ObjectId:

```javascript
db.getCollection("COLLECTION_NAME").findOne({
  _id: ObjectId("TEST_ID")
})
```

Replace `COLLECTION_NAME` and `TEST_ID` with the actual values.

If your application uses string identifiers, use the appropriate string value instead of `ObjectId()`.

Exit:

```javascript
exit
```

Never use `--drop` against your live application database during a restoration drill.

Remove test data only after independently confirming the exact restoration database name.

### ✅ CHECKPOINT

- [ ] Restoration completed successfully.
- [ ] Zero failed documents.
- [ ] Expected collections exist.
- [ ] Expected indexes exist.
- [ ] The known test record was recovered.

</details>

---

# Step 34 — Configure off-server backups

> [!WARNING]
> Backups stored only on the VPS will be lost if the VPS disk fails or the server is deleted.

## 34.1 Download a backup to your computer

For self-hosted MongoDB:

💻 LOCAL

```bash
mkdir -p ~/vps-backups
```

```bash
chmod 700 ~/vps-backups
```

Download completed backups:

```bash
scp -i ~/.ssh/vps_prod 'deploy@VPS_IPV4:/home/deploy/backups/*.gz' ~/vps-backups/
```

Verify:

```bash
ls -lh ~/vps-backups
```

Store these files on an encrypted device.

This manual copy provides an immediate off-server backup.

## 34.2 Configure automated remote backups

Choose an appropriate backup service.

Examples:

- Encrypted object storage
- A separate backup VPS
- Provider-managed backups
- A managed database backup service
- An encrypted remote backup repository

Configure scheduled off-server transfers using the selected service's supported backup client.

Verify that a completed remote backup exists.

Test restoring from the remote copy.

## 34.3 Recommended backup retention

| Frequency | Retention example |
|---|---|
| Daily | 7 days |
| Weekly | 4 weeks |
| Monthly | 3 months |

Adjust retention to your business and recovery requirements.

The local backup script in Step 32 does not automatically delete old backups.

Monitor disk usage and implement retention only after verifying remote backup recovery.

## 34.4 Back up additional data

Remember to protect:

- [ ] Production environment variables
- [ ] Database credentials
- [ ] MongoDB replica set keyfile
- [ ] Uploaded files
- [ ] Persistent application data
- [ ] Redis persistent data if required
- [ ] Nginx configuration
- [ ] Deployment scripts
- [ ] Provider recovery credentials

Store sensitive configuration separately in encrypted storage.

### ✅ CHECKPOINT

- [ ] At least one verified backup exists outside the VPS.
- [ ] Automatic remote backups are configured.
- [ ] Restoration has been tested.
- [ ] Backup retention is defined.
- [ ] Backup failures and disk usage are monitored.

---

# Step 35 — Perform a complete reboot test

🚀 VPS

This is one of the most important deployment checks.

Perform it before inviting real users.

## 35.1 Save PM2 processes

```bash
pm2 save
```

## 35.2 Verify enabled services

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

Each required service should report:

```text
enabled
```

## 35.3 Reboot the server

Confirm that your VPS provider recovery console remains accessible.

```bash
sudo reboot
```

Your SSH connection will disconnect.

Wait until the VPS has restarted.

## 35.4 Reconnect

💻 LOCAL

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes deploy@VPS_IPV4
```

## 35.5 Verify services after reboot

🚀 VPS

Check Nginx:

```bash
systemctl is-active nginx
```

Check PM2 startup:

```bash
systemctl is-active pm2-deploy
```

Both should return:

```text
active
```

Check failed services:

```bash
systemctl --failed
```

Check PM2:

```bash
pm2 status
```

Expected:

```text
my-api    online
```

If using a worker:

```text
my-api-worker    online
```

If using self-hosted MongoDB:

```bash
systemctl is-active mongod
```

If using Redis:

```bash
redis-cli ping
```

Expected:

```text
PONG
```

Check firewall:

```bash
sudo ufw status verbose
```

Verify listening addresses:

```bash
sudo ss -ltnp
```

Check application:

```bash
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

Check backup timer if configured:

```bash
systemctl list-timers api-backup.timer
```

## 35.6 Verify public HTTPS access

💻 LOCAL

```bash
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

Expected:

```text
HTTP 200
```

Log in to your application and verify the test record created earlier still exists.

### ✅ CHECKPOINT

The complete application stack automatically recovers after a server reboot.

---

# Step 36 — Complete final production verification

## Operating system

- [ ] Ubuntu 24.04 LTS is installed.
- [ ] Security updates are configured.
- [ ] Disk space is sufficient.
- [ ] Memory usage is acceptable.
- [ ] Swap is configured if required.
- [ ] Server time is correct.

## SSH and security

- [ ] Root SSH login is disabled.
- [ ] Password-based SSH login is disabled.
- [ ] SSH keys work.
- [ ] Deploy user has sudo access.
- [ ] UFW is active.
- [ ] Fail2Ban is active.
- [ ] Provider recovery console is available.

## Application

- [ ] Correct GitHub commit is deployed.
- [ ] Dependencies installed successfully.
- [ ] Prisma Client is generated.
- [ ] Production build succeeded.
- [ ] PM2 process is online.
- [ ] Restart count is stable.
- [ ] Environment variables are protected.
- [ ] Application listens on localhost.
- [ ] Health endpoint returns HTTP 200.

## Database

- [ ] Database authentication works.
- [ ] Application uses a restricted database account.
- [ ] Replica set is operational if self-hosted.
- [ ] Database is not publicly exposed.
- [ ] A test record can be created.
- [ ] A test record can be read.
- [ ] A test record can be updated.
- [ ] A test record can be deleted.

## Redis and workers

- [ ] Redis responds to PING if required.
- [ ] Redis is restricted to localhost.
- [ ] Worker processes are online.
- [ ] Queue jobs execute successfully.
- [ ] Failed jobs are monitored.

## Domain and SSL

- [ ] DNS is correct.
- [ ] Nginx configuration is valid.
- [ ] HTTPS works.
- [ ] HTTP redirects to HTTPS.
- [ ] SSL renewal dry run succeeds.
- [ ] WebSockets work if required.
- [ ] Upload size limits are appropriate.

## Application functionality

- [ ] User registration works if applicable.
- [ ] Login works.
- [ ] Authentication works.
- [ ] Protected endpoints reject unauthorized requests.
- [ ] CORS is configured correctly.
- [ ] Secure cookies work.
- [ ] Email delivery works if required.
- [ ] File uploads persist across releases.
- [ ] Third-party integrations work.
- [ ] Payment webhooks work if required.

## Backups and monitoring

- [ ] Automatic backups work.
- [ ] Off-server backups exist.
- [ ] Database restoration has been tested.
- [ ] Log rotation is enabled.
- [ ] Application uptime monitoring is enabled.
- [ ] Disk usage monitoring is enabled.
- [ ] Certificate expiration monitoring is enabled.
- [ ] Backup failure alerts are configured.
- [ ] Server reboot test succeeded.

## Record deployment information

🚀 VPS

```bash
cat ~/app/live
```

```bash
git -C "$(cat ~/app/live)" log -1 --oneline
```

```bash
date -u
```

Record the release directory, Git commit, UTC deployment time and verification results.

---

# 🎉 FIRST DEPLOYMENT COMPLETE

Your application should now be accessible at:

```text
https://API_HOSTNAME
```

Your health endpoint should be accessible at:

```text
https://API_HOSTNAME/HEALTH_ROUTE
```

Your request flow is:

```text
Internet
   ↓
HTTPS
   ↓
Nginx
   ↓
PM2
   ↓
Node.js Application
   ↓
MongoDB / Redis
```

> [!IMPORTANT]
> STOP HERE.
>
> Your initial deployment is complete once every applicable checkpoint has passed.
>
> Do not execute the following maintenance sections during a successful first deployment.
>
> Continue below only when deploying future updates, performing maintenance or resolving a specific problem.

---

# PART 5 — FUTURE UPDATES AND MAINTENANCE

---

# Step 37 — Deploy new application updates

Use this procedure whenever you intentionally want to deploy a new GitHub commit.

This procedure prepares a separate release before replacing the running application.

A brief interruption occurs during process replacement.

## 37.1 Connect to the VPS

💻 LOCAL

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes deploy@VPS_IPV4
```

## 37.2 Verify the current deployment

🚀 VPS

```bash
pm2 status
```

```bash
cat ~/app/live
```

```bash
git -C "$(cat ~/app/live)" log -1 --oneline
```

Check available resources:

```bash
free -h
```

```bash
df -h /
```

## 37.3 Back up before deployment

For self-hosted MongoDB:

```bash
~/app/backup
```

For Atlas, verify the latest snapshot or create an on-demand snapshot.

If environment variables will change, preserve the previous values in your password manager.

## 37.4 Prepare the new release

```bash
~/app/prepare
```

Enter the new release:

```bash
cd "$(cat ~/app/candidate)"
```

Verify the Git commit:

```bash
git log -1 --oneline
```

Stop if this is not the intended commit.

## 37.5 Install dependencies

```bash
~/app/install-dependencies
```

## 37.6 Build the new release

```bash
~/app/build
```

Expected:

```text
BUILD SUCCESSFUL
```

## 37.7 Review database schema changes

Inspect changes between the live and candidate Prisma schemas:

```bash
diff -u "$(cat ~/app/live)/prisma/schema.prisma" "$(cat ~/app/candidate)/prisma/schema.prisma"
```

A difference causes `diff` to return status 1. This is expected when the schema has changed.

If there are no relevant database changes, skip database synchronization.

If database changes are required:

1. Verify the backup.
2. Review the new schema.
3. Check compatibility with the previous application release.
4. Check existing data for conflicts.
5. Test changes in a separate environment.
6. Pause writes if necessary.

Only after completing that review:

```bash
cd "$(cat ~/app/candidate)"
```

```bash
./node_modules/.bin/prisma db push
```

Never automatically approve data-loss warnings.

## 37.8 Save the previous release

```bash
cp ~/app/live ~/app/previous
```

Verify:

```bash
cat ~/app/previous
```

## 37.9 Activate the new release

```bash
~/app/activate "$(cat ~/app/candidate)"
```

## 37.10 Verify the new release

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

Verify an actual database-backed operation.

If verification fails, follow Step 38.

## 37.11 Update background workers

Only if your application uses workers.

Drain active jobs safely before replacing the worker.

```bash
dir=$(cat ~/app/candidate)
```

```bash
worker=dist/workers/reminder.worker.js
```

Verify the new worker exists:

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
pm2 logs my-api-worker --lines 30 --nostream
```

## 37.12 Record the successful release

Only after every required application and worker check succeeds:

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

### ✅ UPDATE COMPLETE

Your new release is running.

Keep the previous release available for rollback.

---

# Step 38 — Roll back a failed deployment

> [!WARNING]
> Use this section only when a new deployment has failed.

🚀 VPS

## 38.1 Inspect the previous release

```bash
cat ~/app/previous
```

```bash
git -C "$(cat ~/app/previous)" log -1 --oneline
```

Verify that this is the intended previous working version.

## 38.2 Verify database compatibility

Before rolling back:

- Confirm the previous release supports the current database schema.
- Restore compatible environment values if they changed.
- Check that any new database modifications are backward compatible.
- Pause writes if recovery requires it.

Reverting application code does not automatically undo database changes.

Do not restore a database backup over live production data without an approved recovery plan.

## 38.3 Activate the previous application

```bash
~/app/activate "$(cat ~/app/previous)"
```

## 38.4 Verify recovery

```bash
pm2 status
```

```bash
pm2 logs my-api --lines 50 --nostream
```

```bash
curl -i http://127.0.0.1:5000/HEALTH_ROUTE
```

```bash
curl -i https://API_HOSTNAME/HEALTH_ROUTE
```

## 38.5 Restore matching workers

If workers are used, follow the worker replacement procedure from Step 37 using:

```bash
dir=$(cat ~/app/previous)
```

Verify worker execution.

## 38.6 Save the restored release

```bash
cp ~/app/previous ~/app/live
```

```bash
pm2 save
```

### ✅ ROLLBACK COMPLETE

Confirm that the application and database-backed features are functioning correctly.

---

# Step 39 — Update environment variables

🚀 VPS

Preserve previous values securely in your password manager.

Edit the shared environment file:

```bash
nano ~/app/shared/.env
```

Save and exit.

Verify permissions:

```bash
chmod 600 ~/app/shared/.env
```

Check for obvious placeholders:

```bash
if grep -q 'CHANGE_ME' ~/app/shared/.env; then
  echo "ERROR: Unfinished environment configuration"
else
  echo "No known placeholders found"
fi
```

Restart the application:

```bash
pm2 restart my-api
```

If a worker exists:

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

Save the PM2 process list:

```bash
pm2 save
```

For variables used during compilation or frontend builds, create a new application release instead of relying only on a restart.

---

# Step 40 — Maintain the server

## Daily checks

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

For self-hosted MongoDB:

```bash
ls -lht ~/backups | head
```

## Weekly checks

Review available Ubuntu updates:

```bash
sudo apt update
```

```bash
apt list --upgradable
```

Review PM2 logs:

```bash
pm2 logs --lines 100 --nostream
```

Review failed SSH attempts:

```bash
sudo fail2ban-client status sshd
```

Review application release storage:

```bash
du -sh ~/app/releases/*
```

List Git worktrees:

```bash
git -C ~/app/source worktree list
```

Retain the current live release and at least one verified rollback release.

Only remove old release directories after checking they are unused by every application and worker.

## Monthly checks

- [ ] Review Ubuntu security updates.
- [ ] Review Node.js support status.
- [ ] Review application dependency vulnerabilities.
- [ ] Review backup retention.
- [ ] Perform a restore test.
- [ ] Verify SSL renewal.
- [ ] Review disk usage.
- [ ] Review access permissions.
- [ ] Review SSH keys.
- [ ] Test monitoring alerts.
- [ ] Confirm recovery credentials are available.

## Applying Ubuntu upgrades

Schedule a maintenance window.

```bash
sudo apt update
```

```bash
sudo apt upgrade
```

Review changes before accepting.

Check whether reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
  echo "Reboot required"
fi
```

If a reboot is required, follow Step 35.

## Upgrading Node.js

Before upgrading Node.js:

1. Confirm application compatibility.
2. Confirm Prisma compatibility.
3. Verify dependency compatibility.
4. Test the target version outside production.
5. Preserve the existing working version.
6. Install the supported Node.js version with NVM.
7. Reinstall PM2 under the selected Node.js version.
8. Rebuild application dependencies.
9. Regenerate PM2 startup configuration.
10. Repeat the complete reboot test.

Changing the Node.js installation path can break the existing PM2 startup service.

---

# Step 41 — Useful commands

These are reference commands.

Run only the command needed for your current task.

## SSH

Connect:

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes deploy@VPS_IPV4
```

Disconnect:

```bash
exit
```

## Application

Current release:

```bash
cat ~/app/live
```

Previous release:

```bash
cat ~/app/previous
```

Current commit:

```bash
git -C "$(cat ~/app/live)" log -1 --oneline
```

Enter the live application directory:

```bash
cd "$(cat ~/app/live)"
```

## PM2

View running processes:

```bash
pm2 status
```

View application details:

```bash
pm2 describe my-api
```

View live logs:

```bash
pm2 logs my-api
```

View recent logs:

```bash
pm2 logs my-api --lines 100 --nostream
```

Monitor processes:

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

Start a previously stopped application:

```bash
pm2 start my-api
```

Save processes:

```bash
pm2 save
```

## Nginx

Check status:

```bash
sudo systemctl status nginx --no-pager
```

Validate configuration:

```bash
sudo nginx -t
```

Reload safely:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

View error logs:

```bash
sudo tail -100 /var/log/nginx/error.log
```

View live access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

## MongoDB

Check status:

```bash
sudo systemctl status mongod --no-pager
```

View logs:

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

Connect as administrator:

```bash
mongosh --host 127.0.0.1 -u siteAdmin --authenticationDatabase admin -p
```

Inside MongoDB, check replica status:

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

Exit:

```javascript
exit
```

## Redis

Test connection:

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

Check server status:

```bash
sudo systemctl status redis-server --no-pager
```

## SSL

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

## Firewall

View rules:

```bash
sudo ufw status numbered
```

Check Fail2Ban:

```bash
sudo fail2ban-client status sshd
```

## Server resources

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

Server uptime:

```bash
uptime
```

Open listening ports:

```bash
sudo ss -ltnp
```

System failures:

```bash
systemctl --failed
```

Largest application directories:

```bash
du -h --max-depth=1 ~/app | sort -h
```

## Backups

Create manual backup:

```bash
~/app/backup
```

List backups:

```bash
ls -lht ~/backups
```

Check timer:

```bash
systemctl list-timers api-backup.timer
```

Check latest backup service logs:

```bash
sudo journalctl -u api-backup.service -n 50 --no-pager
```

---

# Step 42 — Troubleshooting

## Problem 1 — SSH connection refused or timed out

Use the provider recovery console.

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

Confirm:

- Correct VPS IP
- Correct SSH port
- Correct provider firewall
- Correct SSH private key
- Correct administrator source IP

If SSH hardening in Step 09 caused the failure, use the original root session or provider console.

Recovery only:

```bash
sudo mv /etc/ssh/sshd_config.d/00-production.conf /root/production.conf.disabled
```

```bash
sudo sshd -t && sudo systemctl reload ssh
```

Restore the SSH firewall allowance if necessary:

```bash
sudo ufw allow 22/tcp
```

Test a new deploy login before reapplying SSH hardening.

---

## Problem 2 — Permission denied (publickey)

💻 LOCAL

```bash
ssh -v -i ~/.ssh/vps_prod -o IdentitiesOnly=yes deploy@VPS_IPV4
```

Verify the public key installed on the server.

Using the recovery console, check:

```bash
sudo ls -la /home/deploy/.ssh
```

Correct ownership if necessary:

```bash
sudo chown -R deploy:deploy /home/deploy/.ssh
```

```bash
sudo chmod 700 /home/deploy/.ssh
```

```bash
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

---

## Problem 3 — GitHub repository permission denied

🚀 VPS

```bash
git ls-remote github-api:REPO_SLUG.git
```

Verify:

- Correct repository name
- Correct deploy key
- Correct SSH configuration
- Public key added to the intended repository
- Private key permissions

Inspect:

```bash
ls -la ~/.ssh
```

Never disable GitHub host verification to bypass an SSH error.

---

## Problem 4 — npm or Node.js command not found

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

Confirm:

```bash
whoami
```

Expected:

```text
deploy
```

---

## Problem 5 — Dependency installation fails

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

Verify that:

- The correct Node.js version is installed.
- The correct lockfile is committed.
- The project uses the expected package manager.
- Required private registry credentials are available.
- Native build prerequisites are installed.

Do not blindly use:

```text
npm install --force
npm audit fix --force
npm install --legacy-peer-deps
```

Resolve dependency conflicts in the project and commit the corrected lockfile.

---

## Problem 6 — TypeScript build fails

Run:

```bash
cd "$(cat ~/app/candidate)"
```

```bash
./node_modules/.bin/prisma generate
```

```bash
~/app/build
```

Check:

- Missing development dependencies
- TypeScript errors
- Missing Prisma Client
- Incorrect file paths
- Case-sensitive imports
- Missing environment variables

Linux filenames are case-sensitive.

---

## Problem 7 — Build process is killed

Check available memory:

```bash
free -h
```

Check swap:

```bash
swapon --show
```

Inspect out-of-memory events:

```bash
sudo journalctl -k -g "Out of memory"
```

If memory is insufficient:

- Increase VPS RAM.
- Configure suitable swap.
- Reduce simultaneous build tasks.
- Build using a compatible CI environment.

---

## Problem 8 — PM2 application keeps restarting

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

- Missing production environment variables
- Invalid database connection
- Invalid Redis connection
- Incorrect compiled entry file
- Port already in use
- Unhandled application errors

Check the port:

```bash
sudo ss -ltnp | grep ':5000 '
```

If the process is repeatedly crashing, stop it while investigating:

```bash
pm2 stop my-api
```

After correcting the problem:

```bash
pm2 restart my-api
```

---

## Problem 9 — Nginx returns 502 Bad Gateway

First test the application directly:

```bash
curl -i http://127.0.0.1:5000/HEALTH_ROUTE
```

If this fails, fix the Node.js application first.

Check PM2:

```bash
pm2 status
```

Check Nginx configuration:

```bash
sudo nginx -t
```

Check Nginx logs:

```bash
sudo tail -100 /var/log/nginx/error.log
```

Ensure the proxy target matches:

```nginx
proxy_pass http://127.0.0.1:5000;
```

After fixing configuration:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## Problem 10 — Nginx shows the welcome page

Check enabled sites:

```bash
ls -la /etc/nginx/sites-enabled/
```

Verify the configured hostname:

```bash
sudo nginx -T | grep server_name
```

Test hostname routing:

```bash
curl -i -H "Host: API_HOSTNAME" http://127.0.0.1/HEALTH_ROUTE
```

Verify DNS:

```bash
dig +short A API_HOSTNAME
```

---

## Problem 11 — MongoDB does not start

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

Check configuration:

```bash
sudo cat /etc/mongod.conf
```

Verify:

- Correct YAML indentation
- Correct keyfile path
- Correct ownership
- Supported CPU
- Sufficient disk space
- Correct replica set name

Never delete the MongoDB data directory as a troubleshooting shortcut.

---

## Problem 12 — Prisma cannot connect to MongoDB

Verify:

- Correct database hostname
- Correct application user
- Correct password
- Correct `authSource`
- Correct replica set
- Correct database name
- Correct Atlas IP permissions
- Supported Prisma version

For local MongoDB:

```bash
mongosh 'mongodb://127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0' -u appUser --eval 'db.getCollectionNames()' -p
```

For replica set verification:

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

## Problem 13 — Redis connection refused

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

Verify your application configuration:

```env
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

If Redis authentication is configured, verify the application provides the correct credentials.

---

## Problem 14 — SSL certificate issuance fails

Verify DNS:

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

Check public HTTP access:

```bash
curl -I http://API_HOSTNAME/HEALTH_ROUTE
```

Inspect Certbot logs:

```bash
sudo tail -100 /var/log/letsencrypt/letsencrypt.log
```

Common causes:

- Incorrect DNS
- DNS propagation delay
- Incorrect IPv6 record
- Blocked port 80
- Cloudflare proxy configuration
- Invalid Nginx configuration
- Restrictive CAA records
- Certificate authority rate limits

Resolve the underlying problem before retrying certificate issuance.

---

## Problem 15 — Application disappears after reboot

Check PM2 startup service before starting a new PM2 daemon:

```bash
sudo systemctl status pm2-deploy --no-pager
```

Inspect logs:

```bash
sudo journalctl -u pm2-deploy -b --no-pager
```

Check saved processes:

```bash
ls -lh ~/.pm2/dump.pm2
```

Verify the current Node.js version:

```bash
node -v
```

Verify PM2 path:

```bash
command -v pm2
```

If the saved PM2 configuration is correct and no other application instance is running, restore it:

```bash
pm2 resurrect
```

Verify:

```bash
pm2 status
```

Regenerate startup configuration if Node.js installation paths have changed.

Repeat Step 26 and Step 35.

---

## Problem 16 — Disk space is full

Check filesystem usage:

```bash
df -h
```

Inspect application directories:

```bash
du -h --max-depth=1 ~/app | sort -h
```

Inspect PM2 logs:

```bash
du -sh ~/.pm2/logs
```

Inspect database backups:

```bash
du -sh ~/backups
```

Inspect system journal:

```bash
sudo journalctl --disk-usage
```

Review:

- Old releases
- Application logs
- Database backups
- Uploaded files
- Redis persistence
- MongoDB storage

Do not blindly delete files from database directories.

Preserve the active release, previous working release and verified backups.

---

# Step 43 — Production security checklist

## Never do these things

- Never expose MongoDB port 27017 to the internet.
- Never expose Redis port 6379 to the internet.
- Never expose the internal Node.js port unnecessarily.
- Never run the application as root.
- Never commit production `.env` files.
- Never share private SSH keys.
- Never use `chmod 777` to solve permission problems.
- Never disable certificate validation to bypass errors.
- Never disable the firewall permanently to fix connectivity.
- Never use the MongoDB administrator account in your application.
- Never apply unreviewed destructive database changes.
- Never rely exclusively on backups stored on the same VPS.
- Never overwrite a working release before its replacement builds successfully.
- Never assume that a running process means the application is healthy.

## Recommended additional improvements

As your application grows, consider:

- Separate application runtime and deployment users.
- Managed database infrastructure.
- Encrypted automated off-site backups.
- CI/CD deployment pipelines.
- External uptime monitoring.
- Centralized logging.
- Error tracking.
- Application-level rate limiting.
- Request validation.
- Secure HTTP headers.
- Secrets management.
- Dependency security scanning.
- Multiple application instances.
- Load balancing.
- High-availability database architecture.
- Automated recovery testing.

## Understand the limitations

This guide provides a production-oriented single-server deployment.

It uses a sudo-capable deployment account and runs trusted application code under that account.

A compromised application could expose deployment credentials and other files available to that user.

For stronger security, separate runtime privileges from deployment and backup credentials.

A single VPS remains a single point of failure.

PM2 process recovery, database replica set functionality and automated backups do not provide full infrastructure high availability.

---

# Step 44 — Official documentation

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

## Express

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

# Quick Deployment Reference

## First deployment

```text
Generate SSH key
        ↓
Create VPS
        ↓
Configure DNS
        ↓
Connect as root
        ↓
Update Ubuntu
        ↓
Create deploy user
        ↓
Verify deploy SSH access
        ↓
Configure firewall
        ↓
Secure SSH
        ↓
Configure security updates
        ↓
Install Node.js
        ↓
Install PM2
        ↓
Configure GitHub access
        ↓
Configure MongoDB
        ↓
Configure Redis if required
        ↓
Clone repository
        ↓
Configure environment variables
        ↓
Prepare release
        ↓
Install dependencies
        ↓
Generate Prisma Client
        ↓
Initialize database
        ↓
Build application
        ↓
Start PM2
        ↓
Start workers if required
        ↓
Configure PM2 startup
        ↓
Configure log rotation
        ↓
Install Nginx
        ↓
Configure reverse proxy
        ↓
Install HTTPS
        ↓
Configure backups
        ↓
Test restoration
        ↓
Reboot server
        ↓
Verify everything
        ↓
PRODUCTION LIVE
```

## Future application updates

Always follow Step 37 for the complete procedure.

```text
Verify current deployment
        ↓
Create backup
        ↓
Prepare new release
        ↓
Verify Git commit
        ↓
Install dependencies
        ↓
Generate Prisma Client
        ↓
Build application
        ↓
Review database changes
        ↓
Preserve previous release
        ↓
Activate new release
        ↓
Verify API and workers
        ↓
Save PM2 processes
        ↓
UPDATE COMPLETE
```

---

# Final reminder

> A deployment is complete when the application works over HTTPS, database operations succeed, credentials are protected, backups can be restored, monitoring is active and the entire system automatically recovers after a reboot.

**Happy deploying! 🚀**
