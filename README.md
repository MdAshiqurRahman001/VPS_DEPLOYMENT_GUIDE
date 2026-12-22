# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server 24.04 LTS | Node.js | Express.js | Prisma | MongoDB Atlas | Next.js | PM2 | Nginx | HTTPS

---

# Before Starting

You already have:

- A VPS running Ubuntu 24.04 LTS
- Termius installed
- Root access to your VPS
- Your projects uploaded to GitHub
- A domain name
- A MongoDB Atlas connection string

This guide assumes:

- Node.js 22
- npm
- Each application has its own package.json and package-lock.json
- Backend supports npm run build and npm start
- Backend uses Prisma with MongoDB Atlas
- Backend reads its configuration from .env
- Backend listens on 127.0.0.1 using PORT
- Frontend uses standard Next.js server deployment
- GitHub's default branch contains your production code
- Your VPS uses Bash

A shared workspace lockfile, static export or custom startup command requires different instructions.

## How to Follow This Guide

1. Open Termius.
2. Connect to your VPS as root.
3. Copy one command box.
4. Paste it into Termius.
5. Press Enter.
6. Wait for it to finish.
7. Continue to the next command.

When a command asks for information, type your own answer and press Enter.

**If a command produces an error, stop. Do not continue blindly past an error.**

GitHub, DNS and MongoDB Atlas settings must be configured through their respective websites.

## How to Save Files in Nano

Whenever a file opens in the terminal:

1. Paste or edit your content.
2. Press Ctrl + O.
3. Press Enter.
4. Press Ctrl + X.

## Which Part Should I Follow?

| Situation | Start from |
|---|---|
| Brand-new VPS | Part 1 |
| Deploy another project | Part 2 |
| Backend already deployed using this guide | Part 3 |
| Update existing code | Part 4 |
| Change environment variables | Step 17 |
| Termius disconnected | Last section |

## Multiple Project Example

| Project | Frontend | Backend | Frontend Port | Backend Port |
|---|---|---|---|---|
| shop | shop.com | api.shop.com | 3000 | 5000 |
| food | food.com | api.food.com | 3001 | 5001 |
| travel | travel.com | api.travel.com | 3002 | 5002 |
| school | school.com | api.school.com | 3003 | 5003 |

Every project needs its own name, domains and ports.

All projects will share:

- One VPS
- One deploy user
- One GitHub SSH key
- One Node.js installation
- One PM2 installation
- One Nginx installation

Only host trusted projects together. Every application running as deploy can access the same user's files and GitHub key.

Prefer a GitHub account with read-only access to the repositories you need.

---

# PART 1 — INITIAL VPS SETUP

**Complete this part only once on a fresh VPS.**

For an older VPS, confirm the same tools and folder structure are already configured before using the later parts.

## STEP 1 — Update the VPS

You should already be connected as root in Termius.

```bash
apt update
```

```bash
apt upgrade
```

Type `Y` and press Enter if asked.

If a reboot is required, reboot the server and reconnect as root before continuing.

### Install Required Software

```bash
apt install -y ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot python3-certbot-nginx ufw
```

### Enable Required Services

```bash
systemctl enable --now nginx cron certbot.timer
```

### Configure Firewall

In your VPS provider's firewall, allow:

| Port | Purpose |
|---|---|
| 22 | SSH, if using the default port |
| 80 | HTTP |
| 443 | HTTPS |

Keep application ports and database ports private.

**Run the next command only if your SSH port is 22 and this is a fresh VPS.**

If you use a custom SSH port, preserve its existing firewall rule and allow ports 80 and 443.

```bash
ufw default deny incoming && ufw allow 22/tcp && ufw allow 80/tcp && ufw allow 443/tcp && ufw enable
```

Type `y` and press Enter if asked.

Keep your current Termius connection open. Open another Termius connection and confirm you can still log in before closing the original connection.

---

## STEP 2 — Create One Deploy User

Skip this command if the deploy user already exists.

```bash
adduser --disabled-password --gecos "" deploy
```

This creates the following home directory:

```text
/home/deploy
```

### Configure Automatic PM2 Recovery

This allows saved applications to start again after the VPS reboots.

Skip this command if deploy already has PM2 startup configured.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

### Switch to Deploy User

```bash
sudo -iu deploy
```

You should now see something similar to:

```text
deploy@your-server:~$
```

All GitHub, Node.js, npm and PM2 commands will run under this user.

---

## STEP 3 — Install Node.js and PM2

### Install NVM

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

```bash
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc
```

```bash
. "$HOME/.nvm/nvm.sh"
```

### Install Node.js 22

```bash
nvm install 22
```

```bash
nvm alias default 22
```

### Install PM2

```bash
npm install -g pm2@6
```

### Create Required Folders

```bash
install -d -m 700 ~/.ssh ~/projects
```

---

## STEP 4 — Connect GitHub Using One SSH Key

You only need to complete this step once.

This GitHub key is separate from your Termius login key.

### Generate SSH Key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C production-vps
```

Enter a passphrase.

Enter the same passphrase again.

Remember this passphrase. GitHub operations may ask for it later.

If asked to overwrite an existing key, answer `no`. Reuse the existing key if it belongs to your GitHub account.

### Display Public SSH Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire output starting with:

```text
ssh-ed25519
```

### Add SSH Key to GitHub

1. Open GitHub.
2. Click your profile picture.
3. Open Settings.
4. Open SSH and GPG keys.
5. Click New SSH key.
6. Enter the following title.

```text
Production VPS
```

7. Select Authentication Key.
8. Paste the public SSH key.
9. Click Add SSH key.

Direct link:

https://github.com/settings/keys

If your GitHub organization requires SSO, authorize the key for that organization.

Never share the private key.

### Test GitHub Connection

```bash
ssh -T git@github.com
```

On the first connection, compare the displayed fingerprint with GitHub's official fingerprints:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

If it matches, type:

```text
yes
```

Enter your SSH key passphrase if requested.

You should see something similar to:

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

This is successful. The no-shell message and exit code 1 are normal.

### Return to Root

```bash
exit
```

---

# ✅ INITIAL VPS SETUP COMPLETE

You will never need to repeat Part 1 for another project on this VPS.

---

# PART 2 — COMPLETE BACKEND DEPLOYMENT

Complete the entire backend deployment before starting the frontend.

You must be connected as root.

---

## STEP 5 — Configure Backend Domain and MongoDB Atlas

### Configure Backend DNS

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

Remove any incorrect AAAA record for this hostname if your VPS does not have working IPv6.

### Configure MongoDB Atlas

1. Open MongoDB Atlas.
2. Select your project.
3. Open Network Access.
4. Click Add IP Address.
5. Enter your VPS outbound public IP address.
6. Save.

Use a MongoDB database user with permission to access your project's database.

Keep your MongoDB Atlas connection string ready.

---

## STEP 6 — Enter Backend Project Information

Enter your own values when asked.

Example answers:

| Question | Example |
|---|---|
| Project name | shop |
| API hostname | api.shop.com |
| API port | 5000 |

Use lowercase English letters for the project name.

Do not include https:// or a slash in the hostname.

Keep this Termius tab open until Step 10 is complete.

### Enter Project Name

```bash
read -rp "New project name, lowercase letters: " APP
```

Example answer:

```text
shop
```

### Enter Backend Domain

```bash
read -rp "API hostname, no https:// or slash: " SITE
```

Example answer:

```text
api.shop.com
```

### Enter Backend Port

```bash
read -rp "API port, 5000 to 5999: " NUM
```

Example answer:

```text
5000
```

### Confirm the Name and Port Are Available

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^api\.[a-z0-9.-]+\.[a-z]+$ && "$NUM" =~ ^5[0-9]{3}$ && ! -e "/home/deploy/projects/$APP" && ! -e "/etc/nginx/conf.d/$SITE.conf" ]] && ! ss -Hlt "sport = :$NUM" | grep -q . && echo Ready
```

You must see:

```text
Ready
```

If you do not see Ready, stop and repeat Step 6 with valid, unused values.

---

## STEP 7 — Download Backend Code

### Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

### Create Project Folder

```bash
mkdir "$HOME/projects/$APP" && cd "$HOME/projects/$APP"
```

### Get Backend GitHub SSH Link

1. Open your backend GitHub repository.
2. Click Code.
3. Select SSH.
4. Copy the SSH link.

It should look similar to:

```text
git@github.com:username/shop-backend.git
```

### Clone Backend Repository

```bash
read -rp "Backend SSH link: " REPO && git clone -- "$REPO" backend
```

Paste your backend SSH link and press Enter.

Enter your SSH key passphrase if requested.

### Enter Backend Folder

Run the following command.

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

You must see:

```text
Folder ready
```

Otherwise stop and check your folder name, package-lock.json and whether Git tracks your .env file.

---

## STEP 8 — Configure and Build Backend

### Create Backend Environment File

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
- Use the port you entered in Step 6.
- Include your database name in DATABASE_URL.
- Include every secret required by your application.
- Configure CORS to allow your frontend domains.
- Do not use localhost as your production frontend URL.
- Do not copy the example credentials literally.

Save the file:

1. Ctrl + O
2. Enter
3. Ctrl + X

### Confirm Database and Port Configuration

```bash
node --env-file=.env -e 'if(process.env.PORT!==process.env.NUM || process.env.NODE_ENV!=="production") throw Error("Fix PORT or NODE_ENV"); const u=new URL(process.env.DATABASE_URL); if(!u.pathname.slice(1)) throw Error("Missing database name"); console.log(u.hostname,u.pathname)'
```

Confirm the displayed database name and cluster belong to this project.

### Install Backend Dependencies

```bash
npm ci --include=dev
```

### Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

### Initialize MongoDB Database

**Skip the following command if you already have an existing production database.**

Only run this command for a confirmed new, empty database.

```bash
./node_modules/.bin/prisma db push
```

Decline any reset or data-loss prompt.

### Build Backend

```bash
npm run build
```

Wait until the build finishes successfully.

---

## STEP 9 — Start Backend Using PM2

```bash
PORT="$NUM" NODE_ENV=production pm2 start npm --name "$APP-backend" -- start
```

Wait approximately 10 seconds.

### Confirm Backend Is Running

```bash
ss -Hltpn "sport = :$NUM"
```

You should see your selected port with:

```text
127.0.0.1
```

Example:

```text
127.0.0.1:5000
```

If nothing appears, or if it shows 0.0.0.0 or *, stop and correct your backend configuration.

### Test Backend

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

If it fails, stop and view the backend logs.

```bash
pm2 logs "$APP-backend" --lines 30 --nostream
```

Only continue when your backend works.

### Save Backend to PM2

```bash
pm2 save
```

### Return to Root

```bash
exit
```

---

## STEP 10 — Connect Backend Domain and Install HTTPS

### Create Backend Nginx Configuration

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

If the file already exists, stop. Do not overwrite an existing configuration.

### Test Nginx

```bash
nginx -t
```

Expected result:

```text
syntax is ok
test is successful
```

Do not continue if there are errors or conflicting server name warnings.

### Reload Nginx

```bash
systemctl reload nginx
```

### Install Backend SSL Certificate

Make sure the backend domain points to your VPS.

```bash
certbot --nginx --redirect -d "$SITE"
```

If prompted:

1. Enter your email address.
2. Accept the terms if you agree.
3. Choose whether to receive optional emails.
4. Wait for certificate installation to finish.

### Display Backend URL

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

Also test an endpoint that accesses your database.

---

# ✅ BACKEND DEPLOYMENT COMPLETE

Your backend should now be:

- Running through PM2
- Connected to MongoDB Atlas
- Accessible through your API domain
- Protected by HTTPS
- Saved for automatic restart

**Do not start frontend deployment until your backend works through HTTPS.**

You may now close Termius or continue using the current root connection.

---

# PART 3 — COMPLETE FRONTEND DEPLOYMENT

Your backend must already be working.

Connect to your VPS as root.

---

## STEP 11 — Configure Frontend Domain

Open your domain DNS management panel.

Add the following DNS records.

| Type | Name | Value |
|---|---|---|
| A | @ | YOUR_VPS_IPV4 |
| A | www | YOUR_VPS_IPV4 |

Keep your existing api record.

Your DNS should now look like this:

| Type | Name | Value |
|---|---|---|
| A | @ | YOUR_VPS_IPV4 |
| A | www | YOUR_VPS_IPV4 |
| A | api | YOUR_VPS_IPV4 |

Remove conflicting records and stale AAAA records if IPv6 is unavailable.

If using Cloudflare, select DNS Only during deployment.

### Enter Existing Project Name

Use the same project name you used for your backend.

```bash
read -rp "Existing project name: " APP
```

Example answer:

```text
shop
```

### Enter Frontend Domain

```bash
read -rp "Website domain without www or https://: " SITE
```

Example answer:

```text
shop.com
```

### Enter Frontend Port

```bash
read -rp "Website port, 3000 to 3999: " NUM
```

Example answer:

```text
3000
```

### Confirm Project and Port

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$SITE" != www.* && "$NUM" =~ ^3[0-9]{3}$ && -f "/home/deploy/projects/$APP/api-path" && ! -e "/home/deploy/projects/$APP/frontend" && ! -e "/etc/nginx/conf.d/$SITE.conf" ]] && ! ss -Hlt "sport = :$NUM" | grep -q . && echo Ready
```

You must see:

```text
Ready
```

Otherwise stop and correct your project name, domain or port.

Keep this Termius tab open until Step 14 is complete.

---

## STEP 12 — Download Frontend Code

### Switch to Deploy User

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

### Enter Project Folder

```bash
cd "$HOME/projects/$APP"
```

### Get Frontend GitHub SSH Link

1. Open your frontend repository.
2. Click Code.
3. Select SSH.
4. Copy the SSH link.

Example:

```text
git@github.com:username/shop-frontend.git
```

If the frontend and backend are in the same repository, use the same SSH link again.

### Clone Frontend Repository

```bash
read -rp "Frontend SSH link: " REPO && git clone -- "$REPO" frontend
```

Paste your frontend repository link.

Enter your SSH key passphrase if requested.

### Enter Frontend Folder

```bash
read -rp "Frontend folder: " DIR && cd "$HOME/projects/$APP/frontend/${DIR:-.}" && test -f package.json && test -f package-lock.json && printf '\n.env.production\n' >> "$(git rev-parse --git-path info/exclude)" && git check-ignore -q .env.production && pwd > "$HOME/projects/$APP/web-path" && echo "Folder ready"
```

If package.json is directly inside your repository, press Enter.

If package.json is inside a folder named frontend, type:

```text
frontend
```

You must see:

```text
Folder ready
```

Otherwise stop and check your folder name, package-lock.json and whether Git tracks .env.production.

---

## STEP 13 — Configure and Build Frontend

### Create Production Environment File

```bash
umask 077 && touch .env.production && chmod 600 .env.production && nano .env.production
```

Paste your frontend production environment variables.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com
```

If your backend requires an /api prefix, your configuration might instead be:

```env
NEXT_PUBLIC_API_URL=https://api.shop.com/api
```

Use the environment variable names your frontend code actually reads.

Add all other required environment variables.

Never put database passwords, private API keys or other secrets inside variables beginning with NEXT_PUBLIC_.

Save the file:

1. Ctrl + O
2. Enter
3. Ctrl + X

### Install Frontend Dependencies

```bash
npm ci --include=dev
```

### Build Next.js Frontend

```bash
npm run build
```

Wait until the build finishes successfully.

### Start Frontend Using PM2

```bash
pm2 start ./node_modules/next/dist/bin/next --name "$APP-frontend" -- start -H 127.0.0.1 -p "$NUM"
```

Wait approximately 10 seconds.

### Test Frontend

```bash
curl -fsS --max-time 15 -o /dev/null -w 'HTTP %{http_code}\n' "http://127.0.0.1:$NUM/"
```

Expected result:

```text
HTTP 200
```

An intentional redirect such as HTTP 307 or HTTP 308 is also acceptable if your application normally redirects visitors.

If it fails, stop and view the logs.

```bash
pm2 logs "$APP-frontend" --lines 30 --nostream
```

### Save Frontend to PM2

```bash
pm2 save
```

### Return to Root

```bash
exit
```

---

## STEP 14 — Connect Frontend Domain and Install HTTPS

### Create Frontend Nginx Configuration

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

### Test Nginx

```bash
nginx -t
```

Expected result:

```text
syntax is ok
test is successful
```

Do not continue if there are conflicting server name warnings or errors.

### Reload Nginx

```bash
systemctl reload nginx
```

### Install Frontend SSL Certificate

Make sure both your main domain and www domain point to the VPS.

```bash
certbot --nginx --redirect -d "$SITE" -d "www.$SITE"
```

Wait for successful certificate installation.

### Test Automatic SSL Renewal

```bash
certbot renew --dry-run
```

Wait for successful completion.

### Display Website URL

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
- Any important application features

### Test Automatic Restart

For your first deployment, do this during a maintenance window before accepting users.

A reboot temporarily interrupts every project on your VPS.

Make sure you have access to your VPS provider's recovery console before rebooting.

Run as root:

```bash
reboot
```

Wait for the VPS to restart.

Reconnect using Termius as root.

```bash
sudo -iu deploy
```

```bash
pm2 list
```

You should see both applications online.

Example:

```text
shop-backend     online
shop-frontend    online
```

Return to root.

```bash
exit
```

Open your website and backend again to confirm both work.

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

# PART 4 — UPDATE EXISTING PROJECTS

Follow this section whenever you push new code to GitHub.

You do not need to reinstall Node.js, PM2, Nginx or SSL.

---

## STEP 15 — Select the Application

Open a fresh Termius connection as root.

### Switch to Deploy User

```bash
sudo -iu deploy
```

### Enter Project Name

```bash
read -rp "Project name: " APP
```

Example:

```text
shop
```

### Select Backend or Frontend

```bash
read -rp "Type backend or frontend: " SIDE
```

For backend updates, type:

```text
backend
```

For frontend updates, type:

```text
frontend
```

### Select the Correct Folder

```bash
case "$SIDE" in
  backend) MARKER=api-path ;;
  frontend) MARKER=web-path ;;
  *) unset MARKER ;;
esac
```

```bash
cd "$(cat "$HOME/projects/$APP/${MARKER:?Invalid selection}")" && pm2 describe "$APP-$SIDE"
```

Confirm that PM2 displays the correct application and working directory.

- To update GitHub code, continue to Step 16.
- To change environment variables only, skip to Step 17.

---

## STEP 16 — Update Code From GitHub

This update method temporarily takes the selected application offline during installation and building.

Schedule downtime and keep a working backup.

Handle database schema changes separately.

### Download Latest Git Information

```bash
git fetch origin
```

### Check for Local Changes

```bash
git status --short
```

If you see no output, continue.

If files appear, stop and resolve the local changes first.

### Check Latest GitHub Commit

```bash
git log -1 --oneline '@{upstream}'
```

### Save Previous Working Commit

```bash
git rev-parse HEAD > "$HOME/projects/$APP/$SIDE.previous"
```

### Stop Selected Application

```bash
pm2 stop "$APP-$SIDE"
```

### Apply Latest Code

```bash
git merge --ff-only '@{upstream}'
```

### Install Dependencies

```bash
npm ci --include=dev
```

### Generate Prisma Client for Backend

This command automatically skips Prisma when updating the frontend.

```bash
if [ "$SIDE" = backend ]; then ./node_modules/.bin/prisma generate; fi
```

### Build Application

```bash
npm run build
```

Do not continue if the build fails.

### Restart Selected Application

```bash
pm2 restart "$APP-$SIDE"
```

### Test Your Application

Open the application in your browser and confirm it works.

### Save PM2

```bash
pm2 save
```

Your update is complete.

**Stop here.**

### Emergency Rollback

Only use this if your update failed and your previous code remains compatible with the current database and settings.

Run from the selected application folder.

```bash
git switch --detach "$(cat "$HOME/projects/$APP/$SIDE.previous")"
```

Repeat the dependency installation, Prisma generation, build and restart commands above.

This leaves Git in detached mode. Return to your deployment branch before your next normal update.

---

## STEP 17 — Change Environment Variables Only

Complete Step 15 first.

Keep a secure copy of your previous environment variable values.

Do not change application ports here because PM2 and Nginx also use those ports.

### Backend Environment Variables

Use this section only if you selected backend.

```bash
nano .env
```

Edit your environment variables.

Save:

1. Ctrl + O
2. Enter
3. Ctrl + X

Restart backend:

```bash
pm2 restart "$APP-backend"
```

Test your backend.

**Stop here if you updated the backend.**

### Frontend Environment Variables

Use this section only if you selected frontend.

```bash
nano .env.production
```

Edit your environment variables.

Save:

1. Ctrl + O
2. Enter
3. Ctrl + X

Stop frontend:

```bash
pm2 stop "$APP-frontend"
```

Rebuild frontend:

```bash
npm run build
```

Restart frontend after a successful build:

```bash
pm2 restart "$APP-frontend"
```

Test your website.

Next.js public environment variables require a new build.

---

# PART 5 — DEPLOY ANOTHER PROJECT

You do not need to repeat Part 1.

Open Termius and connect as root.

Start directly from Step 5.

Use a different project name, different domains and different ports.

Example:

| Setting | Project 1 | Project 2 |
|---|---|---|
| Name | shop | food |
| Frontend | shop.com | food.com |
| Backend | api.shop.com | api.food.com |
| Frontend port | 3000 | 3001 |
| Backend port | 5000 | 5001 |
| Frontend PM2 | shop-frontend | food-frontend |
| Backend PM2 | shop-backend | food-backend |

After deploying multiple projects, your folder structure will look similar to:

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

All projects will continue using your existing GitHub SSH key.

The number of projects you can host depends on your VPS memory, CPU, storage and traffic.

---

# PART 6 — IF TERMIUS DISCONNECTS

Reconnect to your VPS as root.

A disconnected terminal loses the project name, domain and port stored in its temporary variables.

Your downloaded files remain on the VPS.

## During Backend Deployment

Repeat the three input commands from Step 6 using your original answers.

## During Frontend Deployment

Repeat the three input commands from Step 11 using your original answers.

## Confirm Your Restored Information

Use this command instead of the initial new-project availability test.

```bash
[[ "$APP" =~ ^[a-z]{2,24}$ && "$SITE" =~ ^[a-z0-9.-]+\.[a-z]+$ && "$NUM" =~ ^[35][0-9]{3}$ ]] && echo "Ready $APP $SITE $NUM"
```

Confirm the displayed information matches your original answers.

Do not recreate an existing user, GitHub key, project folder or Nginx configuration.

### Resume Application Work

Switch to deploy.

```bash
cd /home/deploy && sudo -Hu deploy env APP="$APP" NUM="$NUM" bash -i
```

For backend:

```bash
cd "$(cat "$HOME/projects/$APP/api-path")"
```

For frontend:

```bash
cd "$(cat "$HOME/projects/$APP/web-path")"
```

If the folder was never saved, repeat its original folder prompt instead.

Check whether your application is already running.

```bash
pm2 list
```

Continue from your last unfinished step.

Do not start the same application twice.

### Resume Nginx Configuration

Return to root if you are currently using deploy.

```bash
exit
```

If the Nginx configuration already exists, open it.

```bash
nano "/etc/nginx/conf.d/$SITE.conf"
```

Keep existing Certbot changes.

Correct any errors and save.

```bash
nginx -t
```

Continue from the Nginx reload step only after the test succeeds.

### Resume an Interrupted Update

Repeat Step 15 and continue from the interrupted update command.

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
12. Keep database backups enabled in MongoDB Atlas where available.

---

# END OF GUIDE
