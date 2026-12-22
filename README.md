# 🚀 VPS Setup — Frontend & Backend Deployment Using Termius

Ubuntu 24.04 LTS | Node.js | Next.js | Express.js | TypeScript | Prisma | MongoDB Atlas | PM2 | Nginx | SSL

## How to use this guide

- **New VPS:** Start from Part 1.
- **New project on an existing VPS:** Start from Part 2.
- **Update an existing project:** Go to Part 5.
- **Change environment variables:** Go to Part 6.
- **Useful commands:** Go to Part 7.

Open Termius, connect to your VPS and execute one command at a time.

If a command fails, stop and fix the error before continuing.

---

## Deployment Structure

You will use:

- One VPS
- One Linux deployment user
- One GitHub SSH key
- One Node.js installation
- One PM2 installation
- One Nginx installation
- Multiple frontend and backend projects

Example:

| Project | Frontend | Backend | Frontend Port | Backend Port |
|---|---|---|---|---|
| shop | shop.com | api.shop.com | 3000 | 5000 |
| food | food.com | api.food.com | 3001 | 5001 |
| school | school.com | api.school.com | 3002 | 5002 |

Your VPS folder structure will look like:

```text
/home/deploy/
│
├── .ssh/
│   ├── id_ed25519
│   └── id_ed25519.pub
│
├── .nvm/
├── .pm2/
│
└── projects/
    │
    ├── shop/
    │   ├── frontend/
    │   └── backend/
    │
    ├── food/
    │   ├── frontend/
    │   └── backend/
    │
    └── school/
        ├── frontend/
        └── backend/
```

Your PM2 process list will look like:

```text
shop-frontend       online
shop-backend        online
food-frontend       online
food-backend        online
school-frontend     online
school-backend      online
```

---

# PART 1 — INITIAL VPS SETUP

> Complete this part only once per VPS.

## STEP 1 — Login Using Termius

Open Termius.

Go to:

```text
Hosts → New Host
```

Enter:

```text
Label: Production VPS
Address: Your VPS IP
Port: 22
Username: root
Password or SSH Key: Your VPS credentials
```

Save and connect.

If already connected as root, continue to Step 2.

---

## STEP 2 — Update Server

```bash
apt update
```

```bash
apt upgrade
```

Press `Y` when requested.

Wait until installation finishes.

---

## STEP 3 — Install Required Packages

```bash
apt install -y curl wget git nano sudo unzip build-essential ca-certificates nginx certbot python3-certbot-nginx ufw cron
```

---

## STEP 4 — Configure Firewall

These commands assume your SSH port is 22.

If your VPS already has a configured firewall, preserve your existing required rules.

Allow SSH:

```bash
ufw allow 22/tcp
```

Allow HTTP:

```bash
ufw allow 80/tcp
```

Allow HTTPS:

```bash
ufw allow 443/tcp
```

Enable firewall:

```bash
ufw enable
```

Type:

```text
y
```

Press Enter.

If your VPS provider has a separate firewall, allow these same ports there.

Do not publicly open:

```text
3000
3001
5000
5001
6379
27017
```

Nginx will handle public access.

---

## STEP 5 — Enable Required Services

```bash
systemctl enable --now nginx
```

```bash
systemctl enable --now cron
```

```bash
systemctl enable --now certbot.timer
```

---

## STEP 6 — Create One Deployment User

Run this only once.

```bash
adduser --disabled-password --gecos "" deploy
```

If the `deploy` user already exists, skip this command.

All frontend and backend applications will run under this user.

You will continue connecting through your existing Termius root Host and switch to deploy whenever required.

---

## STEP 7 — Configure Automatic Application Startup

Run this once as root.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

This will restore saved PM2 applications after a server reboot.

Skip this step if the deploy user already has PM2 startup configured.

---

## STEP 8 — Switch to Deployment User

```bash
sudo -iu deploy
```

Your terminal should change from:

```text
root@server:~#
```

To:

```text
deploy@server:~$
```

Continue using this user.

---

## STEP 9 — Install NVM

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

## STEP 10 — Install Node.js

```bash
nvm install 22
```

```bash
nvm use 22
```

```bash
nvm alias default 22
```

This guide assumes all your projects support Node.js 22.

---

## STEP 11 — Install PM2

```bash
npm install -g pm2
```

---

## STEP 12 — Create Projects Directory

```bash
mkdir -p ~/projects
```

All your projects will be stored here:

```text
/home/deploy/projects/
```

---

## STEP 13 — Generate One GitHub SSH Key

Run this only once.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "production-vps"
```

When asked for a passphrase, enter one and confirm it.

You may be asked for this passphrase when cloning or pulling repositories.

If an SSH key already exists, do not overwrite it.

Display your public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output.

Example:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAxxxxxxxxxxxx production-vps
```

---

## STEP 14 — Add SSH Key to GitHub Account

Open:

https://github.com/settings/keys

Go to:

```text
GitHub
→ Profile Picture
→ Settings
→ SSH and GPG keys
→ New SSH key
```

Enter:

```text
Title: Production VPS

Key type: Authentication Key

Key: Paste your copied public key
```

Click **Add SSH key**.

If your GitHub organization requires SSO authorization, authorize the key for that organization.

You can now access all repositories available to this GitHub account, subject to organization permissions.

You do not need to create separate deploy keys for every repository.

> Security note: All applications running as deploy can access the same GitHub key and project files. Prefer a dedicated GitHub account with read-only access to the repositories you need.

---

## STEP 15 — Test GitHub Connection

Return to Termius.

```bash
ssh -T git@github.com
```

On the first connection, compare the fingerprint with GitHub's official fingerprints:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

If it matches, type:

```text
yes
```

Expected output:

```text
Hi username! You've successfully authenticated,
but GitHub does not provide shell access.
```

This means GitHub is connected successfully.

---

## STEP 16 — Return to Root

```bash
exit
```

You should now be back to:

```text
root@server:~#
```

---

# ✅ INITIAL VPS SETUP COMPLETE

You do not need to repeat the following for every project:

- Ubuntu setup
- Firewall setup
- Deployment user creation
- Node.js installation
- NVM installation
- PM2 installation
- GitHub SSH key generation
- Nginx installation
- Certbot installation

For every new project, start from Part 2.

---

# PART 2 — CREATE A NEW PROJECT

> Repeat this part for every new full-stack project.

## STEP 17 — Configure Domain DNS

Open your domain provider or Cloudflare.

Go to DNS settings.

Add these records:

| Type | Name | Value |
|---|---|---|
| A | @ | Your VPS IP |
| A | www | Your VPS IP |
| A | api | Your VPS IP |

Example:

```text
shop.com         → 123.45.67.89
www.shop.com     → 123.45.67.89
api.shop.com     → 123.45.67.89
```

All three records use the same VPS IP.

If using Cloudflare, select **DNS Only** during deployment.

---

## STEP 18 — Configure MongoDB Atlas

Open MongoDB Atlas.

Go to:

```text
Network Access
→ Add IP Address
```

Add your VPS outbound public IP address.

Example:

```text
123.45.67.89/32
```

If the VPS IP is already authorized, skip this step.

Use your existing MongoDB Atlas connection string.

You do not need to install MongoDB, MySQL or a replica set on your VPS.

---

## STEP 19 — Enter Project Name

Open Termius and connect as root.

Keep the same Termius tab open throughout the deployment.

Run:

```bash
read -rp "Enter project name: " APP
```

Example input:

```text
shop
```

Press Enter.

Use 2–24 lowercase English letters.

Do not use spaces or special characters.

---

## STEP 20 — Enter Domain Name

```bash
read -rp "Enter domain name: " DOMAIN
```

Example input:

```text
shop.com
```

Do not include:

```text
https://
www.
api.
```

The guide will automatically create the frontend and backend domain configuration.

---

## STEP 21 — Enter Frontend Port

```bash
read -rp "Enter frontend port: " WEB
```

Example:

```text
3000
```

For the next project, use `3001`, then `3002`, and so on.

---

## STEP 22 — Enter Backend Port

```bash
read -rp "Enter backend port: " API
```

Example:

```text
5000
```

For the next project, use `5001`, then `5002`, and so on.

---

## STEP 23 — Check Project Name and Available Ports

Copy the entire block:

```bash
if [[ "$APP" =~ ^[a-z]{2,24}$ && "$DOMAIN" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$WEB" =~ ^3[0-9]{3}$ && "$API" =~ ^5[0-9]{3}$ ]] &&
   [[ ! -e "/home/deploy/projects/$APP" && ! -e "/etc/nginx/conf.d/$DOMAIN.conf" ]] &&
   ! ss -Hlt "( sport = :$WEB or sport = :$API )" | grep -q .; then
  echo "READY"
else
  echo "STOP: Check project name, domain or ports"
fi
```

Expected:

```text
READY
```

If it says STOP, return to Step 19 and use valid, unused values.

---

## STEP 24 — Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" WEB="$WEB" API="$API" DOMAIN="$DOMAIN" bash -i
```

Your terminal should now show:

```text
deploy@server
```

The project name, domain and port numbers are already available inside this session.

---

## STEP 25 — Create Project Folder

```bash
mkdir "$HOME/projects/$APP"
```

```bash
cd "$HOME/projects/$APP"
```

Example folder created:

```text
/home/deploy/projects/shop/
```

---

## STEP 26 — Clone Backend Repository

Open your backend GitHub repository.

Go to:

```text
Code → SSH → Copy
```

Return to Termius.

```bash
read -rp "Paste backend GitHub SSH link: " REPO
```

Paste your repository SSH link.

Example:

```text
git@github.com:username/shop-backend.git
```

Press Enter.

Clone the repository:

```bash
git clone -- "$REPO" backend
```

---

## STEP 27 — Clone Frontend Repository

Open your frontend GitHub repository.

Copy its SSH link.

Return to Termius.

```bash
read -rp "Paste frontend GitHub SSH link: " REPO
```

Example:

```text
git@github.com:username/shop-frontend.git
```

Clone:

```bash
git clone -- "$REPO" frontend
```

If frontend and backend share the same repository, use the same GitHub SSH link for both steps.

Each command downloads the repository's default branch.

Your project structure is now:

```text
/home/deploy/projects/shop/
├── backend/
└── frontend/
```

---

# PART 3 — DEPLOY BACKEND AND FRONTEND

# BACKEND DEPLOYMENT

## STEP 28 — Enter Backend Directory

```bash
read -rp "Backend subfolder, or press Enter: " DIR
```

If your backend has a separate repository, just press Enter.

If your backend is inside a shared repository, type the folder name containing its package.json.

Example:

```text
backend
```

Now run:

```bash
cd "$HOME/projects/$APP/backend/${DIR:-.}"
```

Save the backend directory for future updates:

```bash
pwd > "$HOME/projects/$APP/api-path"
```

---

## STEP 29 — Create Backend Environment File

```bash
umask 077 && nano .env
```

Paste your existing production backend environment variables.

Example:

```env
NODE_ENV=production
PORT=5000

DATABASE_URL="YOUR_MONGODB_ATLAS_CONNECTION_STRING"

JWT_SECRET="YOUR_SECRET"
JWT_REFRESH_SECRET="YOUR_REFRESH_SECRET"

FRONTEND_URL="https://shop.com"
```

Use your actual environment variable names and values.

Remember:

- PORT must match Step 22.
- DATABASE_URL must contain your correct MongoDB Atlas database name.
- Your backend must allow your frontend domain in its CORS configuration.
- Your application should listen on localhost.
- Include all other required environment variables.

Save the file:

```text
Ctrl + O
Enter
Ctrl + X
```

Protect the file:

```bash
chmod 600 .env
```

---

## STEP 30 — Install Backend Dependencies

```bash
npm ci --include=dev
```

This assumes your repository contains `package-lock.json`.

---

## STEP 31 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

### Only for a brand-new empty database

```bash
./node_modules/.bin/prisma db push
```

Skip `db push` if your existing database is already configured.

Stop if Prisma warns about data loss.

---

## STEP 32 — Build Backend

```bash
npm run build
```

Wait for the build to finish.

Do not continue if the build fails.

---

## STEP 33 — Start Backend with PM2

```bash
PORT="$API" NODE_ENV=production pm2 start npm --name "$APP-backend" -- start
```

This uses your existing `npm start` command.

For example, if your project name is `shop`, the PM2 application name becomes:

```text
shop-backend
```

---

## STEP 34 — Test Backend

Wait approximately 10 seconds.

```bash
curl -i --max-time 10 "http://127.0.0.1:$API/"
```

An HTTP response means the server is responding.

A 404 is normal if your backend has no homepage route.

If you receive a connection error or server error, check the logs:

```bash
pm2 logs "$APP-backend" --lines 50 --nostream
```

Fix any application errors before continuing.

---

# FRONTEND DEPLOYMENT — NEXT.JS

## STEP 35 — Enter Frontend Directory

```bash
read -rp "Frontend subfolder, or press Enter: " DIR
```

If your frontend has a separate repository, just press Enter.

If your frontend is inside a shared repository, enter the folder name.

Example:

```text
frontend
```

Now run:

```bash
cd "$HOME/projects/$APP/frontend/${DIR:-.}"
```

Save the frontend directory for future updates:

```bash
pwd > "$HOME/projects/$APP/web-path"
```

---

## STEP 36 — Create Frontend Environment File

```bash
nano .env.production
```

Paste your production frontend environment variables.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com
```

If your API uses an additional route:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com/api/v1
```

Use the exact environment variable name required by your frontend code.

Do not use localhost as your production browser API URL.

Never put MongoDB passwords, JWT signing secrets or private backend credentials in public frontend variables.

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

---

## STEP 37 — Install Frontend Dependencies

```bash
npm ci --include=dev
```

---

## STEP 38 — Build Frontend

```bash
npm run build
```

Wait until the build completes successfully.

If your Next.js build requires a live backend during static page generation, the backend must be reachable through the URL used by that build.

---

## STEP 39 — Start Next.js Frontend with PM2

```bash
pm2 start ./node_modules/next/dist/bin/next --name "$APP-frontend" -- start -H 127.0.0.1 -p "$WEB"
```

For example, if your project name is `shop`, the PM2 application name becomes:

```text
shop-frontend
```

---

## STEP 40 — Test Frontend

Wait approximately 10 seconds.

```bash
curl -I --max-time 10 "http://127.0.0.1:$WEB/"
```

Expected:

```text
HTTP/1.1 200 OK
```

A redirect to your login page may also be valid.

If the application fails:

```bash
pm2 logs "$APP-frontend" --lines 50 --nostream
```

---

## STEP 41 — Check Both Applications

```bash
pm2 list
```

Expected:

```text
shop-backend      online
shop-frontend     online
```

If you already have other deployed projects, they will also appear here.

---

## STEP 42 — Save PM2 Applications

```bash
pm2 save
```

This saves all running applications under the deployment user.

The reboot rule configured earlier will restore them automatically.

---

## STEP 43 — Return to Root

```bash
exit
```

You should now be back to:

```text
root@server
```

Do not close the Termius tab.

Your project information is still available in this original root session.

---

# PART 4 — NGINX AND SSL CONFIGURATION

## STEP 44 — Configure Frontend and Backend Nginx

Copy the entire command below.

You do not need to replace anything.

It automatically uses the domain and ports entered earlier.

```bash
( set -Cu

cat > "/etc/nginx/conf.d/$DOMAIN.conf" <<EOF

# Next.js Frontend

server {
    listen 80;

    server_name $DOMAIN www.$DOMAIN;

    location / {
        proxy_pass http://127.0.0.1:$WEB;

        proxy_http_version 1.1;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-Host \$host;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_set_header X-Forwarded-For \$remote_addr;

        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 90s;
    }
}

# Express Backend

server {
    listen 80;

    server_name api.$DOMAIN;

    client_max_body_size 20M;

    location / {
        proxy_pass http://127.0.0.1:$API;

        proxy_http_version 1.1;

        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-Host \$host;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_set_header X-Forwarded-For \$remote_addr;

        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 90s;
    }
}
EOF

)
```

This configuration supports WebSockets running through your backend.

If your WebSocket server runs independently on another port, it requires an additional configuration.

If the configuration file already exists, stop and inspect it before making changes.

---

## STEP 45 — Test Nginx Configuration

```bash
nginx -t
```

Expected:

```text
syntax is ok
test is successful
```

Do not continue if an error or conflicting server name warning appears.

---

## STEP 46 — Reload Nginx

```bash
systemctl reload nginx
```

---

## STEP 47 — Install SSL Certificate

Make sure all three DNS records point to your VPS.

Run:

```bash
certbot --nginx --redirect -d "$DOMAIN" -d "www.$DOMAIN" -d "api.$DOMAIN"
```

Enter your email address if requested.

Review and accept the terms if you agree.

Wait for certificate installation to finish.

This configures SSL for:

```text
https://shop.com
https://www.shop.com
https://api.shop.com
```

---

## STEP 48 — Get Your Live URLs

```bash
echo "Frontend: https://$DOMAIN"
```

```bash
echo "Backend: https://api.$DOMAIN"
```

Open your frontend URL in a browser.

Try logging in or loading data from your backend.

---

# 🎉 DEPLOYMENT COMPLETE

Your project is now live.

Example:

```text
Frontend: https://shop.com

Backend:  https://api.shop.com
```

Your VPS architecture:

```text
                    INTERNET
                        │
                      NGINX
                        │
           ┌────────────┴────────────┐
           │                         │
       shop.com               api.shop.com
           │                         │
       Port 3000                Port 5000
           │                         │
        Next.js                  Express
           │                         │
           └──────────┬──────────────┘
                      │
                     PM2
                      │
                  deploy user
                      │
                Same Ubuntu VPS
```

You can now close Termius.

Your applications will continue running.

---

# DEPLOY ANOTHER PROJECT

For your next project:

1. Connect to Termius as root.
2. Start from STEP 17.
3. Enter a different project name.
4. Enter a different domain.
5. Enter different available ports.
6. Follow the remaining deployment steps.

Example:

| Setting | Project 1 | Project 2 | Project 3 |
|---|---|---|---|
| Name | shop | food | school |
| Frontend | shop.com | food.com | school.com |
| Backend | api.shop.com | api.food.com | api.school.com |
| Frontend Port | 3000 | 3001 | 3002 |
| Backend Port | 5000 | 5001 | 5002 |

You do not need to generate another GitHub SSH key.

You do not need to create another Linux user.

You do not need to reinstall Node.js or PM2.

---

# PART 5 — UPDATE EXISTING PROJECTS

Use these instructions after pushing new code to GitHub.

Updates modify the existing application folders and may briefly interrupt service.

Keep a current database backup before making database changes.

## STEP 1 — Connect to Termius

Connect as root.

## STEP 2 — Switch to Deploy User

```bash
sudo -iu deploy
```

## STEP 3 — Enter Existing Project Name

```bash
read -rp "Enter project name: " APP
```

Example:

```text
shop
```

Now choose which application you want to update.

---

# UPDATE BACKEND

## STEP 4 — Enter Backend Directory

```bash
cd "$(cat "$HOME/projects/$APP/api-path")"
```

## STEP 5 — Pull Latest Code

```bash
git pull --ff-only
```

## STEP 6 — Install Dependencies

```bash
npm ci --include=dev
```

## STEP 7 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

## STEP 8 — Build Backend

```bash
npm run build
```

If you changed your database schema, review those changes separately before restarting.

Do not automatically push potentially destructive schema changes.

## STEP 9 — Restart Backend

```bash
pm2 restart "$APP-backend"
```

## STEP 10 — Save

```bash
pm2 save
```

✅ Backend updated.

---

# UPDATE FRONTEND

If you are already logged in as deploy and have entered your project name, continue below.

Otherwise, complete Steps 1–3 of Part 5 first.

## STEP 4 — Enter Frontend Directory

```bash
cd "$(cat "$HOME/projects/$APP/web-path")"
```

## STEP 5 — Pull Latest Code

```bash
git pull --ff-only
```

## STEP 6 — Install Dependencies

```bash
npm ci --include=dev
```

## STEP 7 — Build Frontend

```bash
npm run build
```

## STEP 8 — Restart Frontend

```bash
pm2 restart "$APP-frontend"
```

## STEP 9 — Save

```bash
pm2 save
```

✅ Frontend updated.

---

# QUICK UPDATE COMMANDS

Use these shortcuts for routine code updates without database schema changes.

## Login as deploy

```bash
sudo -iu deploy
```

## Enter project name

```bash
read -rp "Enter project name: " APP
```

## Update backend in one command

```bash
cd "$(cat "$HOME/projects/$APP/api-path")" && git pull --ff-only && npm ci --include=dev && ./node_modules/.bin/prisma generate && npm run build && pm2 restart "$APP-backend"
```

## Update frontend in one command

```bash
cd "$(cat "$HOME/projects/$APP/web-path")" && git pull --ff-only && npm ci --include=dev && npm run build && pm2 restart "$APP-frontend"
```

## Check applications

```bash
pm2 list
```

## Save

```bash
pm2 save
```

---

# PART 6 — UPDATE ENVIRONMENT VARIABLES

## STEP 1 — Login as deploy

```bash
sudo -iu deploy
```

## STEP 2 — Enter project name

```bash
read -rp "Enter project name: " APP
```

---

## Change Backend Environment Variables

Enter backend:

```bash
cd "$(cat "$HOME/projects/$APP/api-path")"
```

Open environment file:

```bash
nano .env
```

Make your changes.

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

Restart backend:

```bash
pm2 restart "$APP-backend"
```

If you change the application port, also update its PM2 port configuration and Nginx proxy settings.

---

## Change Frontend Environment Variables

Enter frontend:

```bash
cd "$(cat "$HOME/projects/$APP/web-path")"
```

Open environment file:

```bash
nano .env.production
```

Make your changes.

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

Rebuild frontend:

```bash
npm run build
```

Restart frontend:

```bash
pm2 restart "$APP-frontend"
```

---

# PART 7 — USEFUL COMMANDS

## Login to Deploy User

```bash
sudo -iu deploy
```

## Return to Root

```bash
exit
```

## View All Projects

Run as deploy:

```bash
ls ~/projects
```

## View All Running Applications

```bash
pm2 list
```

## Select Project

```bash
read -rp "Enter project name: " APP
```

## View Backend Logs

```bash
pm2 logs "$APP-backend"
```

## View Frontend Logs

```bash
pm2 logs "$APP-frontend"
```

## View Last 100 Backend Logs

```bash
pm2 logs "$APP-backend" --lines 100 --nostream
```

## View Last 100 Frontend Logs

```bash
pm2 logs "$APP-frontend" --lines 100 --nostream
```

## Exit Live Logs

```text
Ctrl + C
```

## Restart Backend

```bash
pm2 restart "$APP-backend"
```

## Restart Frontend

```bash
pm2 restart "$APP-frontend"
```

## Restart Both Applications of One Project

```bash
pm2 restart "$APP-backend" "$APP-frontend"
```

## Stop Backend

```bash
pm2 stop "$APP-backend"
```

## Stop Frontend

```bash
pm2 stop "$APP-frontend"
```

## Start Stopped Backend

```bash
pm2 start "$APP-backend"
```

## Start Stopped Frontend

```bash
pm2 start "$APP-frontend"
```

## Save PM2 Processes

```bash
pm2 save
```

## Monitor Application Resources

```bash
pm2 monit
```

> Avoid using pm2 restart all, pm2 stop all or pm2 delete all unless you intentionally want to affect every project on your VPS.

---

# PART 8 — USEFUL ROOT COMMANDS

Run these commands as root.

## Check Server Memory

```bash
free -h
```

## Check Server Storage

```bash
df -h /
```

## Check Running Ports

```bash
ss -ltnp
```

## Check Server Uptime

```bash
uptime
```

## Check Firewall

```bash
ufw status
```

## Check Nginx Status

```bash
systemctl status nginx --no-pager
```

## View All Nginx Domain Configurations

```bash
ls -la /etc/nginx/conf.d/
```

## Edit Existing Domain Configuration

```bash
read -rp "Enter domain name: " DOMAIN
```

```bash
nano "/etc/nginx/conf.d/$DOMAIN.conf"
```

## Test and Reload Nginx

```bash
nginx -t && systemctl reload nginx
```

## View Nginx Error Logs

```bash
tail -100 /var/log/nginx/error.log
```

## Check SSL Certificates

```bash
certbot certificates
```

## Test Automatic SSL Renewal

```bash
certbot renew --dry-run
```

---

# QUICK REMINDER

| What you want to do | Where to start |
|---|---|
| Set up a fresh VPS | Part 1 |
| Deploy a new full-stack project | Part 2 |
| Configure backend and frontend | Part 3 |
| Configure Nginx and SSL | Part 4 |
| Update existing code | Part 5 |
| Update environment variables | Part 6 |
| Manage PM2 applications | Part 7 |
| Manage server and Nginx | Part 8 |

---

# IMPORTANT RULES

- Use one deployment user for all trusted projects.
- Use one GitHub account SSH key.
- Use unique project names.
- Use unique frontend and backend ports.
- Run application commands as deploy.
- Run server configuration commands as root.
- Never commit production environment variables.
- Never expose application or database ports publicly.
- Never run npm commands as root.
- Never automatically accept database data loss.
- Enable MongoDB Atlas backups.
- Always run pm2 save after adding a new application.
- Always stop when a deployment command fails.

---

# Happy Deploying! 🚀
