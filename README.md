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
| Change environment variables | Part 6 |
| Deploy another project | Part 7 |
| Useful commands | Part 8 |
| Recover from failed deployment | Part 9 |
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
- Bash
- Each application has its own package.json and package-lock.json
- Backend supports npm run build and npm start
- Backend uses Prisma with MongoDB Atlas
- Backend loads environment variables from .env
- Backend listens on 127.0.0.1 using PORT
- Frontend uses standard Next.js server deployment
- Your default GitHub branch contains production code

Projects using shared workspace lockfiles, static exports, custom startup commands, separate workers or additional services require corresponding changes.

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

# Multiple Project Planning

You can host multiple projects on the same VPS.

Example:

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

Only host trusted applications together. Every application running as deploy can access the same user's files and GitHub key.

Prefer a GitHub account with read-only access to the repositories you need.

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

If a reboot is required, reboot the VPS and reconnect as root before continuing.

---

## STEP 2 — Install Required Software

```bash
apt install -y ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot python3-certbot-nginx ufw
```

---

## STEP 3 — Enable Required Services

```bash
systemctl enable --now nginx cron certbot.timer
```

---

## STEP 4 — Configure Firewall

In your VPS provider's firewall, allow the following ports.

| Port | Purpose |
|---|---|
| 22 | SSH, if using the default port |
| 80 | HTTP |
| 443 | HTTPS |

Keep all application and database ports private.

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

Open another Termius connection and confirm you can still log in successfully before closing the original connection.

---

## STEP 5 — Create One Deploy User

Skip this command if the deploy user already exists.

```bash
adduser --disabled-password --gecos "" deploy
```

This creates the following directory.

```text
/home/deploy
```

All your projects will be stored inside this user's home directory.

---

## STEP 6 — Configure Automatic PM2 Recovery

This allows saved applications to start automatically after the VPS reboots.

Skip this command if deploy already has PM2 startup configured.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

---

## STEP 7 — Switch to Deploy User

```bash
sudo -iu deploy
```

Your terminal should now show something similar to:

```text
deploy@your-server:~$
```

---

## STEP 8 — Install NVM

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

## STEP 9 — Install Node.js

```bash
nvm install 22
```

```bash
nvm alias default 22
```

---

## STEP 10 — Install PM2

```bash
npm install -g pm2@6
```

---

## STEP 11 — Create Required Folders

```bash
install -d -m 700 ~/.ssh ~/projects
```

---

## STEP 12 — Generate GitHub SSH Key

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

## STEP 13 — Copy Public SSH Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire output starting with:

```text
ssh-ed25519
```

---

## STEP 14 — Add SSH Key to GitHub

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

## STEP 15 — Test GitHub Connection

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

## STEP 16 — Return to Root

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

## STEP 17 — Configure Backend DNS

Open your domain's DNS management panel.

Add the following record.

| Type | Name | Value |
|---|---|---|
| A | api | YOUR_VPS_IPV4 |

Example:

```text
api.shop.com
```

If you use Cloudflare, select DNS Only during deployment.

Remove incorrect AAAA records for this hostname if your VPS does not have working IPv6.

---

## STEP 18 — Configure MongoDB Atlas

1. Open MongoDB Atlas.
2. Select your project.
3. Open Network Access.
4. Click Add IP Address.
5. Enter your VPS outbound public IP address.
6. Save.

Make sure your MongoDB database user has access to the correct database.

Keep your MongoDB Atlas connection string ready.

---

## STEP 19 — Enter Backend Project Name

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

## STEP 20 — Enter Backend Domain

```bash
read -rp "API hostname, no https:// or slash: " SITE
```

Example answer:

```text
api.shop.com
```

---

## STEP 21 — Enter Backend Port

```bash
read -rp "API port, 5000 to 5999: " NUM
```

Example answer:

```text
5000
```

Use 5001 for your next project, 5002 for the next one and so on.

Keep this Termius tab open until the backend deployment is complete.

---

## STEP 22 — Confirm Project Name and Port

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^api\.[a-z0-9.-]+\.[a-z]+$ && "$NUM" =~ ^5[0-9]{3}$ && ! -e "/home/deploy/projects/$APP" && ! -e "/etc/nginx/conf.d/$SITE.conf" ]] && ! ss -Hlt "sport = :$NUM" | grep -q . && echo Ready
```

Expected result:

```text
Ready
```

If Ready does not appear, stop and repeat Steps 19–21 using valid, unused values.

---

## STEP 23 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

---

## STEP 24 — Create Project Directory

```bash
mkdir "$HOME/projects/$APP" && cd "$HOME/projects/$APP"
```

---

## STEP 25 — Clone Backend Repository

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

Paste your backend repository SSH link.

Press Enter.

Enter your SSH key passphrase if requested.

---

## STEP 26 — Enter Backend Folder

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

This command also saves your backend folder location for future updates.

---

## STEP 27 — Create Backend Environment File

```bash
umask 077 && touch .env && chmod 600 .env && nano .env
```

Paste your existing backend production environment variables.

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
- Use the backend port entered in Step 21.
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

## STEP 28 — Confirm Database and Port Configuration

```bash
node --env-file=.env -e 'if(process.env.PORT!==process.env.NUM || process.env.NODE_ENV!=="production") throw Error("Fix PORT or NODE_ENV"); const u=new URL(process.env.DATABASE_URL); if(!u.pathname.slice(1)) throw Error("Missing database name"); console.log(u.hostname,u.pathname)'
```

Confirm the displayed MongoDB cluster and database name are correct.

---

## STEP 29 — Install Backend Dependencies

```bash
npm ci --include=dev
```

Wait for installation to finish.

---

## STEP 30 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

---

## STEP 31 — Initialize MongoDB Database

**Skip this step if your production database already exists.**

Only run this command for a confirmed new, empty database.

```bash
./node_modules/.bin/prisma db push
```

Decline any reset or data-loss prompt.

---

## STEP 32 — Build Backend

```bash
npm run build
```

Wait until the build finishes successfully.

---

## STEP 33 — Start Backend Using PM2

```bash
PORT="$NUM" NODE_ENV=production pm2 start npm --name "$APP-backend" -- start
```

Wait approximately 10 seconds.

---

## STEP 34 — Confirm Backend Is Running

```bash
ss -Hltpn "sport = :$NUM"
```

Expected example:

```text
127.0.0.1:5000
```

If nothing appears, or if it shows 0.0.0.0 or *, stop and correct your backend configuration.

---

## STEP 35 — Test Backend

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

## STEP 36 — Save Backend to PM2

```bash
pm2 save
```

---

## STEP 37 — Return to Root

```bash
exit
```

---

## STEP 38 — Create Backend Nginx Configuration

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

## STEP 39 — Test Nginx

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

## STEP 40 — Reload Nginx

```bash
systemctl reload nginx
```

---

## STEP 41 — Install Backend SSL Certificate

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

## STEP 42 — Test Live Backend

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

You may now close Termius or continue using the current root connection.

---

# PART 3 — COMPLETE FRONTEND DEPLOYMENT

Your backend must already be working.

Connect to your VPS as root.

---

## STEP 43 — Configure Frontend DNS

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

## STEP 44 — Enter Existing Project Name

Use the same project name you entered during backend deployment.

```bash
read -rp "Existing project name: " APP
```

Example answer:

```text
shop
```

---

## STEP 45 — Enter Frontend Domain

```bash
read -rp "Website domain without www or https://: " SITE
```

Example answer:

```text
shop.com
```

---

## STEP 46 — Enter Frontend Port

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

## STEP 47 — Confirm Project and Port

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$SITE" != www.* && "$NUM" =~ ^3[0-9]{3}$ && -f "/home/deploy/projects/$APP/api-path" && ! -e "/home/deploy/projects/$APP/frontend" && ! -e "/etc/nginx/conf.d/$SITE.conf" ]] && ! ss -Hlt "sport = :$NUM" | grep -q . && echo Ready
```

Expected result:

```text
Ready
```

If Ready does not appear, stop and correct your project name, domain or port.

---

## STEP 48 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

---

## STEP 49 — Enter Project Folder

```bash
cd "$HOME/projects/$APP"
```

---

## STEP 50 — Clone Frontend Repository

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

## STEP 51 — Enter Frontend Folder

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

This command also saves your frontend folder location for future updates.

---

## STEP 52 — Create Frontend Environment File

```bash
umask 077 && touch .env.production && chmod 600 .env.production && nano .env.production
```

Paste your frontend production environment variables.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com
```

If your API requires an /api prefix, your configuration might instead be:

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

## STEP 53 — Install Frontend Dependencies

```bash
npm ci --include=dev
```

---

## STEP 54 — Build Frontend

```bash
npm run build
```

Wait until the build finishes successfully.

---

## STEP 55 — Start Frontend Using PM2

```bash
pm2 start ./node_modules/next/dist/bin/next --name "$APP-frontend" -- start -H 127.0.0.1 -p "$NUM"
```

Wait approximately 10 seconds.

---

## STEP 56 — Test Frontend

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

## STEP 57 — Save Frontend to PM2

```bash
pm2 save
```

---

## STEP 58 — Return to Root

```bash
exit
```

---

## STEP 59 — Create Frontend Nginx Configuration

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

## STEP 60 — Test Nginx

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

## STEP 61 — Reload Nginx

```bash
systemctl reload nginx
```

---

## STEP 62 — Install Frontend SSL Certificate

Make sure both your main domain and www domain point to the VPS.

```bash
certbot --nginx --redirect -d "$SITE" -d "www.$SITE"
```

Wait for successful certificate installation.

---

## STEP 63 — Test Automatic SSL Renewal

```bash
certbot renew --dry-run
```

Wait for successful completion.

---

## STEP 64 — Test Live Website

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

## STEP 65 — Test Automatic Server Restart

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

Open your website and API again to confirm both work.

---

# 🎉 DEPLOYMENT COMPLETE

Your application is now available through:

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

## Follow this section whenever you push backend code to GitHub.

You do not need to repeat the original deployment.

You do not need to reinstall Node.js, PM2, Nginx or SSL.

The frontend process will remain running.

The backend will temporarily be offline during installation and building.

Keep a working backup and schedule updates during low traffic.

---

### 1. Connect to VPS

Open a fresh Termius connection as root.

---

### 2. Switch to Deploy User

```bash
sudo -iu deploy
```

---

### 3. Enter Project Name

```bash
read -rp "Project name, e.g. shop: " APP
```

Example answer:

```text
shop
```

---

### 4. Enter Backend Folder

```bash
cd "$(cat "$HOME/projects/$APP/api-path")" && pwd
```

Confirm that the displayed folder belongs to your backend.

---

### 5. Check for Local Changes

```bash
git status --short
```

If nothing appears, continue.

If files appear, stop and resolve the local changes first.

---

### 6. Download Latest GitHub Information

```bash
git fetch origin
```

Enter your GitHub SSH key passphrase if requested.

---

### 7. Confirm Latest Commit

```bash
git log -1 --oneline '@{upstream}'
```

Confirm this is the commit you pushed.

---

### 8. Save Previous Backend Commit

```bash
git rev-parse HEAD > "$HOME/projects/$APP/backend.previous"
```

---

### 9. Stop Backend

```bash
pm2 stop "$APP-backend"
```

---

### 10. Apply Latest Backend Code

```bash
git merge --ff-only '@{upstream}'
```

---

### 11. Install Backend Dependencies

```bash
npm ci --include=dev
```

---

### 12. Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

This regenerates Prisma Client.

If you changed your database schema or indexes, handle those changes separately using an appropriate database backup and deployment plan.

Do not automatically run db push against an existing production database.

---

### 13. Build Backend

```bash
npm run build
```

Wait until the build succeeds.

If the build fails, stop and follow Part 9.

---

### 14. Restart Backend

```bash
pm2 restart "$APP-backend"
```

Wait approximately 10 seconds.

---

### 15. Test Updated Backend

Open your API in a browser.

Example:

```text
https://api.shop.com/health
```

Test a database-backed endpoint and your newly deployed feature.

If the backend fails, view its logs.

```bash
pm2 logs "$APP-backend" --lines 30 --nostream
```

---

### 16. Save PM2

After confirming the backend works:

```bash
pm2 save
```

---

### 17. Return to Root

```bash
exit
```

---

# ✅ BACKEND UPDATE COMPLETE

Your latest backend code is now deployed.

If you only changed backend code, stop here.

If you also pushed frontend code, continue to Part 5.

---

# PART 5 — UPDATE FRONTEND

## Follow this section whenever you push frontend code to GitHub.

You do not need to repeat the original deployment.

The backend process will remain running.

The frontend will temporarily be offline during installation and building.

Keep a working backup and schedule updates during low traffic.

---

### 1. Connect to VPS

Open a fresh Termius connection as root.

---

### 2. Switch to Deploy User

```bash
sudo -iu deploy
```

---

### 3. Enter Project Name

```bash
read -rp "Project name, e.g. shop: " APP
```

Example answer:

```text
shop
```

---

### 4. Enter Frontend Folder

```bash
cd "$(cat "$HOME/projects/$APP/web-path")" && pwd
```

Confirm that the displayed folder belongs to your frontend.

---

### 5. Check for Local Changes

```bash
git status --short
```

If nothing appears, continue.

If files appear, stop and resolve the local changes first.

---

### 6. Download Latest GitHub Information

```bash
git fetch origin
```

Enter your GitHub SSH key passphrase if requested.

---

### 7. Confirm Latest Commit

```bash
git log -1 --oneline '@{upstream}'
```

Confirm this is the commit you pushed.

---

### 8. Save Previous Frontend Commit

```bash
git rev-parse HEAD > "$HOME/projects/$APP/frontend.previous"
```

---

### 9. Stop Frontend

```bash
pm2 stop "$APP-frontend"
```

---

### 10. Apply Latest Frontend Code

```bash
git merge --ff-only '@{upstream}'
```

---

### 11. Install Frontend Dependencies

```bash
npm ci --include=dev
```

---

### 12. Build Frontend

```bash
npm run build
```

Wait until the build succeeds.

If the build fails, stop and follow Part 9.

---

### 13. Restart Frontend

```bash
pm2 restart "$APP-frontend"
```

Wait approximately 10 seconds.

---

### 14. Test Updated Frontend

Open your website.

Example:

```text
https://shop.com
```

Confirm your latest changes appear.

Test that the website can still load data from the backend.

If the frontend fails, view its logs.

```bash
pm2 logs "$APP-frontend" --lines 30 --nostream
```

---

### 15. Save PM2

After confirming the frontend works:

```bash
pm2 save
```

---

### 16. Return to Root

```bash
exit
```

---

# ✅ FRONTEND UPDATE COMPLETE

Your latest frontend code is now deployed.

You can close Termius.

---

# PART 6 — CHANGE ENVIRONMENT VARIABLES

Use this section when you only need to change environment variables.

Keep a secure copy of your previous environment values.

Do not change application ports through this section because PM2 and Nginx also use those ports.

---

## 6.1 — Change Backend Environment Variables

Connect to your VPS as root.

### Switch to Deploy User

```bash
sudo -iu deploy
```

### Enter Project Name

```bash
read -rp "Project name: " APP
```

### Enter Backend Folder

```bash
cd "$(cat "$HOME/projects/$APP/api-path")" && pwd
```

### Open Backend Environment File

```bash
nano .env
```

Edit your environment variables.

Save:

1. Ctrl + O
2. Enter
3. Ctrl + X

### Restart Backend

```bash
pm2 restart "$APP-backend"
```

Test the backend through HTTPS.

### Return to Root

```bash
exit
```

Backend environment update complete.

---

## 6.2 — Change Frontend Environment Variables

Connect to your VPS as root.

### Switch to Deploy User

```bash
sudo -iu deploy
```

### Enter Project Name

```bash
read -rp "Project name: " APP
```

### Enter Frontend Folder

```bash
cd "$(cat "$HOME/projects/$APP/web-path")" && pwd
```

### Open Frontend Environment File

```bash
nano .env.production
```

Edit your environment variables.

Save:

1. Ctrl + O
2. Enter
3. Ctrl + X

### Stop Frontend

```bash
pm2 stop "$APP-frontend"
```

### Rebuild Frontend

```bash
npm run build
```

Wait until the build succeeds.

### Restart Frontend

```bash
pm2 restart "$APP-frontend"
```

Test your website through HTTPS.

### Return to Root

```bash
exit
```

Frontend environment update complete.

Next.js public environment variables require a new build.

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

These commands are optional.

Use them whenever you need to manage your applications.

---

## 8.1 — View All Running Applications

Connect as root.

```bash
sudo -iu deploy
```

```bash
pm2 list
```

---

## 8.2 — View Backend Logs

Run as deploy.

```bash
read -rp "Project name: " APP
```

```bash
pm2 logs "$APP-backend" --lines 50
```

Press Ctrl + C to stop viewing logs.

---

## 8.3 — View Frontend Logs

Run as deploy.

```bash
read -rp "Project name: " APP
```

```bash
pm2 logs "$APP-frontend" --lines 50
```

Press Ctrl + C to stop viewing logs.

---

## 8.4 — Restart Backend Only

Run as deploy.

```bash
read -rp "Project name: " APP
```

```bash
pm2 restart "$APP-backend"
```

---

## 8.5 — Restart Frontend Only

Run as deploy.

```bash
read -rp "Project name: " APP
```

```bash
pm2 restart "$APP-frontend"
```

---

## 8.6 — View CPU and Memory Usage

Run as deploy.

```bash
pm2 monit
```

Press Ctrl + C to exit.

---

## 8.7 — Return to Root

```bash
exit
```

---

## 8.8 — View Available Server Memory

```bash
free -h
```

---

## 8.9 — View Available Disk Space

```bash
df -h
```

---

## 8.10 — Test Nginx Configuration

Run as root.

```bash
nginx -t
```

---

## 8.11 — Reload Nginx

Only run after a successful Nginx configuration test.

```bash
systemctl reload nginx
```

---

## 8.12 — View SSL Certificates

Run as root.

```bash
certbot certificates
```

---

## 8.13 — Test SSL Renewal

Run as root.

```bash
certbot renew --dry-run
```

---

## 8.14 — View Firewall Rules

Run as root.

```bash
ufw status
```

---

# PART 9 — RECOVER FROM A FAILED UPDATE

Only use this section if a GitHub code update failed.

First try to fix the actual error.

If you need to restore the previous working code, use the following instructions.

Your database and environment configuration must remain compatible with the previous version.

These commands restore application code only. They do not restore database changes.

Only proceed if the failed update successfully saved its previous commit.

---

## 9.1 — Restore Previous Backend Code

Open a fresh Termius connection as root.

```bash
sudo -iu deploy
```

```bash
read -rp "Project name: " APP
```

```bash
cd "$(cat "$HOME/projects/$APP/api-path")" && pwd
```

If the backend is still running, stop it.

```bash
pm2 stop "$APP-backend"
```

Restore the previous commit.

```bash
git switch --detach "$(cat "$HOME/projects/$APP/backend.previous")"
```

Install dependencies.

```bash
npm ci --include=dev
```

Generate Prisma Client.

```bash
./node_modules/.bin/prisma generate
```

Build backend.

```bash
npm run build
```

Restart backend after the build succeeds.

```bash
pm2 restart "$APP-backend"
```

Test your backend.

```bash
pm2 save
```

```bash
exit
```

---

## 9.2 — Restore Previous Frontend Code

Open a fresh Termius connection as root.

```bash
sudo -iu deploy
```

```bash
read -rp "Project name: " APP
```

```bash
cd "$(cat "$HOME/projects/$APP/web-path")" && pwd
```

If the frontend is still running, stop it.

```bash
pm2 stop "$APP-frontend"
```

Restore the previous commit.

```bash
git switch --detach "$(cat "$HOME/projects/$APP/frontend.previous")"
```

Install dependencies.

```bash
npm ci --include=dev
```

Build frontend.

```bash
npm run build
```

Restart frontend after the build succeeds.

```bash
pm2 restart "$APP-frontend"
```

Test your frontend.

```bash
pm2 save
```

```bash
exit
```

### Important After Rollback

Rollback leaves Git in detached mode.

Before your next normal update, return to your actual deployment branch during a maintenance window.

For example, if your deployment branch is main, run the following from the correct application folder after stopping the application.

```bash
git switch main
```

Then complete the normal update process for that application.

---

# PART 10 — IF TERMIUS DISCONNECTS

Your downloaded files remain on the VPS.

Your running PM2 applications also continue running.

Temporary terminal variables such as APP, SITE and NUM are lost when the terminal disconnects.

---

## 10.1 — Disconnected During Backend Deployment

Reconnect to your VPS as root.

Repeat Steps 19, 20 and 21 using your original project name, backend domain and backend port.

Skip the original new-project availability test when resuming an existing deployment.

Run:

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

If the backend folder location was never saved, repeat Step 26 instead.

```bash
pm2 list
```

Continue from your last unfinished step.

Do not start an existing application twice.

---

## 10.2 — Disconnected During Frontend Deployment

Reconnect to your VPS as root.

Repeat Steps 44, 45 and 46 using your original project name, frontend domain and frontend port.

Skip the original new-project availability test when resuming an existing deployment.

Run:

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

If the frontend folder location was never saved, repeat Step 51 instead.

```bash
pm2 list
```

Continue from your last unfinished step.

---

## 10.3 — Disconnected During Nginx Configuration

Reconnect as root.

Restore your project name, hostname and port using the previous instructions.

If your Nginx file already exists, open it.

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

Repeat Part 4, Steps 2–4.

```bash
pm2 list
```

Continue from the interrupted update command.

Do not overwrite the saved previous commit.

---

## 10.5 — Disconnected During Frontend Update

Reconnect as root.

Repeat Part 5, Steps 2–4.

```bash
pm2 list
```

Continue from the interrupted update command.

Do not overwrite the saved previous commit.

---

# IMPORTANT RULES

1. Run Git, npm, Node.js and PM2 commands as deploy.
2. Run Nginx, firewall and Certbot commands as root.
3. Never upload .env files containing secrets to GitHub.
4. Never share your private SSH key.
5. Never reuse an application port across running projects.
6. Never expose MongoDB or application ports publicly.
7. Never run Prisma database reset commands on production.
8. Never overwrite existing Nginx configurations blindly.
9. Never use pm2 restart all when updating one application.
10. Always run pm2 save after adding a new application.
11. Always stop when a command fails.
12. Keep database backups enabled where available.
13. Always rebuild Next.js after changing public environment variables.
14. Always complete backend deployment before frontend deployment.
15. Always keep your project names, domains and ports recorded.

---

# QUICK REFERENCE

| What you want to do | Follow |
|---|---|
| Setup VPS for the first time | Part 1 |
| Deploy new backend | Part 2 |
| Deploy new frontend | Part 3 |
| Push backend code and deploy | Part 4 |
| Push frontend code and deploy | Part 5 |
| Update both applications | Part 4, then Part 5 |
| Change backend .env | Part 6.1 |
| Change frontend .env.production | Part 6.2 |
| Host another project | Part 7 |
| View logs or restart applications | Part 8 |
| Restore previous code | Part 9 |
| Recover disconnected terminal | Part 10 |

---

# END OF GUIDE
