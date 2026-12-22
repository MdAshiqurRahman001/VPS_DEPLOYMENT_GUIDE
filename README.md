# 🚀 Deploy Node.js Backend Using Termius

**Ubuntu 24.04 | Node.js | Express | TypeScript | Prisma | MongoDB Atlas | PM2 | Nginx | SSL**

## Before starting

- Open Termius.
- Connect to your VPS as `root`.
- Copy one command at a time.
- Press Enter.
- Wait for the command to finish.
- Move to the next command.
- If you get an error, stop and fix it before continuing.

This guide assumes your project uses npm, Node.js 22, `npm run build`, `npm start`, Prisma and an existing MongoDB Atlas connection string.

Your application should read its `.env` file and use the `PORT` variable.

---

# PART 1 — SERVER SETUP

> Do this only once per VPS.
>
> If you have already completed this part, start from Part 2.

## Step 1 — Update the server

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

✅ Server setup completed.

---

# PART 2 — CREATE YOUR PROJECT

> Start from here whenever you deploy a new project on the same VPS.
>
> Stay in the same Termius tab until deployment is complete.

## Step 4 — Enter your project name

Copy this command:

```bash
read -rp "Enter your project name: " APP
```

It will ask:

```text
Enter your project name:
```

Type your project name.

Example:

```text
shopapi
```

Press Enter.

Use lowercase English letters only. No spaces, numbers or special characters.

Use a different name for each project.

## Step 5 — Create a user for this project

```bash
adduser --disabled-password --gecos "" "$APP"
```

## Step 6 — Enter your project port

```bash
read -rp "Enter your project port: " PORT
```

Enter a port number.

Example:

```text
5000
```

Use a different available port for each project.

| Project | Port |
|---|---|
| First project | 5000 |
| Second project | 5001 |
| Third project | 5002 |
| Fourth project | 5003 |

Remember your port number. You will need it when creating the `.env` file.

## Step 7 — Switch to your project user

```bash
sudo -iu "$APP"
```

Your terminal should change from something like:

```text
root@server:~#
```

To something like:

```text
shopapi@server:~$
```

✅ Continue using this same Termius tab.

---

# PART 3 — INSTALL NODE.JS AND PM2

## Step 8 — Install NVM

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

## Step 9 — Enable NVM

```bash
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc
```

## Step 10 — Load NVM

```bash
. "$HOME/.nvm/nvm.sh"
```

## Step 11 — Install Node.js

```bash
nvm install 22
```

## Step 12 — Install PM2

```bash
npm install -g pm2
```

✅ Node.js and PM2 installed.

---

# PART 4 — CONNECT GITHUB

## Step 13 — Generate a GitHub SSH key

```bash
ssh-keygen -q -t ed25519 -N '' -f ~/.ssh/id_ed25519
```

## Step 14 — Get your public key

```bash
cat ~/.ssh/id_ed25519.pub
```

You will get something like:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAxxxxxxxxxxxx
```

Copy the entire line from Termius.

## Step 15 — Add the key to GitHub

Open GitHub in your browser.

Go to:

```text
Your Repository
    ↓
Settings
    ↓
Deploy keys
    ↓
Add deploy key
```

Enter:

```text
Title: Production VPS
```

Paste the public key into the Key field.

Leave `Allow write access` unchecked.

Click **Add key**.

Return to Termius.

## Step 16 — Enter your GitHub repository link

Open your GitHub repository.

Click:

```text
Code → SSH → Copy
```

Your link should look like:

```text
git@github.com:username/project-name.git
```

Return to Termius.

Run:

```bash
read -rp "Paste your GitHub SSH link: " REPO
```

Paste your GitHub SSH link.

Press Enter.

## Step 17 — Download your project

```bash
git clone -- "$REPO" ~/api
```

If GitHub asks you to confirm its fingerprint, compare it with GitHub's official SSH fingerprints:

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

If it matches, type:

```text
yes
```

Press Enter.

This downloads your repository's default branch.

## Step 18 — Enter your project folder

```bash
cd ~/api
```

✅ Your project is now on the VPS.

---

# PART 5 — CONFIGURE ENVIRONMENT VARIABLES

## Step 19 — Allow your VPS IP in MongoDB Atlas

Open MongoDB Atlas.

Go to:

```text
MongoDB Atlas
    ↓
Network Access
    ↓
Add IP Address
```

Enter your VPS's outbound public IP address.

Example:

```text
123.45.67.89/32
```

Click Confirm.

Wait until the IP address is active.

Return to Termius.

## Step 20 — Create your .env file

```bash
umask 077 && nano .env
```

A text editor will open.

Paste your existing production `.env` file.

Example:

```env
NODE_ENV=production
PORT=5000

DATABASE_URL="YOUR_MONGODB_ATLAS_CONNECTION_STRING"

JWT_SECRET="YOUR_REAL_SECRET"
JWT_REFRESH_SECRET="YOUR_REAL_REFRESH_SECRET"
```

Use your actual environment variables.

Do not copy the example credentials.

Make sure:

- `PORT` matches the port you entered in Step 6.
- `DATABASE_URL` contains the correct Atlas database name.
- All required application secrets are present.

### How to save

Press:

```text
Ctrl + O
```

Then:

```text
Enter
```

Then:

```text
Ctrl + X
```

You will return to your normal Termius terminal.

## Step 21 — Protect your .env file

```bash
chmod 600 .env
```

✅ Environment variables configured.

---

# PART 6 — INSTALL AND BUILD YOUR PROJECT

## Step 22 — Install dependencies

```bash
npm ci --include=dev
```

Wait until installation finishes.

## Step 23 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

## Step 24 — Initialize your database

**Only run this if you are using a new, empty database.**

If your database already exists and is working, skip to Step 25.

```bash
./node_modules/.bin/prisma db push
```

If Prisma warns about losing data, stop.

## Step 25 — Build your application

```bash
npm run build
```

Wait until the build completes.

✅ Your application is ready to start.

---

# PART 7 — START YOUR APPLICATION

## Step 26 — Start your application with PM2

```bash
pm2 start npm --name api -- start
```

Wait approximately 10 seconds.

## Step 27 — Check whether the application started

```bash
pm2 status
```

You should see:

```text
api    online
```

If you see `errored` or repeated restarts, run:

```bash
pm2 logs api --lines 30 --nostream
```

Fix the error before continuing.

## Step 28 — Test your application

```bash
node --env-file=.env -e 'fetch("http://127.0.0.1:"+process.env.PORT+"/").then(r=>console.log("HTTP",r.status))'
```

Expected output:

```text
HTTP 200
```

An HTTP 404 is also normal if your backend does not have a homepage route.

If you get a connection error, stop and check the application logs.

## Step 29 — Save your running application

```bash
pm2 save
```

## Step 30 — Automatically start after VPS reboot

```bash
printf '%s\n' '@reboot /bin/bash -c ". $HOME/.nvm/nvm.sh && pm2 resurrect"' | crontab -
```

Run this once for the newly created project user.

## Step 31 — Return to root

```bash
exit
```

You should now see your original root terminal again:

```text
root@server:~#
```

Do not close this Termius tab.

✅ Your backend is running.

---

# PART 8 — CONNECT YOUR DOMAIN

## Step 32 — Add your domain DNS record

Open your domain provider or Cloudflare.

Go to DNS settings.

Add an A record.

Example:

| Type | Name | Value |
|---|---|---|
| A | api | Your VPS IP |

If your domain is:

```text
example.com
```

Your backend domain will be:

```text
api.example.com
```

If using Cloudflare, select **DNS Only** for now.

Make sure your VPS provider allows incoming ports 80 and 443.

Keep your application port, such as 5000, closed to the public.

Return to Termius.

## Step 33 — Enter your domain

```bash
read -rp "Enter your API domain: " DOMAIN
```

Type your domain.

Example:

```text
api.example.com
```

Do not include:

```text
https://
```

Do not include a slash at the end.

Press Enter.

## Step 34 — Create your Nginx configuration

Copy the entire command below, including the last EOF line.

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
echo "NGINX CONFIGURATION CREATED"
else
echo "STOP: Missing settings or project configuration already exists"
fi
```

Expected:

```text
NGINX CONFIGURATION CREATED
```

## Step 35 — Enable your website

```bash
ln -s "/etc/nginx/sites-available/$APP" "/etc/nginx/sites-enabled/$APP"
```

## Step 36 — Apply Nginx configuration

```bash
nginx -t && systemctl reload nginx
```

Expected:

```text
syntax is ok
test is successful
```

✅ Your domain is connected to your backend.

Do not send passwords or sensitive information through HTTP.

---

# PART 9 — INSTALL HTTPS / SSL

## Step 37 — Install SSL certificate

```bash
certbot --nginx -d "$DOMAIN" --redirect
```

Certbot may ask for your email address.

Enter your email.

Press Enter.

Review the Terms of Service and accept if you agree.

Wait for installation to finish.

You should see a message indicating successful certificate installation.

## Step 38 — Enable automatic SSL renewal

```bash
systemctl enable --now certbot.timer
```

## Step 39 — Get your live API URL

```bash
echo "https://$DOMAIN"
```

You will get your live URL.

Example:

```text
https://api.example.com
```

Open one of your actual API endpoints in your browser.

Example:

```text
https://api.example.com/health
```

If your API returns the expected response, deployment is complete.

---

# 🎉 DEPLOYMENT COMPLETE

Your backend is now running.

```text
Your Domain
    ↓
HTTPS
    ↓
Nginx
    ↓
PM2
    ↓
Node.js
    ↓
MongoDB Atlas
```

You can close Termius.

Your application will continue running.

---

# STOP HERE

Do not run the following commands during your first successful deployment.

The remaining instructions are for future use.

---

# DEPLOY ANOTHER PROJECT ON THE SAME VPS

You do not need to install Nginx, Certbot or the server packages again.

1. Open Termius.
2. Connect as root.
3. Start from Step 4.
4. Enter a different project name.
5. Enter a different port.
6. Use the new project's GitHub repository.
7. Use its own `.env` file.
8. Use its own domain.
9. Continue through Step 39.

Example:

| Project name | Port | Domain |
|---|---|---|
| shopapi | 5000 | api.shop.com |
| foodapi | 5001 | api.food.com |
| schoolapi | 5002 | api.school.com |
| hotelapi | 5003 | api.hotel.com |

Each project will have its own Linux user, application folder, PM2 process and Nginx configuration.

---

# HOW TO UPDATE AN EXISTING PROJECT

Use this after pushing new code to GitHub.

This simple update procedure may briefly interrupt your application.

Make sure you have a current database backup before making database changes.

## Step 1 — Connect as root using Termius

## Step 2 — Enter your existing project name

```bash
read -rp "Enter project name: " APP
```

Example:

```text
shopapi
```

## Step 3 — Enter the project user

```bash
sudo -iu "$APP"
```

## Step 4 — Enter the application folder

```bash
cd ~/api
```

## Step 5 — Download the latest code

```bash
git pull --ff-only
```

## Step 6 — Install dependencies

```bash
npm ci --include=dev
```

## Step 7 — Generate Prisma Client

```bash
./node_modules/.bin/prisma generate
```

## Step 8 — Build

```bash
npm run build
```

If the build fails, do not restart the application.

If you changed your database schema, review and apply any required database changes separately before restarting.

## Step 9 — Restart the application

```bash
pm2 restart api
```

## Step 10 — Check application status

```bash
pm2 status
```

## Step 11 — Save

```bash
pm2 save
```

✅ Your application is updated.

You may close Termius.

---

# HOW TO CHANGE YOUR .ENV FILE

## Step 1 — Connect as root

## Step 2 — Enter project name

```bash
read -rp "Enter project name: " APP
```

## Step 3 — Switch to the project

```bash
sudo -iu "$APP"
```

## Step 4 — Open the environment file

```bash
nano ~/api/.env
```

Edit your variables.

Save:

```text
Ctrl + O
Enter
Ctrl + X
```

## Step 5 — Restart the application

```bash
pm2 restart api
```

## Step 6 — Verify

```bash
pm2 status
```

✅ Environment variables updated.

If the changed variables are used during compilation, rebuild the application before restarting.

---

# HOW TO CHECK APPLICATION LOGS

Connect as root.

Enter the project name:

```bash
read -rp "Enter project name: " APP
```

Switch to the project:

```bash
sudo -iu "$APP"
```

View logs:

```bash
pm2 logs api
```

To stop viewing logs:

```text
Ctrl + C
```

---

# USEFUL COMMANDS

## Run these as the project user

Application status:

```bash
pm2 status
```

Application logs:

```bash
pm2 logs api
```

Restart application:

```bash
pm2 restart api
```

Stop application:

```bash
pm2 stop api
```

Start application again:

```bash
pm2 start api
```

Return to root:

```bash
exit
```

## Run these as root

Check server memory:

```bash
free -h
```

Check disk space:

```bash
df -h /
```

Check running ports:

```bash
ss -ltnp
```

Check Nginx:

```bash
nginx -t
```

Reload Nginx:

```bash
nginx -t && systemctl reload nginx
```

Check SSL certificates:

```bash
certbot certificates
```

---

# REMEMBER

- First deployment on a new VPS → Start from Step 1.
- Another project on the same VPS → Start from Step 4.
- Updating existing code → Follow the update section.
- Changing environment variables → Follow the .env section.
- Application error → Check PM2 logs.

Always use a unique project name, port and domain for each application.

Never share your production .env file or private credentials.
