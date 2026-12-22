# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server 24.04 LTS | Node.js | Express.js | Prisma | MongoDB Atlas | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Task | Section |
|---|---|
| Setup a new VPS | Part 1 |
| Deploy backend | Part 2 |
| Deploy frontend | Part 3 |
| Update backend after GitHub push | Part 4 |
| Update frontend after GitHub push | Part 5 |
| Update dependencies and environment variables | Part 6 |
| Deploy another project | Part 7 |
| Useful commands | Part 8 |
| Fix failed updates | Part 9 |
| Termius disconnected | Part 10 |

---

# Before Starting

You need:

- Ubuntu Server 24.04 LTS
- Termius installed
- Root access to your VPS
- GitHub repositories
- Domain name
- MongoDB Atlas connection string

This guide assumes:

- Node.js 22
- npm
- Each application has its own package.json and package-lock.json
- Backend supports npm run build and npm start
- Backend uses Prisma with MongoDB Atlas
- Backend loads environment variables from .env
- Backend listens on 127.0.0.1 using PORT
- Frontend uses standard Next.js server deployment
- Your default GitHub branch contains production code

Projects using shared workspace lockfiles, static exports, custom startup commands, Redis or separate workers require additional configuration.

---

# How to Follow This Guide

1. Open Termius.
2. Connect to your VPS as root.
3. Copy one command box.
4. Paste it into Termius.
5. Press Enter.
6. Wait for it to finish.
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

# Multiple Project Planning

You can host multiple projects on the same VPS.

| Project | Frontend | Backend | Frontend Port | Backend Port |
|---|---|---|---|---|
| shop | shop.com | api.shop.com | 3000 | 5000 |
| food | food.com | api.food.com | 3001 | 5001 |
| travel | travel.com | api.travel.com | 3002 | 5002 |
| school | school.com | api.school.com | 3003 | 5003 |

Every project needs a unique project name, domain and port.

All projects will share:

- One VPS
- One deploy user
- One GitHub SSH key
- One Node.js installation
- One PM2 installation
- One Nginx installation

Only host trusted projects together. Every application running as deploy can access the same user's files and GitHub key.

Prefer a GitHub account with read-only access to the required repositories.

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

**Only run the following firewall commands if your SSH port is 22 and this is a fresh VPS.**

If you use a custom SSH port, preserve its existing firewall rule and allow ports 80 and 443.

```bash
ufw default deny incoming
```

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

Skip this command if deploy already exists.

```bash
adduser --disabled-password --gecos "" deploy
```

This creates the following directory.

```text
/home/deploy
```

All projects will be stored inside this user's home directory.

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

If asked to overwrite an existing SSH key, answer `no`. Reuse the existing key if it belongs to your GitHub account.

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
api.shop.com
```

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

Keep your MongoDB Atlas connection string ready.

---

## STEP 18 — Enter Backend Project Name

Use lowercase English letters only.

```bash
read -rp "New project name, lowercase letters: " APP
```

Example answer:

```text
shop
```

Use a project name containing 2–24 lowercase letters.

---

## STEP 19 — Enter Backend Domain

```bash
read -rp "API hostname, no https:// or slash: " SITE
```

Example answer:

```text
api.shop.com
```

---

## STEP 20 — Enter Backend Port

```bash
read -rp "API port, 5000 to 5999: " NUM
```

Example answer:

```text
5000
```

Use 5001 for your next project, 5002 for the next one and so on.

Keep this Termius tab open until backend deployment is complete.

---

## STEP 21 — Confirm Project Name and Port

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^api\.[a-z0-9.-]+\.[a-z]+$ && "$NUM" =~ ^5[0-9]{3}$ && ! -e "/home/deploy/projects/$APP" && ! -e "/etc/nginx/conf.d/$SITE.conf" ]] && ! ss -Hlt "sport = :$NUM" | grep -q . && echo Ready
```

Expected result:

```text
Ready
```

If Ready does not appear, stop and repeat Steps 18–20 using valid, unused values.

---

## STEP 22 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

---

## STEP 23 — Create Project Directory

```bash
mkdir "$HOME/projects/$APP" && cd "$HOME/projects/$APP"
```

---

## STEP 24 — Clone Backend Repository

Open your backend GitHub repository.

1. Click Code.
2. Select SSH.
3. Copy the SSH link.

Example:

```text
git@github.com:username/shop-backend.git
```

Run:

```bash
read -rp "Backend SSH link: " REPO && git clone -- "$REPO" backend
```

Paste your backend SSH link and press Enter.

Enter your SSH key passphrase if requested.

---

## STEP 25 — Enter Backend Folder

```bash
read -rp "Backend folder: " DIR && cd "$HOME/projects/$APP/backend/${DIR:-.}" && test -f package.json && test -f package-lock.json && printf '\n.env\n' >> "$(git rev-parse --git-path info/exclude)" && git check-ignore -q .env && pwd > "$HOME/projects/$APP/api-path" && echo "Folder ready"
```

If package.json is directly inside your repository, simply press Enter.

If your repository looks like this:

```text
repository/
├── backend/
│   ├── package.json
│   └── package-lock.json
└── frontend/
```

Type:

```text
backend
```

Expected result:

```text
Folder ready
```

If this message does not appear, stop and check your folder name, package-lock.json and whether Git tracks your .env file.

This command saves your backend folder location for future updates.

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

DATABASE_URL="mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/shop?retryWrites=true&w=majority"

CLIENT_URL=https://shop.com

JWT_SECRET=YOUR_REAL_SECRET
```

Important:

- Use your actual environment variable names.
- Use the backend port entered in Step 20.
- Include your database name in DATABASE_URL.
- Include all secrets required by your application.
- Configure CORS to allow your frontend domains.
- Use production URLs.
- Do not copy example credentials literally.

Save the file.

1. Ctrl + O
2. Enter
3. Ctrl + X

---

## STEP 27 — Confirm Database and Port Configuration

```bash
node --env-file=.env -e 'if(process.env.PORT!==process.env.NUM || process.env.NODE_ENV!=="production") throw Error("Fix PORT or NODE_ENV"); const u=new URL(process.env.DATABASE_URL); if(!u.pathname.slice(1)) throw Error("Missing database name"); console.log(u.hostname,u.pathname)'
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

If nothing appears, or if it shows 0.0.0.0 or *, stop and correct your backend configuration.

---

## STEP 34 — Test Backend

Enter an existing public GET endpoint that normally returns HTTP 200.

```bash
read -rp "Public API path: " ROUTE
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

If it fails, view your backend logs.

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
https://api.shop.com
```

Open your browser and visit your working API endpoint.

Example:

```text
https://api.shop.com/health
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

Connect to your VPS as root.

---

## STEP 42 — Configure Frontend DNS

Open your domain DNS management panel.

Add the following records.

| Type | Name | Value |
|---|---|---|
| A | @ | YOUR_VPS_IPV4 |
| A | www | YOUR_VPS_IPV4 |

Keep your existing api record.

Your DNS should now look similar to:

| Type | Name | Value |
|---|---|---|
| A | @ | YOUR_VPS_IPV4 |
| A | www | YOUR_VPS_IPV4 |
| A | api | YOUR_VPS_IPV4 |

Remove conflicting records and stale AAAA records if IPv6 is unavailable.

If using Cloudflare, select DNS Only during deployment.

---

## STEP 43 — Enter Existing Project Name

Use the same project name you entered during backend deployment.

```bash
read -rp "Existing project name: " APP
```

Example answer:

```text
shop
```

---

## STEP 44 — Enter Frontend Domain

```bash
read -rp "Website domain without www or https://: " SITE
```

Example answer:

```text
shop.com
```

---

## STEP 45 — Enter Frontend Port

```bash
read -rp "Website port, 3000 to 3999: " NUM
```

Example answer:

```text
3000
```

Use 3001 for your next project, 3002 for the next one and so on.

Keep this Termius tab open until frontend deployment is complete.

---

## STEP 46 — Confirm Project and Port

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$SITE" != www.* && "$NUM" =~ ^3[0-9]{3}$ && -f "/home/deploy/projects/$APP/api-path" && ! -e "/home/deploy/projects/$APP/frontend" && ! -e "/etc/nginx/conf.d/$SITE.conf" ]] && ! ss -Hlt "sport = :$NUM" | grep -q . && echo Ready
```

Expected result:

```text
Ready
```

If Ready does not appear, stop and correct your project name, domain or port.

---

## STEP 47 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

---

## STEP 48 — Enter Project Folder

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
git@github.com:username/shop-frontend.git
```

If your frontend and backend are in the same repository, use the same GitHub SSH link again.

```bash
read -rp "Frontend SSH link: " REPO && git clone -- "$REPO" frontend
```

Paste your frontend repository link.

Enter your SSH key passphrase if requested.

---

## STEP 50 — Enter Frontend Folder

```bash
read -rp "Frontend folder: " DIR && cd "$HOME/projects/$APP/frontend/${DIR:-.}" && test -f package.json && test -f package-lock.json && printf '\n.env.production\n' >> "$(git rev-parse --git-path info/exclude)" && git check-ignore -q .env.production && pwd > "$HOME/projects/$APP/web-path" && echo "Folder ready"
```

If package.json is directly inside your repository, press Enter.

If package.json is inside a folder named frontend, type:

```text
frontend
```

Expected result:

```text
Folder ready
```

If this message does not appear, stop and check your folder name, package-lock.json and whether Git tracks .env.production.

This command saves your frontend folder location for future updates.

---

## STEP 51 — Create Frontend Environment File

```bash
umask 077 && touch .env.production && chmod 600 .env.production && nano .env.production
```

Paste your frontend production environment variables.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com
```

If your API requires an /api prefix:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com/api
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

If the frontend fails, view the logs.

```bash
pm2 logs "$APP-frontend" --lines 30 --nostream
```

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

---

## STEP 58 — Create Frontend Nginx Configuration

Copy the entire command box, including the final parenthesis.

You do not need to replace anything.

```bash
( set -Cu
cat > "/etc/nginx/conf.d/${SITE:?}.conf" <<EOF
server {
    listen 80;
    server_name $SITE www.$SITE;

    location / {
        proxy_pass http://127.0.0.1:${NUM:?};
        proxy_http_version 1.1;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$remote_addr;
        proxy_set_header X-Forwarded-Proto \$scheme;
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

Make sure both your main domain and www domain point to the VPS.

```bash
certbot --nginx --redirect -d "$SITE" -d "www.$SITE"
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
https://shop.com
```

Open your website in a browser.

Test:

- Website loading
- Login
- Registration
- Loading data from the backend
- Important application features

---

## STEP 64 — Test Automatic Server Restart

Complete this test during your first deployment, before accepting users.

A reboot temporarily interrupts every project on your VPS.

Make sure you have access to your VPS provider's recovery console.

Run as root:

```bash
reboot
```

Wait for your VPS to restart.

Reconnect using Termius as root.

```bash
sudo -iu deploy
```

```bash
pm2 list
```

Expected result:

```text
shop-backend     online
shop-frontend    online
```

Return to root.

```bash
exit
```

Open your website and backend again.

---

# 🎉 DEPLOYMENT COMPLETE

Your project is now available through:

```text
Frontend:
https://shop.com

Frontend with WWW:
https://www.shop.com

Backend:
https://api.shop.com
```

Your VPS folder structure will look similar to:

```text
/home/deploy/
├── .ssh/
├── .nvm/
├── .pm2/
└── projects/
    └── shop/
        ├── backend/
        ├── frontend/
        ├── api-path
        └── web-path
```

Your Nginx configurations will be stored in:

```text
/etc/nginx/conf.d/
├── api.shop.com.conf
└── shop.com.conf
```

---

# PART 4 — UPDATE BACKEND

Whenever you push ordinary backend code changes to GitHub, open Termius and connect as root.

### 1. Switch to Deploy User

```bash
sudo -iu deploy
```

### 2. Enter Backend Folder

```bash
read -rp "Project name: " APP && cd "$(cat "$HOME/projects/$APP/api-path")"
```

Type your project name, for example `shop`, and press Enter.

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

If dependencies or Prisma schema changed, follow Part 6 before building.

---

# PART 5 — UPDATE FRONTEND

Whenever you push ordinary frontend code changes to GitHub, open Termius and connect as root.

### 1. Switch to Deploy User

```bash
sudo -iu deploy
```

### 2. Enter Frontend Folder

```bash
read -rp "Project name: " APP && cd "$(cat "$HOME/projects/$APP/web-path")"
```

Type your project name, for example `shop`, and press Enter.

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

A live Next.js build can temporarily cause page-loading errors. For a planned stop or dependency changes, follow Part 6 before building.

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

Use this when you installed, removed or updated npm packages.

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
read -rp "Project name: " APP && cd "$(cat "$HOME/projects/$APP/api-path")"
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
read -rp "Project name: " APP && cd "$(cat "$HOME/projects/$APP/web-path")"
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

# PART 7 — DEPLOY ANOTHER PROJECT

You do not need to repeat Part 1.

You do not need to create another deploy user.

You do not need to generate another GitHub SSH key.

You do not need to reinstall Node.js, PM2 or Nginx.

Simply follow:

1. Part 2 — Complete backend deployment.
2. Part 3 — Complete frontend deployment.

Use different project names, domains and ports.

Example:

| Setting | Project 1 | Project 2 | Project 3 |
|---|---|---|---|
| Name | shop | food | travel |
| Frontend | shop.com | food.com | travel.com |
| Backend | api.shop.com | api.food.com | api.travel.com |
| Frontend port | 3000 | 3001 | 3002 |
| Backend port | 5000 | 5001 | 5002 |
| Frontend PM2 | shop-frontend | food-frontend | travel-frontend |
| Backend PM2 | shop-backend | food-backend | travel-backend |

Your project folders will look similar to:

```text
/home/deploy/projects/
├── shop/
│   ├── backend/
│   ├── frontend/
│   ├── api-path
│   └── web-path
├── food/
│   ├── backend/
│   ├── frontend/
│   ├── api-path
│   └── web-path
└── travel/
    ├── backend/
    ├── frontend/
    ├── api-path
    └── web-path
```

Your PM2 applications will look similar to:

```text
shop-backend       online
shop-frontend      online
food-backend       online
food-frontend      online
travel-backend     online
travel-frontend    online
```

The number of projects you can host depends on your VPS memory, CPU, storage and traffic.

---

# PART 8 — USEFUL COMMANDS

Use these commands whenever needed.

---

## Switch to Deploy User

```bash
sudo -iu deploy
```

---

## View All Running Applications

```bash
pm2 list
```

---

## View Backend Logs

```bash
read -rp "Project name: " APP
```

```bash
pm2 logs "$APP-backend" --lines 50
```

Press Ctrl + C to exit.

---

## View Frontend Logs

```bash
read -rp "Project name: " APP
```

```bash
pm2 logs "$APP-frontend" --lines 50
```

Press Ctrl + C to exit.

---

## Restart Backend Only

```bash
read -rp "Project name: " APP
```

```bash
pm2 restart "$APP-backend"
```

---

## Restart Frontend Only

```bash
read -rp "Project name: " APP
```

```bash
pm2 restart "$APP-frontend"
```

---

## Stop Backend Only

```bash
read -rp "Project name: " APP
```

```bash
pm2 stop "$APP-backend"
```

---

## Stop Frontend Only

```bash
read -rp "Project name: " APP
```

```bash
pm2 stop "$APP-frontend"
```

---

## View Application CPU and Memory Usage

```bash
pm2 monit
```

Press Ctrl + C to exit.

---

## Return to Root

```bash
exit
```

---

## View Available Memory

```bash
free -h
```

---

## View Available Disk Space

```bash
df -h
```

---

## Test Nginx Configuration

```bash
nginx -t
```

---

## Reload Nginx

Only run after a successful configuration test.

```bash
systemctl reload nginx
```

---

## View SSL Certificates

```bash
certbot certificates
```

---

## Test SSL Renewal

```bash
certbot renew --dry-run
```

---

## View Firewall Rules

```bash
ufw status
```

---

# PART 9 — FIX FAILED UPDATES

## Git Pull Failed

Stop before building.

Check the displayed Git error.

Resolve any local file conflicts or GitHub authentication problems before continuing.

---

## Backend Build Failed

Do not restart the backend with a failed build.

Fix the error in your code and push the corrected version to GitHub.

Repeat Part 4.

If dependencies changed, follow Part 6.1.

---

## Frontend Build Failed

Do not restart the frontend with a failed build.

Fix the error in your code and push the corrected version to GitHub.

Repeat Part 5.

If dependencies changed, follow Part 6.2.

---

## Backend Restarted but Is Not Working

Run from your backend update session:

```bash
pm2 logs "$APP-backend" --lines 50
```

Press Ctrl + C to exit.

---

## Frontend Restarted but Is Not Working

Run from your frontend update session:

```bash
pm2 logs "$APP-frontend" --lines 50
```

Press Ctrl + C to exit.

---

## Restore Previous Working Code

1. Revert the faulty changes in GitHub.
2. Push the corrected version to your deployment branch.
3. Follow Part 4 for backend.
4. Follow Part 5 for frontend.
5. Follow Part 6 if dependencies changed.

Reverting code does not restore database changes.

---

## Website Shows 502 Bad Gateway

Switch to deploy if currently connected as root.

```bash
sudo -iu deploy
```

Check applications.

```bash
pm2 list
```

If the affected application is stopped or errored, inspect its logs using Part 8.

Confirm its configured port matches the Nginx configuration.

---

# PART 10 — IF TERMIUS DISCONNECTS

Your downloaded files remain on the VPS.

Your running PM2 applications continue running.

Temporary terminal variables such as APP, SITE and NUM are lost when the terminal disconnects.

---

## 10.1 — Disconnected During Backend Deployment

Reconnect as root.

Repeat Steps 18, 19 and 20 using your original project name, backend domain and backend port.

Skip the new-project availability test when resuming an existing deployment.

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$NUM" =~ ^5[0-9]{3}$ ]] && echo "Ready $APP $SITE $NUM"
```

Confirm the displayed values are correct.

If you need to continue backend application work:

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

```bash
cd "$(cat "$HOME/projects/$APP/api-path")"
```

If the folder location was never saved, repeat Step 25 instead.

```bash
pm2 list
```

Continue from your last unfinished step.

Do not start an existing application twice.

---

## 10.2 — Disconnected During Frontend Deployment

Reconnect as root.

Repeat Steps 43, 44 and 45 using your original project name, frontend domain and frontend port.

Skip the new-project availability test when resuming an existing deployment.

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$NUM" =~ ^3[0-9]{3}$ ]] && echo "Ready $APP $SITE $NUM"
```

Confirm the displayed values are correct.

If you need to continue frontend application work:

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

```bash
cd "$(cat "$HOME/projects/$APP/web-path")"
```

If the folder location was never saved, repeat Step 50 instead.

```bash
pm2 list
```

Continue from your last unfinished step.

---

## 10.3 — Disconnected During Nginx Configuration

Reconnect as root.

Restore your project name, hostname and port using the previous instructions.

If the Nginx file already exists, open it.

```bash
nano "/etc/nginx/conf.d/$SITE.conf"
```

Keep any existing Certbot changes.

Correct configuration errors and save.

```bash
nginx -t
```

Only after a successful test:

```bash
systemctl reload nginx
```

Continue from your unfinished SSL installation or testing step.

---

## 10.4 — Disconnected During Backend Update

Reconnect as root.

Repeat the first two commands from Part 4.

```bash
pm2 list
```

Wait for any previous build to finish.

If you are unsure whether the build succeeded, build again before restarting.

```bash
npm run build
```

```bash
pm2 restart "$APP-backend"
```

---

## 10.5 — Disconnected During Frontend Update

Reconnect as root.

Repeat the first two commands from Part 5.

```bash
pm2 list
```

Wait for any previous build to finish.

If you are unsure whether the build succeeded, build again before restarting.

```bash
npm run build
```

```bash
pm2 restart "$APP-frontend"
```

---

# IMPORTANT RULES

1. Run Git, npm, Node.js and PM2 commands as deploy.
2. Run Nginx, firewall and Certbot commands as root.
3. Never upload .env files containing secrets to GitHub.
4. Never share your private SSH key.
5. Never reuse an application port across running projects.
6. Never expose MongoDB or application ports publicly.
7. Never run Prisma database reset commands on production.
8. Never overwrite an existing Nginx configuration blindly.
9. Never use pm2 restart all when updating one application.
10. Always run pm2 save after adding a new application.
11. Always stop when a command fails.
12. Keep database backups enabled where available.
13. Always rebuild Next.js after changing public environment variables.
14. Always complete backend deployment before frontend deployment.
15. Keep your project names, domains and ports recorded.
16. Make code changes through GitHub and keep the VPS working tree clean.

---

# QUICK UPDATE CHEAT SHEET

For projects where package.json is directly inside the repository, you can also use these simple commands.

Replace `shop` with your actual project name.

## Backend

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

## Frontend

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

If your application is inside a nested repository folder, use Parts 4 and 5 instead.

---

# END OF GUIDE
