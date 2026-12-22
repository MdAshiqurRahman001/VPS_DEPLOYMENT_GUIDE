# Deploy Frontend and Backend on the Same VPS Using Termius

Ubuntu 24.04 | Node.js | Express | React | Next.js | Vite | MongoDB Atlas | Prisma | PM2 | Nginx | SSL

## How to follow this guide

- Open Termius.
- Connect to your VPS as root.
- Copy one command at a time.
- Press Enter.
- Wait for completion.
- If an error appears, stop.

Your code should already be ready on GitHub.

This guide assumes npm, Node.js 22 and a package-lock.json in each application folder.

---

# Understand your setup

You will deploy two applications for every project.

| Application | Example name | Port | Domain |
|---|---|---|---|
| Backend | shopapi | 5000 | api.example.com |
| Frontend | shopweb | 3000 | example.com |

Both applications will run on the same VPS.

For additional projects:

| Application | Name | Port |
|---|---|---|
| Project 1 Backend | shopapi | 5000 |
| Project 1 Frontend | shopweb | 3000 |
| Project 2 Backend | foodapi | 5001 |
| Project 2 Frontend | foodweb | 3001 |
| Project 3 Backend | schoolapi | 5002 |
| Project 3 Frontend | schoolweb | 3002 |

Always use a different name and port for each application.

---

# PART 1 — INITIAL VPS SETUP

Do this only once per VPS.

If you already completed the server setup, start from Part 2.

## Step 1 — Update server

```bash
apt update
```

## Step 2 — Install required packages

```bash
apt install -y git curl ca-certificates build-essential cron nano sudo nginx certbot python3-certbot-nginx
```

## Step 3 — Start Nginx and Cron

```bash
systemctl enable --now nginx cron
```

---

# PART 2 — CONNECT YOUR DOMAIN

Open your domain provider or Cloudflare.

Go to DNS settings.

Create these records for your project.

| Type | Name | Value |
|---|---|---|
| A | @ | Your VPS IP |
| A | api | Your VPS IP |

Example:

```text
example.com       → 123.45.67.89
api.example.com   → 123.45.67.89
```

Both use the same IP address.

If using Cloudflare, select DNS Only during deployment.

Make sure your VPS provider allows ports 80 and 443.

Keep application ports 3000, 5000 and similar internal ports private.

Return to Termius.

---

# PART 3 — DEPLOY BACKEND

## Step 4 — Enter backend project name

```bash
read -rp "Enter backend name: " APP
```

Type your backend name.

Example:

```text
shopapi
```

Use lowercase English letters only.

Press Enter.

## Step 5 — Create backend user

```bash
adduser --disabled-password --gecos "" "$APP"
```

If the username already exists, stop and choose a new project name.

## Step 6 — Enter backend port

```bash
read -rp "Enter backend port: " PORT
```

Example:

```text
5000
```

Press Enter.

## Step 7 — Enter backend domain

```bash
read -rp "Enter backend domain: " DOMAIN
```

Example:

```text
api.example.com
```

Do not include https:// or a trailing slash.

## Step 8 — Switch to backend user

```bash
cd "/home/$APP" && sudo -Hu "$APP" env PORT="$PORT" bash -i
```

Your terminal should now display your backend username.

Stay in this same Termius tab.

## Step 9 — Install NVM

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

## Step 10 — Enable NVM

```bash
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc
```

## Step 11 — Load NVM

```bash
. "$HOME/.nvm/nvm.sh"
```

## Step 12 — Install Node.js

```bash
nvm install 22
```

## Step 13 — Install PM2

```bash
npm install -g pm2
```

## Step 14 — Generate GitHub SSH key

```bash
ssh-keygen -q -t ed25519 -N '' -f ~/.ssh/id_ed25519
```

## Step 15 — Copy your GitHub public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output.

Open your backend GitHub repository.

Go to:

```text
Settings
→ Deploy keys
→ Add deploy key
```

Enter:

```text
Title: Backend VPS
```

Paste the public key.

Leave write access unchecked.

Click Add key.

Return to Termius.

## Step 16 — Enter backend GitHub repository link

Open your backend GitHub repository.

Click:

```text
Code → SSH → Copy
```

Run:

```bash
read -rp "Paste backend GitHub SSH link: " REPO
```

Paste your repository link.

Example:

```text
git@github.com:username/shop-backend.git
```

Press Enter.

## Step 17 — Download backend code

```bash
git clone -- "$REPO" ~/project
```

If GitHub asks you to confirm its fingerprint, compare it with:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

If it matches, type yes and press Enter.

## Step 18 — Enter backend folder

```bash
read -rp "Backend folder, or press Enter if separate repository: " DIR
```

If your backend has its own repository, simply press Enter.

If both frontend and backend are in the same repository, enter your backend folder name.

Example:

```text
backend
```

Now run:

```bash
cd "$HOME/project/${DIR:-.}"
```

## Step 19 — Configure MongoDB Atlas

Open MongoDB Atlas.

Go to:

```text
Network Access
→ Add IP Address
```

Add your VPS outbound public IP address.

Wait until the IP is active.

Return to Termius.

## Step 20 — Create backend environment file

```bash
umask 077 && nano .env
```

Paste your actual backend production environment variables.

Example:

```env
NODE_ENV=production

PORT=5000

DATABASE_URL="YOUR_MONGODB_ATLAS_CONNECTION_STRING"

JWT_SECRET="YOUR_SECRET"

FRONTEND_URL="https://example.com"
```

Use the variable names your application actually expects.

Make sure:

- PORT matches Step 6.
- DATABASE_URL contains your actual Atlas connection string.
- Your backend CORS configuration allows your frontend domain.
- Your frontend URL uses HTTPS.
- Your backend listens on 127.0.0.1.

Save the file:

```text
Ctrl + O
Enter
Ctrl + X
```

## Step 21 — Protect environment file

```bash
chmod 600 .env
```

## Step 22 — Install backend dependencies

```bash
npm ci --include=dev
```

## Step 23 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

## Step 24 — Initialize database

Only run this if your MongoDB database is new and empty.

Skip this step if your existing database is already configured.

```bash
./node_modules/.bin/prisma db push
```

Stop if Prisma warns about data loss.

## Step 25 — Build backend

```bash
npm run build
```

## Step 26 — Start backend

```bash
pm2 start npm --name api -- start
```

## Step 27 — Check backend

Wait 10 seconds.

```bash
pm2 status
```

Expected:

```text
api    online
```

Test the backend:

```bash
curl -i --max-time 10 "http://127.0.0.1:$PORT/"
```

An HTTP 404 is normal if your API has no homepage route.

If you get a connection error, check:

```bash
pm2 logs api --lines 30 --nostream
```

## Step 28 — Save backend

```bash
pm2 save
```

## Step 29 — Enable automatic restart

```bash
printf '%s\n' '@reboot /bin/bash -c ". $HOME/.nvm/nvm.sh && pm2 resurrect"' | crontab -
```

Run this once for the newly created backend user.

## Step 30 — Return to root

```bash
exit
```

Your terminal should return to root.

Do not close this Termius tab.

## Step 31 — Configure backend Nginx

Copy this entire block.

You do not need to replace anything.

```bash
if [[ "$APP" =~ ^[a-z]{2,24}$ && "$PORT" =~ ^5[0-9]{3}$ && "$DOMAIN" =~ ^[a-z0-9.-]+\.[a-z]+$ && ! -e "/etc/nginx/sites-available/$APP" ]]; then
cat > "/etc/nginx/sites-available/$APP" <<EOF
server {
    listen 80;

    server_name $DOMAIN;

    client_max_body_size 20M;

    location / {
        proxy_pass http://127.0.0.1:$PORT;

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
echo "BACKEND CONFIGURATION CREATED"
else
echo "STOP: Invalid settings or configuration already exists"
fi
```

## Step 32 — Enable backend domain

```bash
ln -s "/etc/nginx/sites-available/$APP" "/etc/nginx/sites-enabled/$APP"
```

## Step 33 — Reload Nginx

```bash
nginx -t && systemctl reload nginx
```

## Step 34 — Install backend SSL

```bash
certbot --nginx -d "$DOMAIN" --redirect
```

Enter your email if requested.

Review and accept the terms if you agree.

Wait for successful installation.

## Step 35 — Get backend URL

```bash
echo "https://$DOMAIN"
```

Example:

```text
https://api.example.com
```

Open a working API endpoint in your browser.

Save this backend URL.

You will use it when configuring the frontend.

---

# ✅ BACKEND DEPLOYMENT COMPLETE

Your backend is now running.

Continue to the frontend deployment.

---

# PART 4 — DEPLOY FRONTEND

You should currently be logged in as root.

If you closed Termius, reconnect to the same VPS as root.

## Step 36 — Enter frontend project name

```bash
read -rp "Enter frontend name: " APP
```

Example:

```text
shopweb
```

Use a different name from your backend.

## Step 37 — Create frontend user

```bash
adduser --disabled-password --gecos "" "$APP"
```

## Step 38 — Enter frontend port

```bash
read -rp "Enter frontend port: " PORT
```

Example:

```text
3000
```

Press Enter.

## Step 39 — Enter frontend domain

```bash
read -rp "Enter frontend domain: " DOMAIN
```

Example:

```text
example.com
```

Press Enter.

## Step 40 — Switch to frontend user

```bash
cd "/home/$APP" && sudo -Hu "$APP" env PORT="$PORT" bash -i
```

## Step 41 — Install NVM

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

## Step 42 — Enable NVM

```bash
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc
```

## Step 43 — Load NVM

```bash
. "$HOME/.nvm/nvm.sh"
```

## Step 44 — Install Node.js

```bash
nvm install 22
```

## Step 45 — Install PM2

```bash
npm install -g pm2
```

These installations are separate because your frontend and backend use different Linux accounts.

## Step 46 — Generate frontend GitHub SSH key

```bash
ssh-keygen -q -t ed25519 -N '' -f ~/.ssh/id_ed25519
```

## Step 47 — Copy frontend public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output.

Open your frontend GitHub repository.

Go to:

```text
Settings
→ Deploy keys
→ Add deploy key
```

Enter:

```text
Title: Frontend VPS
```

Paste the public key.

Leave write access unchecked.

Click Add key.

If your frontend and backend share the same repository, add this second public key to that repository.

Return to Termius.

## Step 48 — Enter frontend GitHub repository

```bash
read -rp "Paste frontend GitHub SSH link: " REPO
```

Example:

```text
git@github.com:username/shop-frontend.git
```

Press Enter.

## Step 49 — Download frontend code

```bash
git clone -- "$REPO" ~/project
```

Confirm GitHub's fingerprint if requested.

## Step 50 — Enter frontend folder

```bash
read -rp "Frontend folder, or press Enter if separate repository: " DIR
```

If your frontend has its own repository, simply press Enter.

If both applications share a repository, type your frontend folder name.

Example:

```text
frontend
```

Now run:

```bash
cd "$HOME/project/${DIR:-.}"
```

## Step 51 — Create frontend environment file

```bash
umask 077 && nano .env
```

Paste your actual frontend environment variables.

Use your live backend URL from Step 35.

### For Next.js

Example:

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

### For React with Vite

Example:

```env
VITE_API_URL=https://api.example.com
```

### For Create React App

Example:

```env
REACT_APP_API_URL=https://api.example.com
```

Use only the variable names your frontend code actually reads.

If your API requires an additional path, include it.

Example:

```env
VITE_API_URL=https://api.example.com/api/v1
```

Do not use localhost as the production browser API URL.

Never put database credentials, JWT signing secrets or private backend credentials in public frontend variables.

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

## Step 52 — Install frontend dependencies

```bash
npm ci --include=dev
```

## Step 53 — Build frontend

```bash
npm run build
```

Wait until the build finishes successfully.

---

# Step 54 — Start frontend

Choose only ONE of the following options.

## OPTION A — Next.js

If your frontend uses standard Next.js with a Node.js production server, run:

```bash
pm2 start ./node_modules/next/dist/bin/next --name web -- start -H 127.0.0.1 -p "$PORT"
```

Continue to Step 55.

## OPTION B — React with Vite

If your frontend creates a dist folder, run:

```bash
npm install -g serve@14
```

Then:

```bash
pm2 start "$(command -v serve)" --name web -- -s dist -l "tcp://127.0.0.1:$PORT"
```

Continue to Step 55.

## OPTION C — Create React App

If your frontend creates a build folder, run:

```bash
npm install -g serve@14
```

Then:

```bash
pm2 start "$(command -v serve)" --name web -- -s build -l "tcp://127.0.0.1:$PORT"
```

Continue to Step 55.

---

# Step 55 — Check frontend

Wait 10 seconds.

```bash
pm2 status
```

Expected:

```text
web    online
```

Test the frontend:

```bash
curl -I --max-time 10 "http://127.0.0.1:$PORT/"
```

Expected:

```text
HTTP/1.1 200 OK
```

A redirect to a login page may also be valid.

If the application fails, run:

```bash
pm2 logs web --lines 30 --nostream
```

## Step 56 — Save frontend

```bash
pm2 save
```

## Step 57 — Enable automatic restart

```bash
printf '%s\n' '@reboot /bin/bash -c ". $HOME/.nvm/nvm.sh && pm2 resurrect"' | crontab -
```

Run this once for the newly created frontend user.

## Step 58 — Return to root

```bash
exit
```

Do not close your Termius tab.

## Step 59 — Configure frontend Nginx

Copy the entire block.

You do not need to replace anything.

```bash
if [[ "$APP" =~ ^[a-z]{2,24}$ && "$PORT" =~ ^3[0-9]{3}$ && "$DOMAIN" =~ ^[a-z0-9.-]+\.[a-z]+$ && ! -e "/etc/nginx/sites-available/$APP" ]]; then
cat > "/etc/nginx/sites-available/$APP" <<EOF
server {
    listen 80;

    server_name $DOMAIN;

    location / {
        proxy_pass http://127.0.0.1:$PORT;

        proxy_http_version 1.1;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$remote_addr;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
EOF
echo "FRONTEND CONFIGURATION CREATED"
else
echo "STOP: Invalid settings or configuration already exists"
fi
```

## Step 60 — Enable frontend domain

```bash
ln -s "/etc/nginx/sites-available/$APP" "/etc/nginx/sites-enabled/$APP"
```

## Step 61 — Reload Nginx

```bash
nginx -t && systemctl reload nginx
```

## Step 62 — Install frontend SSL

```bash
certbot --nginx -d "$DOMAIN" --redirect
```

Wait for successful installation.

## Step 63 — Enable automatic SSL renewal

```bash
systemctl enable --now certbot.timer
```

## Step 64 — Get your live website URL

```bash
echo "https://$DOMAIN"
```

Open the displayed URL in your browser.

Try logging in or loading information from the backend.

If your website loads and communicates with the backend successfully, your deployment is complete.

---

# 🎉 FULL-STACK DEPLOYMENT COMPLETE

Your frontend:

```text
https://example.com
```

Your backend:

```text
https://api.example.com
```

Your VPS:

```text
              SAME VPS
                 │
               NGINX
                 │
       ┌─────────┴──────────┐
       │                    │
   example.com       api.example.com
       │                    │
   Port 3000            Port 5000
       │                    │
    Frontend             Backend
       │                    │
     React               Express
       or                   │
    Next.js               Prisma
                            │
                       MongoDB Atlas
```

You can close Termius.

Both applications will continue running.

---

# STOP HERE

The following commands are only for future updates.

---

# HOW TO DEPLOY ANOTHER FULL-STACK PROJECT

You do not need to repeat Part 1.

Start from Part 2.

Use different names, ports, repositories and domains.

Example:

| Setting | First project | Second project |
|---|---|---|
| Backend name | shopapi | foodapi |
| Backend port | 5000 | 5001 |
| Backend domain | api.shop.com | api.food.com |
| Frontend name | shopweb | foodweb |
| Frontend port | 3000 | 3001 |
| Frontend domain | shop.com | food.com |

---

# HOW TO UPDATE BACKEND CODE

After pushing your changes to GitHub:

Connect to Termius as root.

## 1. Enter backend name

```bash
read -rp "Enter backend name: " APP
```

Example:

```text
shopapi
```

## 2. Switch user

```bash
sudo -iu "$APP"
```

## 3. Enter project

```bash
cd ~/project
```

## 4. Download latest code

```bash
git pull --ff-only
```

## 5. Enter backend folder

If the backend has its own repository, skip this command.

If it is inside a folder named backend:

```bash
cd backend
```

## 6. Install dependencies

```bash
npm ci --include=dev
```

## 7. Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

## 8. Build

```bash
npm run build
```

If you changed the database schema, review those changes separately before restarting.

Do not automatically push database changes containing potential data loss.

## 9. Restart backend

```bash
pm2 restart api
```

## 10. Save

```bash
pm2 save
```

✅ Backend updated.

---

# HOW TO UPDATE FRONTEND CODE

After pushing your changes to GitHub:

Connect to Termius as root.

## 1. Enter frontend name

```bash
read -rp "Enter frontend name: " APP
```

Example:

```text
shopweb
```

## 2. Switch user

```bash
sudo -iu "$APP"
```

## 3. Enter project

```bash
cd ~/project
```

## 4. Download latest code

```bash
git pull --ff-only
```

## 5. Enter frontend folder

If the frontend has its own repository, skip this command.

If it is inside a folder named frontend:

```bash
cd frontend
```

## 6. Install dependencies

```bash
npm ci --include=dev
```

## 7. Build frontend

```bash
npm run build
```

## 8. Restart frontend

```bash
pm2 restart web
```

## 9. Save

```bash
pm2 save
```

✅ Frontend updated.

---

# HOW TO CHANGE ENVIRONMENT VARIABLES

Connect as root.

Enter the frontend or backend project name:

```bash
read -rp "Enter project name: " APP
```

Switch user:

```bash
sudo -iu "$APP"
```

Enter project:

```bash
cd ~/project
```

If your application is inside a subfolder, enter that folder first.

Open environment variables:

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

## If you changed backend environment variables

```bash
pm2 restart api
```

## If you changed frontend environment variables

```bash
npm run build
```

```bash
pm2 restart web
```

---

# USEFUL COMMANDS

Run these inside the appropriate project user account.

## Check application status

```bash
pm2 status
```

## Backend logs

```bash
pm2 logs api
```

## Frontend logs

```bash
pm2 logs web
```

## Stop viewing logs

```text
Ctrl + C
```

## Restart backend

```bash
pm2 restart api
```

## Restart frontend

```bash
pm2 restart web
```

## Return to root

```bash
exit
```

## Check VPS memory

```bash
free -h
```

## Check VPS storage

```bash
df -h /
```

## Check running ports as root

```bash
ss -ltnp
```

## Reload Nginx as root

```bash
nginx -t && systemctl reload nginx
```

## Check SSL certificates as root

```bash
certbot certificates
```

---

# REMEMBER

First deployment:

Part 1 → Part 2 → Part 3 → Part 4

Additional full-stack project:

Part 2 → Part 3 → Part 4

Backend already deployed:

Part 4 only, after configuring frontend DNS and backend CORS.

Updating backend:

Follow the backend update section.

Updating frontend:

Follow the frontend update section.

Always use different application names and ports for every project.

The update commands modify the existing checkout and may cause brief downtime. Keep a backup before important updates.
