# Production VPS Deployment Guide
## Ubuntu Server 24.04 LTS — Node.js, Express, TypeScript, Prisma, MongoDB, PM2 and Nginx

This guide explains how to deploy a Node.js application to a fresh Ubuntu 24.04 LTS VPS.

It is written as a sequential procedure. Complete each step and verify its checkpoint before moving to the next one.

> **Important safety rule:** Do not blindly continue when a command fails. Stop, understand the error, fix it, and verify the step again. A failed security, database, or SSH configuration step can make the server inaccessible or cause data loss.

---

# 1. Deployment architecture

The final request flow will look like this:

```text
                         Internet
                            |
                     Domain / DNS
                            |
                         HTTPS
                            |
                         Nginx
                            |
                 Reverse Proxy (443)
                            |
                  Node.js Application
                     Managed by PM2
                            |
              +-------------+-------------+
              |                           |
           MongoDB                      Redis
        (Local/Atlas)               (Optional)
              |                           |
           Prisma                    BullMQ Worker
```

Nginx will be the only public entry point for the application. Node.js, MongoDB and Redis will listen on local interfaces unless there is a specific, secured reason to expose them.

## 1.1 Required components

- Ubuntu Server 24.04 LTS
- SSH access to the VPS
- A domain name or subdomain
- GitHub repository access
- Node.js application with a production start script
- Nginx
- PM2
- SSL certificate

## 1.2 Optional components

Install these only when your application requires them:

- MongoDB Community Edition — if you are self-hosting MongoDB instead of using Atlas.
- Redis — if your application uses Redis.
- BullMQ — if your application uses background jobs.
- Next.js — if you are deploying a Next.js application.
- WebSocket support — if your application uses Socket.IO or native WebSockets.

## 1.3 Values you must replace

Throughout this guide, replace these example values with your actual project information.

| Placeholder | Example | Meaning |
|---|---|---|
| `YOUR_VPS_IP` | `203.0.113.10` | VPS public IPv4 |
| `YOUR_DOMAIN` | `example.com` | Main domain |
| `API_DOMAIN` | `api.example.com` | Backend domain |
| `GITHUB_REPOSITORY` | `username/project.git` | Git repository |
| `APP_NAME` | `my-api` | Application name |
| `APP_PORT` | `5000` | Internal Node.js port |
| `DB_NAME` | `my_database` | MongoDB database |
| `DEPLOY_USER` | `deploy` | Linux deployment user |

Never use example passwords in production. Generate unique, strong credentials.

---

# 2. Prepare your local computer

**Run these commands on your own computer, not on the VPS.**

## 2.1 Check whether you already have an SSH key

On Linux, macOS or Windows PowerShell:

```bash
ls ~/.ssh
```

Look for an existing key pair such as:

```text
id_ed25519
id_ed25519.pub
```

If you already have a key you intend to use, you can use it. Otherwise, generate one.

## 2.2 Generate an SSH key

```bash
ssh-keygen -t ed25519 -C "vps-deployment"
```

Press Enter to accept the default file location.

Set a passphrase when prompted if possible.

This creates:

- `~/.ssh/id_ed25519` — private key.
- `~/.ssh/id_ed25519.pub` — public key.

**Never share or upload your private key.**

## 2.3 Copy your public key

Linux/macOS:

```bash
cat ~/.ssh/id_ed25519.pub
```

Windows PowerShell:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

Keep the displayed public key available. You will install it on the VPS in a later step.

---

# 3. Connect to the VPS as root

Initially, use the root credentials provided by your VPS hosting company.

**Run on your local computer:**

```bash
ssh root@YOUR_VPS_IP
```

Replace `YOUR_VPS_IP`.

If your VPS uses a custom SSH port:

```bash
ssh -p YOUR_SSH_PORT root@YOUR_VPS_IP
```

Accept the host fingerprint only after verifying it with your hosting provider when possible.

## 3.1 Verify the server operating system

**Run on the VPS as root:**

```bash
cat /etc/os-release
```

Confirm that the output identifies:

```text
Ubuntu
VERSION_ID="24.04"
```

Also check the architecture:

```bash
uname -m
```

This guide assumes a supported 64-bit VPS.

**Checkpoint:** Do not continue if the server is not Ubuntu 24.04 LTS.

---

# 4. Update the operating system

**Run on the VPS as root:**

```bash
apt update
```

Then:

```bash
apt upgrade -y
```

Install the required system utilities:

```bash
apt install -y \
  curl \
  wget \
  git \
  unzip \
  zip \
  ca-certificates \
  gnupg \
  lsb-release \
  build-essential \
  ufw \
  fail2ban \
  openssl \
  jq
```

Remove unnecessary packages:

```bash
apt autoremove -y
```

Check whether a reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
  echo "A reboot is required."
else
  echo "No reboot required."
fi
```

If a reboot is required:

```bash
reboot
```

Wait for the VPS to restart, then reconnect:

```bash
ssh root@YOUR_VPS_IP
```

**Checkpoint:**

```bash
apt update
```

should complete without repository errors.

---

# 5. Create a non-root deployment user

Applications should not run as root.

Create a dedicated user:

```bash
adduser deploy
```

Set a strong password when prompted.

Give the user administrative privileges:

```bash
usermod -aG sudo deploy
```

Verify:

```bash
id deploy
```

The output should include the `sudo` group.

## 5.1 Install your public SSH key for the deploy user

Still logged in as root:

```bash
mkdir -p /home/deploy/.ssh
```

Set the correct directory permissions:

```bash
chmod 700 /home/deploy/.ssh
```

Open the authorized keys file:

```bash
nano /home/deploy/.ssh/authorized_keys
```

Paste the complete public key from Step 2 into this file.

Save and exit.

Set ownership and permissions:

```bash
chown -R deploy:deploy /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys
```

## 5.2 Test the deploy user before changing SSH security

**Open a new terminal on your local computer. Do not close the existing root session.**

Connect:

```bash
ssh deploy@YOUR_VPS_IP
```

Verify the user:

```bash
whoami
```

Expected:

```text
deploy
```

Verify sudo:

```bash
sudo whoami
```

Expected:

```text
root
```

**STOP if this test fails. Do not disable root login or password authentication until the new SSH login works.**

---

# 6. Configure the firewall

Use the deploy account for the following commands.

```bash
sudo ufw status verbose
```

Set the default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH before enabling the firewall:

```bash
sudo ufw allow OpenSSH
```

If SSH uses a custom port, allow that port instead:

```bash
sudo ufw allow YOUR_SSH_PORT/tcp
```

Allow HTTP and HTTPS:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Confirm:

```bash
sudo ufw status numbered
```

Expected public application ports:

| Port | Purpose | Public access |
|---|---|---|
| 22 | SSH | Yes, or your custom SSH port |
| 80 | HTTP | Yes |
| 443 | HTTPS | Yes |
| 5000 | Node.js example | No |
| 27017 | MongoDB | No |
| 6379 | Redis | No |
| 3306 | MySQL | No |

Do not open database or application ports publicly.

Also inspect your VPS provider's separate firewall or network security rules. UFW does not replace the provider-level firewall.

---

# 7. Harden SSH access

**Only perform this step after successfully testing the deploy user's SSH login in a second terminal. Keep the existing SSH session open.**

Open the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Find or configure these settings:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

If a setting appears more than once, check the effective configuration. SSH may use the first matching value or additional configuration files.

Validate the configuration before applying it:

```bash
sudo sshd -t
```

If the command returns an error, fix the configuration before continuing.

Reload SSH:

```bash
sudo systemctl reload ssh
```

Now open another new terminal and test:

```bash
ssh deploy@YOUR_VPS_IP
```

Verify sudo access again:

```bash
sudo whoami
```

**Checkpoint:** You must be able to reconnect using SSH keys and run sudo commands. If you cannot, use the still-open session or your provider's recovery console. Do not close your working session until the new connection is confirmed.

---

# 8. Install Node.js using NVM

All Node.js and application commands from this point should run as `deploy`, unless stated otherwise.

Confirm:

```bash
whoami
```

Expected:

```text
deploy
```

Install NVM using its official installation instructions. The following command downloads and runs the installer from the NVM project:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

Load NVM in the current shell:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Install the current Node.js LTS release:

```bash
nvm install --lts
```

Set it as the default:

```bash
nvm alias default 'lts/*'
nvm use default
```

Verify:

```bash
node -v
npm -v
```

Both commands should display installed versions.

Install PM2 globally:

```bash
npm install -g pm2
```

Verify:

```bash
pm2 -v
```

**Important:** NVM is installed for the `deploy` user. Do not install Node.js separately with `sudo apt install nodejs`, and do not run PM2 as root.

---

# 9. Configure GitHub SSH access

This step allows the VPS to clone a private GitHub repository.

**Run as deploy:**

```bash
ssh-keygen -t ed25519 -C "vps-github-deploy"
```

Use a dedicated key for this VPS.

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the public key.

## 9.1 Add the key to GitHub

For a private repository, open the repository's:

`Settings → Deploy keys → Add deploy key`

Add the public key.

Grant write access only if the VPS genuinely needs to push code. For deployment, read-only access is normally sufficient.

## 9.2 Test GitHub access

```bash
ssh -T git@github.com
```

Verify GitHub's displayed host fingerprint before accepting it.

A successful authentication response confirms that the key is recognized. GitHub may state that shell access is not provided; this is normal.

**Checkpoint:** GitHub SSH authentication must work before cloning a private repository.

---

# 10. Install and configure Nginx

Install Nginx:

```bash
sudo apt install -y nginx
```

Enable it at startup:

```bash
sudo systemctl enable nginx
```

Start it:

```bash
sudo systemctl start nginx
```

Check its status:

```bash
sudo systemctl status nginx --no-pager
```

Check the configuration:

```bash
sudo nginx -t
```

Open your VPS IP in a browser:

```text
http://YOUR_VPS_IP
```

You should see the default Nginx page, assuming the provider firewall also permits HTTP.

**Checkpoint:** Nginx must be active and its configuration test must pass.

---

# 11. Install MongoDB Community Edition (self-hosted option)

Skip this entire section if your application uses MongoDB Atlas or another managed MongoDB provider.

This section installs MongoDB 8.0 on Ubuntu 24.04.

MongoDB documentation:  
https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/

## 11.1 Add the official MongoDB repository key

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
  --dearmor
```

Add the Ubuntu 24.04 repository:

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Update package information:

```bash
sudo apt update
```

Install MongoDB:

```bash
sudo apt install -y mongodb-org
```

Enable MongoDB:

```bash
sudo systemctl enable mongod
```

Start MongoDB:

```bash
sudo systemctl start mongod
```

Check:

```bash
sudo systemctl status mongod --no-pager
```

## 11.2 Create a secure MongoDB keyfile

A replica set with access control requires internal member authentication. For a single-node setup, configure a keyfile before initializing the replica set.

Generate the keyfile:

```bash
sudo openssl rand -base64 756 | sudo tee /etc/mongodb-keyfile > /dev/null
```

Set ownership and permissions:

```bash
sudo chown mongodb:mongodb /etc/mongodb-keyfile
sudo chmod 400 /etc/mongodb-keyfile
```

## 11.3 Configure MongoDB

Open the MongoDB configuration:

```bash
sudo nano /etc/mongod.conf
```

Ensure the relevant configuration contains these settings. Preserve the existing storage and logging settings.

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1

security:
  keyFile: /etc/mongodb-keyfile

replication:
  replSetName: rs0
```

The keyfile enables internal authentication and client access control. MongoDB's localhost exception allows the first administrator to be created before normal user authentication is established.

Restart MongoDB:

```bash
sudo systemctl restart mongod
```

Verify:

```bash
sudo systemctl status mongod --no-pager
```

If MongoDB fails to start, stop here and inspect:

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

## 11.4 Initialize the replica set

Open MongoDB Shell:

```bash
mongosh
```

Run:

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" }
  ]
});
```

Wait for the replica set to elect its primary.

Check:

```javascript
rs.status();
```

Then:

```javascript
db.hello();
```

The result should indicate that the node is primary.

## 11.5 Create the first administrator

While connected locally and before any MongoDB user exists, create the first administrator:

```javascript
use admin

db.createUser({
  user: "serverAdmin",
  pwd: passwordPrompt(),
  roles: [
    { role: "root", db: "admin" }
  ]
});
```

Enter a unique, strong password when prompted.

Authenticate:

```javascript
db.auth("serverAdmin", passwordPrompt());
```

Expected result:

```text
1
```

After creating the first user, the localhost exception closes. Keep the administrator credentials secure.

## 11.6 Create an application database user

Replace `my_database` with the actual database name:

```javascript
use my_database

db.createUser({
  user: "appUser",
  pwd: passwordPrompt(),
  roles: [
    { role: "readWrite", db: "my_database" }
  ]
});
```

Use a separate application user rather than connecting your application with the administrator account.

Exit:

```javascript
exit
```

## 11.7 Verify authenticated access

Run:

```bash
mongosh --host 127.0.0.1 --port 27017 \
  -u serverAdmin \
  --authenticationDatabase admin \
  -p
```

Enter the administrator password when prompted.

Check:

```javascript
db.hello();
```

Exit:

```javascript
exit
```

MongoDB should remain bound to `127.0.0.1`. Do not expose port `27017` publicly.

> **Production note:** This is a single-node replica set, not a highly available database cluster. MongoDB recommends X.509 certificates over keyfiles for production replica-set internal authentication. Consider Atlas or a properly managed multi-node deployment for critical production data.

---

# 12. Install Redis (optional)

Skip this section if your application does not use Redis.

Install:

```bash
sudo apt install -y redis-server
```

Open the configuration:

```bash
sudo nano /etc/redis/redis.conf
```

Confirm that Redis is bound to localhost:

```text
bind 127.0.0.1 ::1
```

Confirm protected mode:

```text
protected-mode yes
```

Do not configure Redis to listen publicly.

Restart:

```bash
sudo systemctl restart redis-server
```

Enable at startup:

```bash
sudo systemctl enable redis-server
```

Test:

```bash
redis-cli ping
```

Expected:

```text
PONG
```

If your application requires Redis authentication, configure a strong ACL or password and use the matching credentials in the application's environment variables. Do not expose port `6379` publicly.

---

# 13. Create the application directory

**Run as deploy:**

```bash
mkdir -p ~/apps
```

Move into it:

```bash
cd ~/apps
```

Verify:

```bash
pwd
```

Expected:

```text
/home/deploy/apps
```

Clone your repository.

For a private repository:

```bash
git clone git@github.com:YOUR_GITHUB_USERNAME/YOUR_REPOSITORY.git APP_NAME
```

Example:

```bash
git clone git@github.com:username/my-api.git my-api
```

Move into the application:

```bash
cd ~/apps/APP_NAME
```

Check the repository:

```bash
git status
```

Check the branch:

```bash
git branch --show-current
```

Confirm that you are on the intended production branch.

---

# 14. Configure production environment variables

Create the environment file:

```bash
nano .env
```

Example for an Express application:

```env
NODE_ENV=production
PORT=5000

DATABASE_URL="mongodb://appUser:YOUR_DATABASE_PASSWORD@127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0"

JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
```

Add only the environment variables your application actually requires.

For Redis, if used:

```env
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

For a MongoDB Atlas deployment, use the connection string supplied by Atlas instead of the local MongoDB connection string.

## 14.1 Protect the environment file

```bash
chmod 600 .env
```

Verify:

```bash
ls -la .env
```

Make sure `.env` is excluded from Git:

```bash
git check-ignore .env
```

If it is not ignored, add it to `.gitignore`:

```bash
echo ".env" >> .gitignore
```

Never commit `.env`, database passwords, private keys, JWT secrets or other credentials.

## 14.2 Generate a secure secret

You can generate a random secret using:

```bash
openssl rand -base64 48
```

Copy the output into the appropriate environment variable.

**Checkpoint:** The application must have all required production environment variables before building or starting.

---

# 15. Install project dependencies and build

First, inspect the repository:

```bash
ls -la
```

Check which package manager the project uses.

| Lockfile | Package manager |
|---|---|
| `package-lock.json` | npm |
| `pnpm-lock.yaml` | pnpm |
| `yarn.lock` | Yarn |

Do not mix package managers or delete a lockfile to make installation work.

## 15.1 npm project

If the repository has `package-lock.json`:

```bash
npm ci
```

Build:

```bash
npm run build
```

## 15.2 pnpm project

If the repository has `pnpm-lock.yaml`, enable Corepack and activate the pnpm version required by the project:

```bash
corepack enable
```

If the project specifies a `packageManager` field in `package.json`, use that version.

Then:

```bash
pnpm install --frozen-lockfile
```

Build:

```bash
pnpm build
```

## 15.3 Yarn project

If the repository has `yarn.lock`, use the Yarn version specified by the project.

For modern Yarn:

```bash
corepack enable
yarn install --immutable
yarn build
```

For Yarn Classic, use its corresponding frozen-lockfile installation command.

**Checkpoint:** The production build must complete successfully. Do not continue with a failed build.

---

# 16. Configure Prisma and MongoDB

Skip this section if the application does not use Prisma.

Check the Prisma version:

```bash
npx prisma -v
```

Generate the Prisma Client:

```bash
npx prisma generate
```

For Prisma with MongoDB, use the project's intended schema synchronization procedure. MongoDB does not use Prisma Migrate in the same way as relational databases.

For a project that manages its MongoDB schema through Prisma:

```bash
npx prisma db push
```

Review the proposed schema changes and confirm that the production database is the intended target before applying them.

**Important:**

- Do not blindly run database schema changes against a production database.
- Take a database backup before a schema change.
- Do not use `prisma migrate deploy` as the MongoDB schema deployment command.
- Prisma 7 projects may use `prisma.config.ts` for configuration. Follow the configuration conventions of the installed Prisma version.
- Confirm that the Prisma datasource provider is configured for MongoDB.

Check the generated client and build again if required by the project.

---

# 17. Configure PM2

PM2 keeps Node.js applications running and can restore processes after a server reboot.

Check the application's production scripts:

```bash
cat package.json
```

For a typical Express + TypeScript application, the production start script may look like:

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

The actual entry point depends on the project's build output. Do not assume it is always `dist/server.js`.

## 17.1 Create the PM2 ecosystem file

From the application root:

```bash
nano ecosystem.config.cjs
```

Example:

```javascript
module.exports = {
  apps: [
    {
      name: "my-api",
      cwd: "/home/deploy/apps/my-api",
      script: "dist/server.js",
      interpreter: "node",
      instances: 1,
      exec_mode: "fork",

      env_production: {
        NODE_ENV: "production",
        PORT: 5000
      },

      autorestart: true,
      watch: false,
      max_memory_restart: "500M",

      time: true,
      merge_logs: true
    }
  ]
};
```

Adjust the following to match the actual project:

- `name`
- `cwd`
- `script`
- `PORT`
- `max_memory_restart`

Do not add secrets to this file. Keep them in `.env` or your configured secrets system.

If your application uses a different entry point, update the `script` path.

## 17.2 Start the application

```bash
pm2 start ecosystem.config.cjs --env production
```

Check:

```bash
pm2 status
```

View logs:

```bash
pm2 logs my-api --lines 100
```

Check the local application port:

```bash
curl -i http://127.0.0.1:5000
```

Use a real health-check endpoint if the application has one:

```bash
curl -i http://127.0.0.1:5000/health
```

A `404` on `/` does not necessarily mean the server failed. Verify the endpoint your application actually implements.

**Checkpoint:** The application must start under PM2 and respond on its local port before configuring Nginx.

## 17.3 Enable PM2 startup on reboot

Run:

```bash
pm2 startup
```

PM2 will display a command containing the correct Node.js path and user information.

Copy and execute the exact command it prints. It normally resembles:

```bash
sudo env PATH=$PATH:/home/deploy/.nvm/versions/node/YOUR_NODE_VERSION/bin pm2 startup systemd -u deploy --hp /home/deploy
```

Do not copy the example version path literally. Use the command generated by PM2.

Save the current process list:

```bash
pm2 save
```

Verify:

```bash
pm2 status
```

PM2 startup documentation:  
https://pm2.keymetrics.io/docs/usage/startup/

---

# 18. Configure Nginx as a reverse proxy

This example assumes:

- Backend domain: `api.example.com`
- Node.js port: `5000`
- Application process: `my-api`

Replace these values with your actual configuration.

## 18.1 Create the Nginx server block

```bash
sudo nano /etc/nginx/sites-available/my-api
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

This configuration supports HTTP reverse proxying and common WebSocket upgrade requests. If your application does not use WebSockets, the upgrade headers can be omitted.

For Socket.IO or another WebSocket library, verify that its path and proxy behavior match the application's configuration.

## 18.2 Enable the site

Create the symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/my-api /etc/nginx/sites-enabled/my-api
```

If the link already exists, inspect it instead of creating a duplicate.

Test the Nginx configuration:

```bash
sudo nginx -t
```

Only if the test succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

Check:

```bash
sudo systemctl status nginx --no-pager
```

## 18.3 Test the domain before SSL

Once DNS is pointing to the VPS, test:

```bash
curl -I http://api.example.com
```

If you receive a `502 Bad Gateway`, check:

```bash
pm2 status
pm2 logs my-api --lines 100
sudo tail -n 100 /var/log/nginx/error.log
```

A 502 commonly means that Nginx cannot reach the application on its configured local port.

---

# 19. Configure DNS

Open your domain registrar or DNS provider.

Create the following DNS record for the backend:

| Type | Name | Value |
|---|---|---|
| A | `api` | `YOUR_VPS_IP` |

For a root domain:

| Type | Name | Value |
|---|---|---|
| A | `@` | `YOUR_VPS_IP` |

For `www`:

| Type | Name | Value |
|---|---|---|
| A | `www` | `YOUR_VPS_IP` |

Only create an AAAA record if your VPS has working public IPv6 connectivity and the IPv6 firewall is configured correctly.

Check DNS propagation from the VPS:

```bash
dig +short api.example.com
```

The result should include your VPS public IP.

If `dig` is unavailable:

```bash
sudo apt install -y dnsutils
```

**Checkpoint:** Do not request an SSL certificate until the domain resolves to the correct VPS address and HTTP access works.

---

# 20. Install SSL with Certbot

Install Certbot using the recommended installation method for Ubuntu and Nginx.

For the Snap-based installation:

```bash
sudo snap install --classic certbot
```

Create the command link:

```bash
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
```

If the link already exists, inspect it rather than recreating it.

Request and install the certificate:

```bash
sudo certbot --nginx -d api.example.com
```

Follow the prompts and provide a valid email address.

After completion, test:

```bash
curl -I https://api.example.com
```

Verify automatic renewal:

```bash
sudo certbot renew --dry-run
```

Certbot documentation:  
https://certbot.eff.org/instructions

**Checkpoint:** HTTPS must work and the renewal test must succeed.

---

# 21. Deploying a Next.js application (optional)

Skip this section if you are deploying only a backend API.

For a Next.js application, install dependencies and build from its own project directory.

Example:

```bash
npm ci
npm run build
```

Check that the project has a production start script:

```json
{
  "scripts": {
    "build": "next build",
    "start": "next start"
  }
}
```

Create a separate PM2 application configuration for Next.js.

Example:

```javascript
module.exports = {
  apps: [
    {
      name: "my-frontend",
      cwd: "/home/deploy/apps/my-frontend",
      script: "npm",
      args: "run start",
      interpreter: "none",

      env_production: {
        NODE_ENV: "production",
        PORT: 3000
      },

      autorestart: true,
      watch: false,
      max_memory_restart: "700M"
    }
  ]
};
```

Start it:

```bash
pm2 start ecosystem.config.cjs --env production
```

Check:

```bash
pm2 status
```

Test locally:

```bash
curl -I http://127.0.0.1:3000
```

Configure a separate Nginx server block for the frontend domain and proxy it to port `3000`.

Do not expose port `3000` publicly.

---

# 22. Deploying BullMQ workers (optional)

If the application uses BullMQ, run workers as separate PM2 processes.

For example, if the worker entry point is `dist/workers/reminder.worker.js`, add another PM2 application:

```javascript
{
  name: "my-api-worker",
  cwd: "/home/deploy/apps/my-api",
  script: "dist/workers/reminder.worker.js",
  interpreter: "node",
  instances: 1,
  exec_mode: "fork",

  env_production: {
    NODE_ENV: "production"
  },

  autorestart: true,
  watch: false,
  max_memory_restart: "400M"
}
```

The worker must use the same production environment and Redis configuration as the application.

After updating the ecosystem file:

```bash
pm2 reload ecosystem.config.cjs --env production
```

Verify:

```bash
pm2 status
pm2 logs my-api-worker --lines 100
```

Use a separate worker process rather than starting the same worker logic inside every API instance unless the application is specifically designed for that behavior.

---

# 23. Configure database backups

A production database must have a backup strategy.

For self-hosted MongoDB, use `mongodump` with an authenticated database account.

Install the MongoDB Database Tools if they are not already installed.

Create a protected backup directory:

```bash
sudo mkdir -p /var/backups/mongodb
sudo chown deploy:deploy /var/backups/mongodb
chmod 700 /var/backups/mongodb
```

A manual backup example:

```bash
mongodump \
  --host 127.0.0.1 \
  --port 27017 \
  --username appUser \
  --authenticationDatabase my_database \
  --db my_database \
  --out "/var/backups/mongodb/backup-$(date +%F-%H%M%S)" \
  --password
```

Enter the database password when prompted.

Do not put passwords directly into shell commands or scripts.

A complete backup plan should include:

1. Scheduled backups.
2. Retention limits.
3. Encrypted storage.
4. An off-server or off-site copy.
5. Regular restore tests.

A backup stored only on the same VPS does not protect against VPS loss or disk failure.

For MongoDB Atlas, configure and verify Atlas backups instead.

---

# 24. Final deployment verification

Run these checks after deployment.

## 24.1 Operating system

```bash
lsb_release -a
```

## 24.2 Firewall

```bash
sudo ufw status verbose
```

## 24.3 SSH

Confirm you can reconnect using the deploy account and SSH key.

## 24.4 Node.js

```bash
node -v
npm -v
```

## 24.5 PM2

```bash
pm2 status
pm2 logs --lines 100
```

## 24.6 Nginx

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
```

## 24.7 MongoDB (if self-hosted)

```bash
sudo systemctl status mongod --no-pager
```

Check authenticated access and replica-set status.

## 24.8 Redis (if installed)

```bash
redis-cli ping
```

Expected:

```text
PONG
```

## 24.9 SSL

```bash
sudo certbot renew --dry-run
```

## 24.10 Public API

```bash
curl -i https://api.example.com/health
```

Use the real health-check route implemented by your application.

---

# 25. Standard deployment update procedure

After the initial deployment, use this workflow to publish application updates.

**Run as deploy, from the application directory:**

```bash
cd ~/apps/APP_NAME
```

Check the current state:

```bash
git status
```

Pull the intended production branch:

```bash
git pull origin main
```

Install dependencies using the project's package manager and lockfile.

For npm:

```bash
npm ci
```

Build:

```bash
npm run build
```

If the application uses Prisma with MongoDB, review and run the intended production schema synchronization procedure when required.

For a typical single PM2 application:

```bash
pm2 reload ecosystem.config.cjs --env production
```

If reload cannot be used for the current process configuration:

```bash
pm2 restart ecosystem.config.cjs --env production
```

Verify:

```bash
pm2 status
pm2 logs --lines 100
```

Test the application:

```bash
curl -i http://127.0.0.1:5000/health
```

Then test the public HTTPS endpoint.

Save the PM2 process list after intentional process configuration changes:

```bash
pm2 save
```

**Important:** Do not run a deployment update if the Git pull, dependency installation, build, or database change fails. Investigate first. For deployments with database changes, prepare a backup and rollback plan before applying them.

---

# 26. Useful maintenance commands

## PM2

```bash
pm2 status
pm2 logs
pm2 logs my-api --lines 100
pm2 restart my-api
pm2 reload my-api
pm2 stop my-api
pm2 monit
pm2 save
```

## Nginx

```bash
sudo systemctl status nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo nginx -t
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## MongoDB

```bash
sudo systemctl status mongod
sudo systemctl restart mongod
sudo journalctl -u mongod -n 100 --no-pager
```

## Redis

```bash
sudo systemctl status redis-server
sudo systemctl restart redis-server
redis-cli ping
```

## Server resources

```bash
free -h
df -h
uptime
top
```

Check listening ports:

```bash
sudo ss -tulpn
```

Check recent system errors:

```bash
sudo journalctl -p err -n 100 --no-pager
```

---

# 27. Common problems and troubleshooting

## Problem: SSH connection refused

Check:

- VPS is running.
- Correct IP and SSH port are being used.
- Provider firewall permits SSH.
- UFW permits SSH.
- SSH service is running.

Use your hosting provider's console if SSH access is lost.

## Problem: Permission denied while cloning GitHub repository

Check:

```bash
ssh -T git@github.com
```

Verify that the correct public key was added to the repository's deploy keys and that the private key is available to the `deploy` user.

## Problem: `npm: command not found`

Check whether NVM is loaded:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Then:

```bash
node -v
npm -v
```

## Problem: PM2 application keeps restarting

Inspect:

```bash
pm2 logs --lines 200
pm2 describe my-api
```

Check:

- Production environment variables.
- Application entry point.
- Node.js version.
- Build output.
- Database connectivity.
- Redis connectivity, if used.
- Port conflicts.

## Problem: Nginx returns 502 Bad Gateway

Check:

```bash
pm2 status
```

Then:

```bash
curl -i http://127.0.0.1:5000
```

Inspect:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Confirm that the Nginx upstream port matches the actual application port.

## Problem: MongoDB does not start

Inspect:

```bash
sudo journalctl -u mongod -n 100 --no-pager
```

Check:

- MongoDB YAML configuration indentation.
- Keyfile path.
- Keyfile ownership and permissions.
- Available disk space.
- MongoDB service permissions.

Do not delete MongoDB data files to solve a startup problem.

## Problem: Prisma cannot connect to MongoDB

Check:

- `DATABASE_URL` is correct.
- Credentials are URL-encoded where required.
- The database user has the correct permissions.
- `authSource` is correct.
- The replica set is initialized.
- The `replicaSet=rs0` parameter matches the actual replica-set name.
- MongoDB is running and listening on the expected local address.

## Problem: SSL certificate issuance fails

Check:

- DNS resolves to the VPS.
- Port 80 is publicly reachable.
- Nginx configuration passes `nginx -t`.
- The domain is included in the Nginx `server_name`.
- The provider firewall and UFW allow HTTP.

Do not repeatedly request certificates while DNS or HTTP validation is broken.

---

# 28. Production security checklist

Before treating the VPS as production-ready, verify every applicable item:

- [ ] Ubuntu 24.04 packages are updated.
- [ ] Application runs under a non-root user.
- [ ] SSH key authentication works.
- [ ] Root SSH login is disabled.
- [ ] Password-based SSH login is disabled.
- [ ] UFW is enabled.
- [ ] Provider firewall is configured.
- [ ] Only required public ports are open.
- [ ] MongoDB is not publicly exposed.
- [ ] Redis is not publicly exposed.
- [ ] Production secrets are not committed to Git.
- [ ] `.env` permissions are restricted.
- [ ] Database application user has limited privileges.
- [ ] Nginx reverse proxy is working.
- [ ] HTTPS is enabled.
- [ ] Certificate renewal test succeeds.
- [ ] PM2 restores processes after reboot.
- [ ] Application and worker logs are accessible.
- [ ] Database backups are configured.
- [ ] Backups are stored off the VPS.
- [ ] A database restore has been tested.
- [ ] Disk space and memory are monitored.
- [ ] Application deployment has a rollback procedure.

---

# 29. Official documentation

Use official documentation when a package, operating system, or framework changes its installation procedure.

- Ubuntu Server: https://documentation.ubuntu.com/server/
- MongoDB 8.0 on Ubuntu: https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/
- MongoDB replica set with keyfile authentication: https://www.mongodb.com/docs/v8.0/tutorial/deploy-replica-set-with-keyfile-access-control/
- Node Version Manager: https://github.com/nvm-sh/nvm
- PM2 startup: https://pm2.keymetrics.io/docs/usage/startup/
- Nginx: https://nginx.org/en/docs/
- Certbot: https://certbot.eff.org/
- Prisma: https://www.prisma.io/docs/

---

**End of deployment guide.**

Follow the sections in order. Optional sections should only be executed when the project actually requires those services. If a checkpoint fails, stop and resolve it before proceeding.
