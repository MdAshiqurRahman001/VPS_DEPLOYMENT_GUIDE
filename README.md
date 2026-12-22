# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server | Node.js | Express.js | Prisma | Self-Hosted MongoDB | Replica Set | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Task | Section |
|---|---|
| Setup a fresh VPS | Part 1 |
| Install self-hosted MongoDB | Step 15A |
| Configure MongoDB replica set | Step 15D |
| Create MongoDB administrator | Step 15E |
| Deploy backend | Part 2 |
| Create project database | Step 21A |
| Deploy frontend | Part 3 |
| Update backend after GitHub push | Part 4 |
| Update frontend after GitHub push | Part 5 |
| Update dependencies and environment variables | Part 6 |
| Troubleshooting and recovery | Part 7 |
| Configure automatic database backups | Part 8 |
| Move an existing database | Part 9 |

---

# Before Starting

You need:

- Ubuntu Server 24.04 or 26.04 LTS
- An x86-64 VPS supporting AVX
- Root access to your VPS
- Termius installed
- GitHub repositories
- Domain name
- A password manager

This guide assumes:

- Bash
- Node.js 22
- npm
- MongoDB Community Edition 8.0
- Docker Engine 28 or newer with standard rootful Docker
- Prisma 6 with MongoDB
- Express.js backend
- Standard Next.js frontend
- Separate backend and frontend repositories
- Each repository contains package.json and package-lock.json at its root
- Backend supports npm run build and npm start
- Backend loads environment variables from .env
- Backend listens on 127.0.0.1 using PORT
- Frontend supports npm run build
- Your default GitHub branch contains production code

Only MongoDB runs inside Docker.

Node.js, PM2, Nginx, the backend and the frontend run directly on Ubuntu.

You do not need a MongoDB Atlas account for a new deployment.

---

# What This Guide Creates

```text
Ubuntu VPS
│
├── Nginx
├── Node.js
├── PM2
├── Certbot
├── Docker
│   └── MongoDB Community Edition
│       ├── Replica Set: rs0
│       ├── app_shop
│       ├── app_food
│       └── app_travel
│
└── Projects
    ├── shop/
    │   ├── backend/
    │   └── frontend/
    ├── food/
    │   ├── backend/
    │   └── frontend/
    └── travel/
        ├── backend/
        └── frontend/
```

---

# Multiple Project Planning

| Project | Frontend | Backend | Frontend Port | Backend Port | Database |
|---|---|---|---|---|---|
| shop | shop.com | api.shop.com | 3000 | 5000 | app_shop |
| food | food.com | api.food.com | 3001 | 5001 | app_food |
| travel | travel.com | api.travel.com | 3002 | 5002 | app_travel |
| school | school.com | api.school.com | 3003 | 5003 | app_school |

These are examples. Enter your actual project information when prompted.

All projects share:

- One VPS
- One deploy user
- One GitHub SSH key
- One Node.js installation
- One PM2 installation
- One Nginx installation
- One MongoDB installation
- One MongoDB replica set

Each project has its own:

- Project directory
- Backend directory
- Frontend directory
- Database
- Database username
- Database password
- Environment variables
- PM2 processes
- Application ports
- Domain configurations
- SSL certificates

Only host trusted applications together.

Applications running under the same deploy user can access each other's files, including environment files.

---

# Important Database Information

MongoDB Community Edition is free to self-host for this application setup.

The replica set is configured as:

```text
Replica set name: rs0
MongoDB port: 27017
MongoDB version: 8.0
MongoDB container: mongo-rs
MongoDB members: 1
```

A single-node replica set supports MongoDB transactions required by Prisma.

It does not provide redundancy or automatic failover.

If your VPS fails, your applications and database can become unavailable together.

Configure database backups before accepting production data.

Keep encrypted backup copies outside the VPS.

---

# How to Follow This Guide

1. Open Termius.
2. Connect to your VPS as root.
3. Copy one command box.
4. Paste it into Termius.
5. Press Enter.
6. Wait for the command to finish.
7. Continue to the next command.

Whenever a command asks for information, type your own answer and press Enter.

Some password prompts will hide your typing. This is normal.

**If a command fails, stop and fix the error before continuing.**

If malicious code previously ran on your VPS, rebuild it from a trusted operating system image and rotate exposed credentials before storing production data.

---

# How to Save Files in Nano

Whenever a file opens in your terminal:

1. Paste or edit your content.
2. Press Ctrl + O.
3. Press Enter.
4. Press Ctrl + X.

---

# PART 1 — INITIAL VPS SETUP

Complete this part only once on a fresh VPS.

If your VPS already has Node.js, PM2, Nginx and the deploy user configured, you can start from Step 15A.

If MongoDB is also already configured using this guide, start from Part 2.

---

## STEP 1 — Update VPS

Connect to your VPS as root using Termius.

```bash
apt update
```

```bash
apt upgrade
```

Type `Y` and press Enter if requested.

If a reboot is required, reboot and reconnect as root before continuing.

---

## STEP 2 — Install Required Software

```bash
apt install -y ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot python3-certbot-nginx ufw
```

Enable required services.

```bash
systemctl enable --now nginx cron certbot.timer
```

---

## STEP 3 — Configure Firewall

In your VPS provider's firewall, allow the following ports.

| Port | Purpose |
|---|---|
| 22 | SSH, if using the default port |
| 80 | HTTP |
| 443 | HTTPS |

Keep the following ports private.

| Port | Purpose |
|---|---|
| 27017 | MongoDB |
| 3000–3999 | Frontend applications |
| 5000–5999 | Backend applications |

If you use a custom SSH port, replace 22 with your actual SSH port before enabling the firewall.

```bash
ufw allow 22/tcp
```

```bash
ufw allow 80/tcp
```

```bash
ufw allow 443/tcp
```

```bash
ufw enable
```

Type `y` and press Enter if requested.

Keep your current Termius connection open.

Open another Termius connection and confirm you can still log in before closing the original connection.

**Never open MongoDB port 27017 publicly.**

---

## STEP 4 — Create One Deploy User

Skip this command if the deploy user already exists.

```bash
adduser --disabled-password --gecos "" deploy
```

This creates the following directory.

```text
/home/deploy
```

---

## STEP 5 — Configure Automatic PM2 Recovery

This allows saved applications to start automatically after a VPS reboot.

Skip this command if deploy already has PM2 startup configured.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

---

## STEP 6 — Switch to Deploy User

```bash
sudo -iu deploy
```

Your terminal should now show something similar to:

```text
deploy@your-server:~$
```

---

## STEP 7 — Install NVM

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

```bash
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc
```

```bash
. "$HOME/.nvm/nvm.sh"
```

---

## STEP 8 — Install Node.js

```bash
nvm install 22
```

```bash
nvm alias default 22
```

---

## STEP 9 — Install PM2

```bash
npm install -g pm2@6
```

---

## STEP 10 — Create Required Folders

```bash
install -d -m 700 ~/.ssh ~/projects
```

---

## STEP 11 — Generate GitHub SSH Key

You only need one GitHub SSH key for all repositories accessible to your GitHub account.

This key is separate from your Termius login key.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C production-vps
```

Enter a passphrase.

Enter the same passphrase again.

Remember this passphrase because GitHub operations may ask for it later.

If asked to overwrite an existing SSH key, answer `no`.

---

## STEP 12 — Copy Public SSH Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire output starting with:

```text
ssh-ed25519
```

---

## STEP 13 — Add SSH Key to GitHub

1. Open GitHub.
2. Click your profile picture.
3. Open Settings.
4. Open SSH and GPG keys.
5. Click New SSH key.

Direct link:

https://github.com/settings/keys

Enter the following information.

| Field | Value |
|---|---|
| Title | Production VPS |
| Key type | Authentication Key |
| Key | Paste your public SSH key |

Click Add SSH key.

If your organization requires SSO, authorize the SSH key for that organization.

Prefer a GitHub account with read-only repository access.

Never share your private SSH key.

---

## STEP 14 — Test GitHub Connection

```bash
ssh -T git@github.com
```

On the first connection, compare the displayed fingerprint with GitHub's official fingerprints.

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

If it matches, type:

```text
yes
```

Enter your SSH key passphrase if requested.

Expected result:

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

This means the connection is successful.

The no-shell message and exit code 1 are normal.

---

## STEP 15 — Return to Root

```bash
exit
```

---

# INSTALL SELF-HOSTED MONGODB

Complete Steps 15A–15E only once per VPS.

You can reuse the same MongoDB installation for every future project.

---

## STEP 15A — Install Docker

You must be connected as root.

### Check CPU Compatibility

```bash
grep -qm1 -w avx /proc/cpuinfo && echo Ready || echo 'STOP: AVX unavailable'
```

Expected result:

```text
Ready
```

If AVX is unavailable, stop. Your VPS CPU configuration is incompatible with this MongoDB installation.

### Install Docker

Skip the installation command if Docker is already installed.

```bash
apt update
```

```bash
apt install -y docker.io cron iproute2
```

```bash
systemctl enable --now docker cron
```

### Check Docker

```bash
docker version
```

Confirm Docker Server is running and its version is 28 or newer.

Do not add the deploy user to the Docker group.

### Check MongoDB Port

```bash
ss -Hlt 'sport = :27017'
```

If nothing appears, continue.

If another MongoDB server is already listening, stop and inspect the existing installation.

### Check Existing Containers

```bash
docker ps -a
```

### Check Existing Storage Volumes

```bash
docker volume ls
```

If any of the following already exist, stop before creating another installation.

```text
mongo-rs
mongo-data
mongo-config
```

Do not delete existing database volumes.

---

## STEP 15B — Install MongoDB Community Edition

### Download MongoDB

```bash
docker pull mongo:8.0
```

Wait until the download finishes.

### Create MongoDB Data Storage

```bash
docker volume create mongo-data
```

### Create MongoDB Configuration Storage

```bash
docker volume create mongo-config
```

These volumes keep your database and replica set key persistent across container restarts.

### Generate Private Replica Set Key

Copy the entire command box.

```bash
docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -ec 'test ! -e /data/configdb/rs.key; test ! -e /data/db/WiredTiger; openssl rand -base64 512 > /data/configdb/rs.key; chmod 400 /data/configdb/rs.key; chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
```

This generates the internal authentication key required by the replica set.

Run this command only once.

---

## STEP 15C — Start MongoDB

### Create a Dedicated Docker Network

```bash
docker network create mongo-private
```

Do not attach other application containers to this network.

### Start MongoDB With Authentication

Copy the entire following command.

```bash
docker run -d --restart unless-stopped --name mongo-rs --network mongo-private -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
```

Wait approximately 15 seconds.

### Confirm MongoDB Is Running Locally

```bash
docker port mongo-rs 27017
```

Expected result:

```text
127.0.0.1:27017
```

The `--bind_ip_all` setting applies inside the dedicated Docker network.

The VPS publishes MongoDB only on its localhost address.

**Do not change the port mapping to 0.0.0.0 or remove the 127.0.0.1 prefix.**

---

## STEP 15D — Initialize MongoDB Replica Set

Run this command only once.

```bash
docker exec mongo-rs mongosh --quiet --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

Expected result:

```text
{ ok: 1 }
```

Wait approximately 10 seconds.

### Confirm Replica Set Is Ready

```bash
docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'
```

Expected result:

```text
true
```

If it returns false, wait a few seconds and repeat the last command.

Do not continue until it returns true.

---

## STEP 15E — Create MongoDB Administrator

Create the administrator immediately after initializing the replica set.

This account will manage your databases and database users.

### Administrator Information

| Setting | Value |
|---|---|
| Username | siteAdmin |
| Authentication database | admin |
| Permission | root |
| Password | Your own secure password |

Generate a strong, unique password using your password manager.

Save it securely.

### Create Administrator

```bash
docker exec -it mongo-rs mongosh admin --quiet --eval 'db.createUser({user:"siteAdmin",pwd:passwordPrompt(),roles:["root"]})'
```

Enter your administrator password when prompted.

Your password will remain hidden while typing.

Expected result includes:

```text
ok: 1
```

### Test Administrator Login

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print(db.hello().setName,db.hello().isWritablePrimary)'
```

Enter your MongoDB administrator password.

Expected result:

```text
rs0 true
```

### Important

- Save the administrator password in your password manager.
- Never use this administrator account inside application .env files.
- Never share this password with another project.
- Never commit this password to GitHub.
- Configure Part 8 backups before accepting production data.

---

# ✅ INITIAL VPS AND MONGODB SETUP COMPLETE

Your VPS now has:

- Node.js
- npm
- PM2
- Nginx
- Certbot
- GitHub SSH access
- Docker
- MongoDB Community Edition
- MongoDB authentication
- MongoDB replica set
- Persistent database storage
- Automatic MongoDB restart

You do not need to repeat Part 1 for another project.

If you are moving an existing production database, read Part 9 before continuing.

---

# PART 2 — COMPLETE BACKEND DEPLOYMENT

Complete the entire backend deployment before starting the frontend.

You must be connected as root.

---

## STEP 16 — Configure Backend DNS

Open your domain DNS management panel.

Add the following record.

| Type | Name | Value |
|---|---|---|
| A | api | YOUR_VPS_IPV4 |

Example:

```text
api.example.com
```

You can use another subdomain if required.

If using Cloudflare, select DNS Only during deployment.

Remove incorrect AAAA records if your VPS does not have working IPv6.

---

## STEP 17 — Prepare Your Project Database

Open a fresh Termius connection as root.

Keep this tab open until backend deployment is complete.

Every project will receive its own database and database credentials.

The names are generated automatically from your project name.

Example:

| Project | Database | Database User |
|---|---|---|
| shop | app_shop | user_shop |
| food | app_food | user_food |
| travel | app_travel | user_travel |

You do not need to create another MongoDB server.

---

## STEP 18 — Enter Backend Project Name

```bash
read -rp "Project name: " APP
```

Example answer:

```text
shop
```

Supported characters:

- Lowercase English letters
- Numbers
- Hyphens
- Underscores

Start the project name with a letter or number.

Maximum length is 32 characters.

Valid examples:

```text
shop
shop2026
my-shop
my_shop
```

Remember this project name. You will use the same name during frontend deployment.

---

## STEP 19 — Enter Backend Domain

```bash
read -rp "Hostname without https:// or slash: " SITE
```

Example answer:

```text
api.example.com
```

---

## STEP 20 — Enter Backend Port

```bash
read -rp "Port (5000–5999): " NUM
```

Example answer:

```text
5000
```

Use 5001 for your next project, 5002 for the next one and so on.

---

## STEP 21 — Confirm Backend Project and Port

Copy the entire command box.

```bash
BASE="/home/deploy/projects/$APP"
if [[ ! "$APP" =~ ^[a-z0-9][a-z0-9_-]{0,31}$ ]]; then
  echo "Invalid project name."
elif [[ ! "$SITE" =~ ^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$ ]]; then
  echo "Enter a lowercase hostname without a protocol or path."
elif [[ ! "$NUM" =~ ^5[0-9]{3}$ ]]; then
  echo "Choose a port from 5000 to 5999."
elif [[ -e "$BASE" || -L "$BASE" ]]; then
  echo "Project already exists. Choose another name."
elif [[ -e "/etc/nginx/conf.d/$SITE.conf" || -L "/etc/nginx/conf.d/$SITE.conf" ]]; then
  echo "Nginx configuration already exists. See Part 7."
elif ! LISTENERS=$(ss -Hlt "sport = :$NUM"); then
  echo "Could not check the port."
elif [[ -n "$LISTENERS" ]]; then
  echo "Port $NUM is in use. Choose another port."
else
  echo "Ready"
fi
```

Expected result:

```text
Ready
```

If another message appears, correct the reported issue and repeat the check.

---

## STEP 21A — Create Project Database User

You are still connected as root.

### Generate Project Database Password

Open your password manager and generate a new password with:

- Exactly 40 characters
- Uppercase letters
- Lowercase letters
- Numbers
- No special characters

This particular format allows the guide to generate your MongoDB connection string without additional URL encoding.

Save the password under your project name.

Use a different password for every project.

### Create Database User

Copy the entire command.

```bash
docker exec -it -e PROJECT="$APP" mongo-rs mongosh admin -u siteAdmin --quiet --eval 'const a=process.env.PROJECT; if(!/^[a-z0-9][a-z0-9_-]{0,31}$/.test(a)) throw Error("Invalid project"); const d=db.getSiblingDB("app_"+a); print("Enter new project password"); const p=passwordPrompt(); if(!/^[A-Za-z0-9]{40}$/.test(p)) throw Error("Use 40 letters and digits"); d.createUser({user:"user_"+a,pwd:p,roles:["readWrite"]})'
```

You will be asked for two passwords.

1. Enter your MongoDB administrator password from Step 15E.
2. Enter your new 40-character project database password.

Expected result includes:

```text
ok: 1
```

This creates a database account with read/write access to its own project database.

MongoDB creates the application collections when Prisma initializes the database or the application first writes data.

### Verify Project Database Login

```bash
docker exec -it mongo-rs mongosh "app_$APP" -u "user_$APP" --authenticationDatabase "app_$APP" --quiet --eval 'db.runCommand({connectionStatus:1}).authInfo.authenticatedUsers'
```

Enter your project database password.

Example result:

```text
[ { user: 'user_shop', db: 'app_shop' } ]
```

Your project database credentials are ready.

---

## STEP 22 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

---

## STEP 23 — Create Project Directory

```bash
mkdir "$HOME/projects/$APP"
```

```bash
cd "$HOME/projects/$APP"
```

---

## STEP 24 — Clone Backend Repository

Open your backend GitHub repository.

1. Click Code.
2. Select SSH.
3. Copy the SSH link.

Example:

```text
git@github.com:username/backend.git
```

Run:

```bash
read -rp "Paste only the SSH link: " REPO && git clone -- "$REPO" backend
```

Paste only your backend SSH link when prompted.

Do not include `git clone` in your answer.

The repository will download automatically.

Enter your SSH key passphrase if requested.

Your folder structure will now be:

```text
projects/
└── shop/
    └── backend/
```

---

## STEP 25 — Enter Backend Folder

```bash
cd backend
```

Confirm the required package files exist and protect your environment file from Git.

```bash
test -f package.json && test -f package-lock.json && echo '.env' >> .git/info/exclude && git check-ignore -q .env && echo Ready
```

Expected result:

```text
Ready
```

If Ready does not appear, stop and check whether package.json and package-lock.json exist and whether Git tracks .env.

---

## STEP 26 — Create Backend Environment File

```bash
umask 077 && touch .env && chmod 600 .env && nano .env
```

Paste your production environment variables.

Example only:

```env
NODE_ENV=production
PORT=5000

FRONTEND_BASE_URL=https://example.com

JWT_SECRET="YOUR_SECURE_SECRET"
```

Important:

- Use your actual environment variable names.
- Use the backend port entered in Step 20.
- Include every secret required by your application.
- Configure CORS to allow your frontend domain.
- Use production URLs.
- Do not copy example credentials literally.
- Leave DATABASE_URL out for now.

The next step automatically adds DATABASE_URL.

Save the file.

1. Ctrl + O
2. Enter
3. Ctrl + X

---

## STEP 27 — Automatically Generate MongoDB Connection String

Copy the entire command box.

```bash
(
set -e
read -rsp "Project database password: " PASS
echo
[[ "$PASS" =~ ^[a-zA-Z0-9]{40}$ ]] || { echo "Invalid password format"; exit 1; }
if grep -q DATABASE_URL .env; then echo "Already present. Check .env"; exit 1; fi
printf '\nDATABASE_URL="mongodb://user_%s:%s@127.0.0.1:27017/app_%s?authSource=app_%s&replicaSet=rs0&directConnection=true"\n' "$APP" "$PASS" "$APP" "$APP" >> .env
)
```

Enter your 40-character project database password from Step 21A.

Your DATABASE_URL will automatically be added to your backend .env file.

Example of the generated format:

```env
DATABASE_URL="mongodb://user_shop:PASSWORD@127.0.0.1:27017/app_shop?authSource=app_shop&replicaSet=rs0&directConnection=true"
```

You do not need to manually edit this connection string.

The password remains hidden while typing.

---

## STEP 28 — Install Backend Dependencies

```bash
npm ci --include=dev
```

Wait for installation to finish.

---

## STEP 29 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

---

## STEP 30 — Initialize MongoDB Database

For a new, empty project database, run:

```bash
./node_modules/.bin/prisma db push
```

Expected result:

```text
Your database indexes are now in sync with your Prisma schema.
```

Decline any database reset or data-loss prompt.

**Skip this step for an existing production database unless you have reviewed and approved the database changes.**

---

## STEP 31 — Build Backend

```bash
npm run build
```

Wait until the build finishes successfully.

---

## STEP 32 — Start Backend Using PM2

```bash
PORT="$NUM" NODE_ENV=production pm2 start npm --name "$APP-backend" -- start
```

Wait approximately 10 seconds.

---

## STEP 33 — Confirm Backend Is Running

```bash
ss -Hltpn "sport = :$NUM"
```

Expected example:

```text
127.0.0.1:5000
```

If nothing appears, stop and check your backend logs.

If the backend listens on all interfaces, configure it to bind to 127.0.0.1 before continuing.

---

## STEP 34 — Test Backend

Enter an existing public GET endpoint that normally returns HTTP 200.

```bash
read -rp "Path starting with /: " ROUTE
```

Example answer:

```text
/health
```

If your backend responds successfully on its homepage, enter:

```text
/
```

Run:

```bash
curl -fsS --max-time 15 -o /dev/null -w 'HTTP %{http_code}\n' "http://127.0.0.1:$NUM$ROUTE"
```

Expected result:

```text
HTTP 200
```

A 404 may mean the endpoint is incorrect.

If the backend fails, view your logs.

```bash
pm2 logs "$APP-backend" --lines 30 --nostream
```

Only continue when your backend works.

---

## STEP 35 — Save Backend to PM2

```bash
pm2 save
```

---

## STEP 36 — Return to Root

```bash
exit
```

Stay in the same Termius tab.

---

## STEP 37 — Create Backend Nginx Configuration

Copy the entire following command box, including the final parenthesis.

You do not need to replace anything.

```bash
( set -Cu
cat > "/etc/nginx/conf.d/${SITE:?}.conf" <<EOF
server {
    listen 80;
    server_name $SITE;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:${NUM:?};
        proxy_http_version 1.1;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$remote_addr;
        proxy_set_header X-Forwarded-Proto \$scheme;

        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 90s;
    }
}
EOF
)
```

If the file already exists, stop.

---

## STEP 38 — Test Nginx

```bash
nginx -t
```

Expected result:

```text
syntax is ok
test is successful
```

Do not continue if there are errors or conflicting server name warnings.

---

## STEP 39 — Reload Nginx

```bash
systemctl reload nginx
```

---

## STEP 40 — Install Backend SSL Certificate

Make sure your backend domain points to your VPS.

```bash
certbot --nginx --redirect -d "$SITE"
```

If prompted:

1. Enter your email address.
2. Accept the terms if you agree.
3. Choose whether to receive optional emails.
4. Wait for successful installation.

---

## STEP 41 — Test Live Backend

```bash
echo "https://$SITE"
```

Example:

```text
https://api.example.com
```

Open your browser and visit your working API endpoint.

Example:

```text
https://api.example.com/health
```

Also test an endpoint that accesses your MongoDB database.

---

# ✅ BACKEND DEPLOYMENT COMPLETE

Your backend should now be:

- Running through PM2
- Connected to self-hosted MongoDB
- Using an authenticated database connection
- Using replica set rs0
- Accessible through your API domain
- Protected by HTTPS
- Saved for automatic restart

Do not begin frontend deployment until your backend works through HTTPS.

---

# PART 3 — COMPLETE FRONTEND DEPLOYMENT

Your backend must already be working.

Open a fresh Termius connection as root.

The frontend will be installed inside the same project folder as your backend.

---

## STEP 42 — Configure Frontend DNS and Find Existing Project

Open your domain DNS management panel.

For a main domain, add:

| Type | Name | Value |
|---|---|---|
| A | @ | YOUR_VPS_IPV4 |

For a subdomain, use the appropriate subdomain name instead.

Example:

| Type | Name | Value |
|---|---|---|
| A | admin | YOUR_VPS_IPV4 |

Keep your existing API record.

This guide configures one frontend hostname.

If using Cloudflare, select DNS Only during deployment.

### Find Your Existing Project Name

```bash
ls -1 /home/deploy/projects/
```

Example output:

```text
shop
food
travel
```

Use the exact existing project name in the next step.

---

## STEP 43 — Enter Existing Project Name

Use the same project name you entered during backend deployment.

```bash
read -rp "Project name: " APP
```

Example answer:

```text
shop
```

Do not create a new project name for the frontend.

---

## STEP 44 — Enter Frontend Domain

```bash
read -rp "Hostname without https:// or slash: " SITE
```

Example answer:

```text
example.com
```

Or for a subdomain:

```text
admin.example.com
```

---

## STEP 45 — Enter Frontend Port

```bash
read -rp "Port (3000–3999): " NUM
```

Example answer:

```text
3000
```

Use 3001 for your next project, 3002 for the next one and so on.

Keep this Termius tab open until frontend deployment is complete.

---

## STEP 46 — Confirm Frontend Project and Port

This command checks:

- Valid project name
- Valid frontend hostname
- Valid frontend port
- Existing backend directory
- Existing frontend directory
- Existing Nginx configuration
- Port availability

It does not require api-path or web-path files.

Copy the entire command box.

```bash
BASE="/home/deploy/projects/$APP"
if [[ ! "$APP" =~ ^[a-z0-9][a-z0-9_-]{0,31}$ ]]; then
  echo "Invalid project name."
elif [[ ! "$SITE" =~ ^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$ ]]; then
  echo "Enter a lowercase hostname without a protocol or path."
elif [[ ! "$NUM" =~ ^3[0-9]{3}$ ]]; then
  echo "Choose a port from 3000 to 3999."
elif [[ ! -d "$BASE/backend" ]]; then
  echo "Backend folder missing. Check the project name in Step 43."
elif [[ -e "$BASE/frontend" || -L "$BASE/frontend" ]]; then
  echo "Frontend folder already exists. See Part 7."
elif [[ -e "/etc/nginx/conf.d/$SITE.conf" || -L "/etc/nginx/conf.d/$SITE.conf" ]]; then
  echo "Nginx configuration already exists. See Part 7."
elif ! LISTENERS=$(ss -Hlt "sport = :$NUM"); then
  echo "Could not check the port."
elif [[ -n "$LISTENERS" ]]; then
  echo "Port $NUM is in use. Choose another port."
else
  echo "Ready"
fi
```

Expected result:

```text
Ready
```

If another message appears, follow the relevant instructions.

| Message | Solution |
|---|---|
| Invalid project name | Repeat Step 43 |
| Enter a lowercase hostname | Repeat Step 44 |
| Choose a port | Repeat Step 45 |
| Backend folder missing | Check Step 42 |
| Frontend folder already exists | Follow Part 7 |
| Nginx configuration already exists | Follow Part 7 |
| Port already in use | Choose another port |
| Could not check the port | Check iproute2 installation |

After correcting the problem, repeat Step 46.

---

## STEP 47 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

---

## STEP 48 — Enter Existing Project Folder

```bash
cd "$HOME/projects/$APP"
```

---

## STEP 49 — Clone Frontend Repository

Open your frontend GitHub repository.

1. Click Code.
2. Select SSH.
3. Copy the SSH link.

Example:

```text
git@github.com:username/frontend.git
```

Run:

```bash
read -rp "Paste only the SSH link: " REPO && git clone -- "$REPO" frontend
```

Paste only your frontend SSH link when asked.

Do not include `git clone` in your answer.

The repository will download automatically.

Your project structure will now be:

```text
projects/
└── shop/
    ├── backend/
    └── frontend/
```

---

## STEP 50 — Enter Frontend Folder

```bash
cd frontend
```

Confirm the required package files exist.

```bash
test -f package.json && test -f package-lock.json && echo '.env.production' >> .git/info/exclude && git check-ignore -q .env.production && echo Ready
```

Expected result:

```text
Ready
```

If Ready does not appear, stop and check whether package.json and package-lock.json exist and whether Git tracks .env.production.

---

## STEP 51 — Create Frontend Environment File

```bash
umask 077 && touch .env.production && chmod 600 .env.production && nano .env.production
```

Paste your frontend production environment variables.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

If your API requires an /api prefix:

```env
NEXT_PUBLIC_API_URL=https://api.example.com/api
```

Use the actual environment variable names your frontend code reads.

Include all other required frontend variables.

Never put MongoDB credentials, JWT secrets or private API keys inside NEXT_PUBLIC_ variables.

The frontend should communicate with the backend API.

It should never connect directly to MongoDB from the browser.

Save the file.

1. Ctrl + O
2. Enter
3. Ctrl + X

---

## STEP 52 — Install Frontend Dependencies

```bash
npm ci --include=dev
```

---

## STEP 53 — Build Frontend

```bash
npm run build
```

Wait until the build finishes successfully.

---

## STEP 54 — Start Frontend Using PM2

```bash
pm2 start ./node_modules/next/dist/bin/next --name "$APP-frontend" -- start -H 127.0.0.1 -p "$NUM"
```

Wait approximately 10 seconds.

---

## STEP 55 — Test Frontend

```bash
curl -fsS --max-time 15 -o /dev/null -w 'HTTP %{http_code}\n' "http://127.0.0.1:$NUM/"
```

Expected result:

```text
HTTP 200
```

An intentional HTTP 307 or HTTP 308 redirect is also acceptable if your application normally redirects visitors.

Only continue when the frontend works.

---

## STEP 56 — Save Frontend to PM2

```bash
pm2 save
```

---

## STEP 57 — Return to Root

```bash
exit
```

Stay in the same Termius tab.

---

## STEP 58 — Create Frontend Nginx Configuration

Copy the entire command box, including the final parenthesis.

You do not need to replace anything.

```bash
( set -Cu
cat > "/etc/nginx/conf.d/${SITE:?}.conf" <<EOF
server {
    listen 80;
    server_name $SITE;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:${NUM:?};
        proxy_http_version 1.1;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$remote_addr;
        proxy_set_header X-Forwarded-Proto \$scheme;

        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 90s;
    }
}
EOF
)
```

If the file already exists, stop.

---

## STEP 59 — Test Nginx

```bash
nginx -t
```

Expected result:

```text
syntax is ok
test is successful
```

Do not continue if there are errors or conflicting server name warnings.

---

## STEP 60 — Reload Nginx

```bash
systemctl reload nginx
```

---

## STEP 61 — Install Frontend SSL Certificate

Make sure your frontend domain points to the VPS.

```bash
certbot --nginx --redirect -d "$SITE"
```

Wait for successful certificate installation.

---

## STEP 62 — Test Automatic SSL Renewal

```bash
certbot renew --dry-run
```

Wait for successful completion.

---

## STEP 63 — Test Live Website

```bash
echo "https://$SITE"
```

Example:

```text
https://example.com
```

Open your website in a browser.

Test:

- Website loading
- Login
- Registration
- Loading data from the backend
- Creating and retrieving database records
- Important application features

---

## STEP 64 — Confirm Both Applications Are Running

```bash
sudo -iu deploy
```

```bash
pm2 list
```

Expected example:

```text
shop-backend     online
shop-frontend    online
```

Return to root.

```bash
exit
```

Confirm MongoDB is running.

```bash
docker ps --filter name=mongo-rs
```

After a planned VPS reboot, repeat these checks and test both HTTPS addresses.

---

# 🎉 DEPLOYMENT COMPLETE

Your application is now using:

- Self-hosted MongoDB
- MongoDB authentication
- Replica set rs0
- Independent project database credentials
- Node.js
- PM2
- Nginx
- HTTPS

Your project structure:

```text
/home/deploy/
├── .ssh/
├── .nvm/
├── .pm2/
└── projects/
    └── shop/
        ├── backend/
        │   ├── .env
        │   ├── package.json
        │   └── node_modules/
        └── frontend/
            ├── .env.production
            ├── package.json
            └── node_modules/
```

Your MongoDB storage:

```text
Docker Volumes
├── mongo-data
└── mongo-config
```

Your Nginx configurations:

```text
/etc/nginx/conf.d/
├── api.example.com.conf
└── example.com.conf
```

Complete Part 8 before accepting production data.

---

# PART 4 — UPDATE BACKEND

Whenever you push ordinary backend code changes to GitHub, open a fresh Termius connection as root.

If dependencies or Prisma schema changed, follow Part 6 before building.

### 1. Switch to Deploy User

```bash
sudo -iu deploy
```

### 2. Enter Backend Folder

```bash
read -rp "Project name: " APP && cd "$HOME/projects/${APP:?}/backend"
```

Enter your existing project name.

### 3. Pull Latest Code

```bash
git pull --ff-only
```

### 4. Build Backend

```bash
npm run build
```

### 5. Restart Backend

```bash
pm2 restart "$APP-backend"
```

✅ Backend updated.

Test your API.

You do not need to restart MongoDB.

---

# PART 5 — UPDATE FRONTEND

Whenever you push ordinary frontend code changes to GitHub, open a fresh Termius connection as root.

If dependencies changed, follow Part 6 before building.

A live Next.js build can temporarily cause page-loading errors. For a planned stop, follow Part 6.

### 1. Switch to Deploy User

```bash
sudo -iu deploy
```

### 2. Enter Frontend Folder

```bash
read -rp "Project name: " APP && cd "$HOME/projects/${APP:?}/frontend"
```

Enter your existing project name.

### 3. Pull Latest Code

```bash
git pull --ff-only
```

### 4. Build Frontend

```bash
npm run build
```

### 5. Restart Frontend

```bash
pm2 restart "$APP-frontend"
```

✅ Frontend updated.

Open your website and confirm your latest changes appear.

---

# PART 6 — SPECIAL UPDATES

You do not need these commands for every code update.

Only use the relevant section when necessary.

| What changed? | Additional action |
|---|---|
| Normal backend code | None |
| Normal frontend code | None |
| Backend dependencies | Part 6.1 |
| Frontend dependencies | Part 6.2 |
| Prisma schema | Part 6.3 |
| Backend .env | Part 6.4 |
| Frontend .env.production | Part 6.5 |

---

## 6.1 — Backend Dependencies Changed

Complete Part 4 through the Git pull command.

Then run:

```bash
pm2 stop "$APP-backend"
```

```bash
npm ci --include=dev
```

```bash
./node_modules/.bin/prisma generate
```

```bash
npm run build
```

```bash
pm2 restart "$APP-backend"
```

The backend will be offline during installation and building.

---

## 6.2 — Frontend Dependencies Changed

Complete Part 5 through the Git pull command.

Then run:

```bash
pm2 stop "$APP-frontend"
```

```bash
npm ci --include=dev
```

```bash
npm run build
```

```bash
pm2 restart "$APP-frontend"
```

The frontend will be offline during installation and building.

If you only want to avoid rebuilding while Next.js is running, follow these commands and skip npm ci.

---

## 6.3 — Prisma Schema Changed

Complete Part 4 through the Git pull command.

Then run:

```bash
./node_modules/.bin/prisma generate
```

```bash
npm run build
```

```bash
pm2 restart "$APP-backend"
```

Prisma generate updates Prisma Client.

Database schema and index changes must be handled separately with an appropriate database backup and deployment plan.

Do not automatically run Prisma db push against an existing production database.

Never accept a data-loss warning without understanding the consequences.

---

## 6.4 — Change Backend Environment Variables

Connect as root.

```bash
sudo -iu deploy
```

```bash
read -rp "Project name: " APP && cd "$HOME/projects/${APP:?}/backend"
```

```bash
nano .env
```

Edit your environment variables.

Save:

1. Ctrl + O
2. Enter
3. Ctrl + X

```bash
pm2 restart "$APP-backend"
```

✅ Backend environment updated.

---

## 6.5 — Change Frontend Environment Variables

Connect as root.

```bash
sudo -iu deploy
```

```bash
read -rp "Project name: " APP && cd "$HOME/projects/${APP:?}/frontend"
```

```bash
nano .env.production
```

Edit your environment variables.

Save:

1. Ctrl + O
2. Enter
3. Ctrl + X

```bash
pm2 stop "$APP-frontend"
```

```bash
npm run build
```

```bash
pm2 restart "$APP-frontend"
```

✅ Frontend environment updated.

Next.js public environment variables require a new build.

Keep a secure copy of your previous environment settings.

Do not change application ports through these steps because PM2 and Nginx also use those ports.

---

# PART 7 — TROUBLESHOOTING AND RECOVERY

---

## 7.1 — Check Existing Projects

Run as root:

```bash
ls -la /home/deploy/projects/
```

Run as deploy:

```bash
ls -la ~/projects/
```

---

## 7.2 — Step 46 Says Backend Folder Missing

Check your existing projects.

```bash
ls -la /home/deploy/projects/
```

Enter your existing project name again.

```bash
read -rp "Project name: " APP
```

Check its contents.

```bash
ls -la "/home/deploy/projects/$APP/"
```

You should see:

```text
backend
```

Repeat Step 46 after correcting the project name.

---

## 7.3 — Step 46 Says Frontend Folder Already Exists

If you already cloned your frontend repository but have not started it:

1. Complete Steps 43–45.
2. Complete Step 47.
3. Complete Step 48.
4. Skip Step 49.
5. Continue from Step 50.

If your frontend is already running, use Part 5 to update it.

Do not clone the same repository again.

---

## 7.4 — Port Already in Use

Run as root:

```bash
ss -ltnp "sport = :$NUM"
```

If another application is using the port, choose a different port.

For backend:

```bash
read -rp "New backend port: " NUM
```

For frontend:

```bash
read -rp "New frontend port: " NUM
```

Repeat the relevant availability check.

---

## 7.5 — Nginx Configuration Already Exists

Run as root:

```bash
ls -la /etc/nginx/conf.d/
```

Open the existing configuration.

```bash
nano "/etc/nginx/conf.d/${SITE:?}.conf"
```

Keep existing Certbot settings.

If the configuration belongs to your application and points to the correct port, skip the Nginx creation step.

If it belongs to another application, choose another hostname.

Test the configuration.

```bash
nginx -t
```

Reload only after a successful test.

```bash
systemctl reload nginx
```

---

## 7.6 — View All Running Applications

Connect as root.

```bash
sudo -iu deploy
```

```bash
pm2 list
```

---

## 7.7 — View Backend Logs

Run as deploy.

```bash
read -rp "Project name: " APP
```

```bash
pm2 logs "$APP-backend" --lines 30 --nostream
```

---

## 7.8 — View Frontend Logs

Run as deploy.

```bash
read -rp "Project name: " APP
```

```bash
pm2 logs "$APP-frontend" --lines 30 --nostream
```

---

## 7.9 — Termius Disconnected During Backend Deployment

Reconnect as root.

Repeat Steps 18, 19 and 20 using your original project name, backend domain and backend port.

Skip the new-project availability test when resuming an existing deployment.

Do not recreate an existing database user.

If you need to continue backend application work:

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

```bash
cd "$HOME/projects/${APP:?}/backend"
```

```bash
pm2 list
```

Continue from your last unfinished step.

Do not start an existing application twice.

---

## 7.10 — Termius Disconnected During Frontend Deployment

Reconnect as root.

Repeat Steps 43, 44 and 45 using your original project name, frontend domain and frontend port.

Skip the initial availability test if you already created the frontend folder.

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

```bash
cd "$HOME/projects/${APP:?}/frontend"
```

```bash
pm2 list
```

Continue from your last unfinished step.

---

## 7.11 — Git Pull or Build Failed

If Git pull fails, stop before building.

If npm run build fails, do not restart the application.

Fix the error in your code, push the corrected version to GitHub and repeat the appropriate update section.

- Backend — Part 4
- Frontend — Part 5

Reverting code does not restore database changes.

---

## 7.12 — Website Shows 502 Bad Gateway

Check the running applications as deploy.

```bash
pm2 list
```

Check the affected application's logs.

Confirm that its running port matches the Nginx configuration.

Also confirm MongoDB is running if your backend cannot start without a database connection.

---

## 7.13 — Check MongoDB Status

Run as root.

```bash
docker ps -a --filter name=mongo-rs
```

Look for a running container with the name:

```text
mongo-rs
```

---

## 7.14 — Check MongoDB Logs

Run as root.

```bash
docker logs --tail 30 mongo-rs
```

---

## 7.15 — Check MongoDB Replica Set

Run as root.

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print(db.hello().setName,db.hello().isWritablePrimary)'
```

Enter your administrator password.

Expected result:

```text
rs0 true
```

---

## 7.16 — Start MongoDB If Stopped

Run as root.

```bash
docker start mongo-rs
```

Wait approximately 15 seconds and repeat Part 7.15.

---

## 7.17 — Restart MongoDB

Only restart MongoDB when necessary.

This temporarily interrupts database access for every project using this MongoDB server.

Run as root:

```bash
docker restart mongo-rs
```

Do not delete your MongoDB container volumes.

Do not run rs.initiate() again.

---

## 7.18 — View All Databases

Run as root.

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'db.adminCommand({listDatabases:1,nameOnly:true}).databases'
```

Enter your administrator password.

Example result:

```text
admin
config
local
app_shop
app_food
app_travel
```

An empty application database may not appear until its first collection is created.

---

## 7.19 — Database Authentication Failed

Confirm:

- Your project database username is correct.
- Your project database password is correct.
- Your database name is correct.
- Your authSource matches your project database.
- Your replica set name is rs0.
- MongoDB is running.
- DATABASE_URL is loaded from the correct .env file.

Example connection string format:

```env
DATABASE_URL="mongodb://user_shop:PASSWORD@127.0.0.1:27017/app_shop?authSource=app_shop&replicaSet=rs0&directConnection=true"
```

Never paste your actual database password into chat.

---

## 7.20 — Check VPS Memory

```bash
free -h
```

---

## 7.21 — Check VPS Disk Space

```bash
df -h
```

---

## 7.22 — Check Docker Resource Usage

Run as root.

```bash
docker stats --no-stream mongo-rs
```

---

## 7.23 — Check SSL Certificates

Run as root.

```bash
certbot certificates
```

---

# PART 8 — AUTOMATIC MONGODB BACKUPS

Complete this part once per VPS before accepting production data.

This configuration creates daily compressed backups of all databases.

Backups are stored in:

```text
/var/backups/mongo/
```

The backup system keeps approximately seven days of completed local backups.

IMPORTANT:

Local backups protect against some accidental changes.

They cannot protect you if the entire VPS is destroyed or becomes inaccessible.

Keep encrypted copies outside your VPS as well.

---

## STEP 1 — Create Backup Database User

Open a fresh Termius connection as root.

Generate another unique 40-character password using letters and numbers in your password manager.

Save it as your MongoDB backup password.

Run:

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print("Enter backup password"); db.createUser({user:"dailyBackup",pwd:passwordPrompt(),roles:["backup"]})'
```

Enter:

1. Your MongoDB administrator password.
2. Your new backup password.

Run this command only once.

---

## STEP 2 — Securely Save Backup Credentials

```bash
(
set -eC
umask 077
read -rsp "Backup password: " PASS
echo
[[ "$PASS" =~ ^[A-Za-z0-9]{40}$ ]] || exit 1
printf 'password: "%s"\n' "$PASS" > /root/mongo-backup.yml
)
```

Enter the same 40-character backup password from the previous step.

The password is saved in a root-only configuration file.

---

## STEP 3 — Create Backup Directory

```bash
install -d -m 700 /var/backups/mongo
```

---

## STEP 4 — Create Automatic Daily Backup Script

Copy the entire command box, including the final EOF.

```bash
cat > /etc/cron.daily/mongo-backup <<'EOF'
#!/bin/bash
set -eu
umask 077

cd /var/backups/mongo

file="rs0-$(date -u +%F-%H%M%S).gz"

docker exec -i -u root mongo-rs mongodump --config=/dev/stdin --username=dailyBackup --authenticationDatabase=admin --archive --gzip --oplog < /root/mongo-backup.yml > "$file.partial"

test -s "$file.partial"

mv "$file.partial" "$file"

find . -maxdepth 1 -name 'rs0-*.gz' -type f -mtime +6 -delete
EOF
```

---

## STEP 5 — Enable Backup Script

```bash
chmod 700 /etc/cron.daily/mongo-backup
```

---

## STEP 6 — Run Your First Backup

```bash
/etc/cron.daily/mongo-backup
```

Wait for the backup to finish successfully.

---

## STEP 7 — Confirm Backup Was Created

```bash
ls -lh /var/backups/mongo
```

Expected example:

```text
rs0-2026-12-22-020000.gz
```

Only completed `.gz` files count as successful backups.

A `.partial` file indicates an unfinished or failed backup.

---

## STEP 8 — Protect Your Backups

Arrange encrypted daily backup copies to an independent storage location.

Possible options include:

- Separate backup VPS
- Amazon S3
- Backblaze B2
- Cloud storage with appropriate encryption
- Managed off-server backup service

Your database backup may contain sensitive application records and database authentication information.

Keep backup files private.

Regularly test restoring backups on a separate, isolated MongoDB installation.

Monitor backup failures and available disk space.

---

## Manual Backup Before Important Changes

Whenever you need to create an additional backup, run as root:

```bash
/etc/cron.daily/mongo-backup
```

Verify the backup:

```bash
ls -lh /var/backups/mongo
```

---

# PART 9 — MOVING AN EXISTING DATABASE

Skip this part for completely new projects.

If your existing application already uses another MongoDB server, changing DATABASE_URL will not transfer its existing data.

Running Prisma db push also does not transfer existing database records.

You must migrate your existing data separately.

## Migration Procedure

1. Create a verified backup of the existing database.
2. Complete Steps 15A–15E to install local MongoDB.
3. Configure Part 8 backups.
4. Enter your existing project name using Step 18.
5. Complete Step 21A to create the local project database user.
6. Skip the new-project folder creation and cloning steps.
7. Pause all application processes and workers that write to the original database.
8. Export the original database using compatible MongoDB Database Tools.
9. Restore the application's collections and indexes into the new empty local project database.
10. Exclude unrelated databases and system users.
11. Verify collection counts and indexes.
12. Securely back up your original backend .env outside the repository.
13. Remove the old DATABASE_URL line from the backend .env.
14. Run Step 27 from the existing backend directory using your original project name.
15. Confirm PM2 does not override DATABASE_URL with an old environment value.
16. Restart your backend.
17. Test login, registration, existing records and database writes.
18. Resume production traffic after successful verification.

Keep the original database available until migration is fully verified.

If verification fails, keep writes paused and restore the previous configuration.

Reconcile any new records before switching back.

Never delete the original database immediately after migration.

---

# DEPLOY ANOTHER PROJECT

You do not need to repeat Part 1.

You do not need to:

- Create another deploy user.
- Generate another GitHub SSH key.
- Reinstall Node.js.
- Reinstall PM2.
- Reinstall Nginx.
- Reinstall Docker.
- Reinstall MongoDB.
- Initialize another replica set.
- Create another MongoDB administrator.
- Reconfigure the daily backup script.

Simply follow:

1. Part 2 — Complete backend deployment.
2. Part 3 — Complete frontend deployment.

Use a new project name, different domains and unused ports.

Create a new project database user through Step 21A.

Use the same project name for that project's backend and frontend.

Example:

| Setting | Project 1 | Project 2 |
|---|---|---|
| Project name | shop | food |
| Frontend | shop.com | food.com |
| Backend | api.shop.com | api.food.com |
| Frontend port | 3000 | 3001 |
| Backend port | 5000 | 5001 |
| Frontend PM2 | shop-frontend | food-frontend |
| Backend PM2 | shop-backend | food-backend |
| Database | app_shop | app_food |
| Database user | user_shop | user_food |
| MongoDB port | 27017 | 27017 |
| Replica set | rs0 | rs0 |

The number of projects you can host depends on your VPS memory, CPU, storage, database workload and traffic.

---

# USEFUL MONGODB COMMANDS

Run these commands as root.

## View MongoDB Container

```bash
docker ps --filter name=mongo-rs
```

## Start MongoDB

```bash
docker start mongo-rs
```

## Restart MongoDB

```bash
docker restart mongo-rs
```

## View MongoDB Logs

```bash
docker logs --tail 50 mongo-rs
```

## View Database Resource Usage

```bash
docker stats --no-stream mongo-rs
```

## Open MongoDB Administrator Shell

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin
```

Enter your administrator password.

The following commands run inside the MongoDB shell.

### List Databases

```javascript
show dbs
```

### Check Replica Set Status

```javascript
rs.status()
```

### Check Primary Status

```javascript
db.hello().isWritablePrimary
```

### Exit MongoDB Shell

```javascript
exit
```

---

# IMPORTANT RULES

1. Run Git, npm, Node.js and PM2 commands as deploy.
2. Run Docker, MongoDB administration, Nginx, firewall and Certbot commands as root.
3. Never upload .env files containing secrets to GitHub.
4. Never share your private SSH key.
5. Never reuse application ports across running projects.
6. Never expose MongoDB port 27017 publicly.
7. Never use the MongoDB administrator account in your application.
8. Always create separate database credentials for every project.
9. Never use the same database password for multiple projects.
10. Never delete MongoDB Docker volumes without a verified recovery plan.
11. Never run Prisma database reset commands on production.
12. Never overwrite existing Nginx configurations blindly.
13. Never use pm2 restart all when updating one application.
14. Always run pm2 save after adding a new application.
15. Always stop when a command fails.
16. Always maintain encrypted off-server database backups.
17. Always rebuild Next.js after changing public environment variables.
18. Always complete backend deployment before frontend deployment.
19. Always use the same project name for both applications.
20. Keep backend and frontend inside the same project folder.
21. Make code changes through GitHub and keep the VPS working tree clean.
22. Apply MongoDB, Docker, Node.js and Ubuntu security updates regularly.
23. Test database restoration before relying on backups.
24. Remember that a single-node replica set does not provide automatic failover.

---

# QUICK UPDATE CHEAT SHEET

Replace `shop` with your actual project name.

## Backend Update

```bash
sudo -iu deploy
```

```bash
cd ~/projects/shop/backend
```

```bash
git pull --ff-only
```

```bash
npm run build
```

```bash
pm2 restart shop-backend
```

---

## Frontend Update

```bash
sudo -iu deploy
```

```bash
cd ~/projects/shop/frontend
```

```bash
git pull --ff-only
```

```bash
npm run build
```

```bash
pm2 restart shop-frontend
```

Use Part 6 whenever dependencies, Prisma schema or environment variables change.

You do not need to restart MongoDB after normal application code updates.

---

# QUICK REFERENCE

| What you want to do | Follow |
|---|---|
| Setup a new VPS | Part 1 |
| Install MongoDB only | Steps 15A–15E |
| Create project database | Step 21A |
| Generate DATABASE_URL | Step 27 |
| Deploy backend | Part 2 |
| Deploy frontend | Part 3 |
| Update backend code | Part 4 |
| Update frontend code | Part 5 |
| Update both applications | Part 4, then Part 5 |
| Update backend dependencies | Part 6.1 |
| Update frontend dependencies | Part 6.2 |
| Update Prisma Client | Part 6.3 |
| Change backend environment | Part 6.4 |
| Change frontend environment | Part 6.5 |
| Troubleshoot deployment | Part 7 |
| Check MongoDB | Part 7.13 |
| Check replica set | Part 7.15 |
| Configure daily backups | Part 8 |
| Migrate existing database | Part 9 |
| Deploy another project | Repeat Parts 2 and 3 |

---

# END OF GUIDE
