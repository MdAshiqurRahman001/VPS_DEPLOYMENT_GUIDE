# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server | Node.js | Express.js | Prisma | MongoDB Atlas | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Task | Section |
|---|---|
| Setup a fresh VPS | Part 1 |
| Deploy backend | Part 2 |
| Deploy frontend | Part 3 |
| Update backend after GitHub push | Part 4 |
| Update frontend after GitHub push | Part 5 |
| Update dependencies and environment variables | Part 6 |
| Troubleshooting and recovery | Part 7 |

---

# Before Starting

You need:

- Ubuntu VPS
- Termius installed
- Root access to your VPS
- GitHub repositories
- Domain name
- MongoDB Atlas connection string

This guide assumes:

- Bash
- Node.js 22
- npm
- Separate backend and frontend repositories
- Each repository contains package.json and package-lock.json at its root
- Backend supports npm run build and npm start
- Backend uses Prisma with MongoDB Atlas
- Backend loads environment variables from .env
- Backend listens on 127.0.0.1 using PORT
- Frontend uses standard Next.js server deployment
- Your default GitHub branch contains production code

Projects using different frameworks, shared workspace lockfiles, custom startup commands or additional services require corresponding changes.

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

**If a command fails, stop and fix the error before continuing.**

GitHub, DNS and MongoDB Atlas account settings must be configured through their respective websites.

---

# How to Save Files in Nano

Whenever a file opens in your terminal:

1. Paste or edit your content.
2. Press Ctrl + O.
3. Press Enter.
4. Press Ctrl + X.

---

# Project Folder Structure

Every project will have one main folder containing its backend and frontend.

```text
/home/deploy/projects/
└── shop/
    ├── backend/
    └── frontend/
```

For multiple projects:

```text
/home/deploy/projects/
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

| Project | Frontend | Backend | Frontend Port | Backend Port |
|---|---|---|---|---|
| shop | shop.com | api.shop.com | 3000 | 5000 |
| food | food.com | api.food.com | 3001 | 5001 |
| travel | travel.com | api.travel.com | 3002 | 5002 |
| school | school.com | api.school.com | 3003 | 5003 |

These are examples. Enter your actual project information when prompted.

Every project needs a unique project name, domains and ports.

All projects will share:

- One VPS
- One deploy user
- One GitHub SSH key
- One Node.js installation
- One PM2 installation
- One Nginx installation

Only host trusted projects together. Every application running as deploy can access the same user's files and GitHub key.

Use a clean server and keep credentials out of GitHub.

---

# PART 1 — INITIAL VPS SETUP

**Complete this part only once on a fresh VPS.**

If your VPS is already configured using this guide, skip directly to Part 2.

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

Keep application and database ports private.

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

# ✅ INITIAL VPS SETUP COMPLETE

You do not need to repeat Part 1 when deploying another project on this VPS.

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

Remove incorrect AAAA records for this hostname if your VPS does not have working IPv6.

---

## STEP 17 — Configure MongoDB Atlas

1. Open MongoDB Atlas.
2. Select your project.
3. Open Network Access.
4. Click Add IP Address.
5. Enter your VPS outbound public IP address.
6. Save.

Make sure your MongoDB database user has permission to access the correct database.

Get your connection string from:

```text
MongoDB Atlas → Connect → Drivers
```

Keep your connection string ready.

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

Examples:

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

Keep this Termius tab open until backend deployment is complete.

---

## STEP 21 — Confirm Backend Project and Port

Copy the entire command box.

```bash
BASE="/home/deploy/projects/$APP"
if [[ ! "$APP" =~ ^[a-z0-9][a-z0-9_-]*$ ]]; then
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

If you receive another message, correct the reported problem and repeat the check.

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
read -rp "GitHub SSH link: " REPO
```

Paste your backend SSH link and press Enter.

```bash
git clone -- "$REPO" backend
```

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

DATABASE_URL="mongodb+srv://USERNAME:PASSWORD@HOST/DATABASE?retryWrites=true&w=majority"

FRONTEND_BASE_URL="https://example.com"

JWT_SECRET="YOUR_SECURE_SECRET"
```

Important:

- Use your actual environment variable names.
- Use the backend port entered in Step 20.
- Include your database name in DATABASE_URL.
- URL-encode special characters in your database password.
- Include all secrets required by your application.
- Configure CORS to allow your frontend domain.
- Use production URLs.
- Do not copy example credentials literally.

Save the file.

1. Ctrl + O
2. Enter
3. Ctrl + X

---

## STEP 27 — Confirm Database and Port Configuration

```bash
node -e 'const e=require("node:util").parseEnv(require("node:fs").readFileSync(".env","utf8")); if(e.PORT!==process.env.NUM || e.NODE_ENV!=="production") throw Error("Fix PORT or NODE_ENV"); const u=new URL(e.DATABASE_URL); if(u.pathname.length<2) throw Error("Missing database name"); console.log(u.hostname,u.pathname)'
```

Confirm the displayed MongoDB cluster and database name are correct.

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

**Skip this step if your production database already exists.**

Only run this command for a confirmed new, empty database.

```bash
./node_modules/.bin/prisma db push
```

Decline any reset or data-loss prompt.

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

If it listens on all interfaces, configure your backend to bind to 127.0.0.1 before continuing.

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
- Connected to MongoDB Atlas
- Accessible through your API domain
- Protected by HTTPS
- Saved for automatic restart

**Do not begin frontend deployment until your backend works through HTTPS.**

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

Example answer for a main domain:

```text
example.com
```

Example answer for a subdomain:

```text
admin.example.com
```

Enter only your intended frontend hostname.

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
- Existing backend folder
- Existing frontend folder
- Existing Nginx configuration
- Port availability

It does not require an api-path or web-path file.

Copy the entire command box.

```bash
BASE="/home/deploy/projects/$APP"
if [[ ! "$APP" =~ ^[a-z0-9][a-z0-9_-]*$ ]]; then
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

If another message appears, follow the relevant instructions below.

| Message | Solution |
|---|---|
| Invalid project name | Repeat Step 43 |
| Enter a lowercase hostname | Repeat Step 44 |
| Choose a port | Repeat Step 45 |
| Backend folder missing | Check Step 42 and repeat Step 43 |
| Frontend folder already exists | Follow Part 7 |
| Nginx configuration already exists | Follow Part 7 |
| Port already in use | Choose another port in Step 45 |
| Could not check the port | Check that iproute2 is installed |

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

You are now inside the same project folder that contains your backend.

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
read -rp "GitHub SSH link: " REPO
```

Paste your frontend SSH link.

```bash
git clone -- "$REPO" frontend
```

Enter your SSH key passphrase if requested.

Your project folder structure will now be:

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

Include all other required environment variables.

Never put private credentials, database passwords or private API keys inside NEXT_PUBLIC_ variables.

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

After a planned VPS reboot, repeat this check and test both HTTPS addresses.

---

# 🎉 DEPLOYMENT COMPLETE

Your project is now available through:

```text
Frontend:
https://example.com

Backend:
https://api.example.com
```

Your VPS folder structure:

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

Your Nginx configurations:

```text
/etc/nginx/conf.d/
├── api.example.com.conf
└── example.com.conf
```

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

Database schema and index changes must be handled separately with an appropriate production database backup and deployment plan.

Do not automatically run Prisma db push against an existing production database.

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

## 7.4 — Step 46 Says Port Already in Use

Run as root:

```bash
ss -ltnp "sport = :$NUM"
```

If another application is using the port, choose a different port.

```bash
read -rp "New frontend port: " NUM
```

Repeat Step 46.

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

Check the affected application's logs using Part 7.7 or Part 7.8.

Confirm that its running port matches the Nginx configuration.

---

# DEPLOY ANOTHER PROJECT

You do not need to repeat Part 1.

You do not need to create another deploy user.

You do not need to generate another GitHub SSH key.

You do not need to reinstall Node.js, PM2 or Nginx.

Simply follow:

1. Part 2 — Complete backend deployment.
2. Part 3 — Complete frontend deployment.

Use a new project name, different domains and unused ports.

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

The number of projects you can host depends on your VPS memory, CPU, storage and traffic.

---

# IMPORTANT RULES

1. Run Git, npm, Node.js and PM2 commands as deploy.
2. Run Nginx, firewall and Certbot commands as root.
3. Never upload .env files containing secrets to GitHub.
4. Never share your private SSH key.
5. Never reuse application ports across running projects.
6. Never expose MongoDB or application ports publicly.
7. Never run Prisma database reset commands on production.
8. Never overwrite existing Nginx configurations blindly.
9. Never use pm2 restart all when updating one application.
10. Always run pm2 save after adding a new application.
11. Always stop when a command fails.
12. Keep database backups enabled where available.
13. Always rebuild Next.js after changing public environment variables.
14. Always complete backend deployment before frontend deployment.
15. Always use the same project name for both applications.
16. Keep backend and frontend inside the same project folder.
17. Make code changes through GitHub and keep the VPS working tree clean.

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

---

# END OF GUIDE
