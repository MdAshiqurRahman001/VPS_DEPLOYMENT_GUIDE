# 🚀 VPS Deployment Guide Using Termius

Put your website online, step by step. You need no server experience.

Ubuntu 24.04 | Node.js | Express.js | Prisma | MongoDB | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Part | What you do | When |
|---|---|---|
| Part 1 · Steps 1–6 | Prepare the server | Once per server |
| Part 2 · Steps 7–9 | Install the database and backups | Once per server |
| Part 3 · Steps 10–14 | Prepare your website | Once per website |
| Part 4 · Steps 15–17 | **Clone and deploy the backend** | Once per website |
| Part 5 · Steps 18–20 | **Clone and deploy the frontend** | Once per website |
| Part 6 · Steps 21–24 | Put it online with HTTPS | Once per website |
| Part 7 · Steps 25–27 | Publish a new version | Every update |
| Part 8 | Add another website | When needed |
| Part 9 | Fix a problem | When needed |
| Part 10 | Restore a backup | When needed |
| Part 11 | Extra options | Only if you want them |

**New website? Follow Parts 1 to 6 in order.** Ignore the rest for now.

---

# Before Starting

Have these ready:

- [ ] A **new, empty VPS** with **Ubuntu 24.04 LTS**, at least **2 GB RAM** (4 GB is better) and 30 GB disk. Do **not** choose Ubuntu 26.04: its newer Linux kernel can crash MongoDB 8.
- [ ] The server's **IP address** and **root password** (or SSH key) from your VPS provider.
- [ ] A **domain name** you can edit, such as `example.com`.
- [ ] A **GitHub account** that can open the project, with your latest code pushed to the `main` branch.
- [ ] Your **Brevo** SMTP login and key, already saved in `backend/.env`. The app uses them to send sign-up codes.
- [ ] A **password manager** to save one passphrase.

> ⚠️ **Fix these before real users join.** The starter app still lets a stranger sign up as an admin, read every user's data, including password hashes and login codes, and reset other people's passwords. Deploy it for testing, but finish tasks **T08a to T08d** in [TASKS.md](TASKS.md) and block the `role` field on sign-up before you share the address.

**Write down three names now.** You will type them later. Replace `example.com` with your domain.

| Name | Example | Your answer |
|---|---|---|
| Project name (short, lowercase) | `shop` | |
| Website address | `shop.example.com` | |
| API address | `api.shop.example.com` | |

---

# How to Follow This Guide

1. Copy **one box** at a time, paste it into Termius and press **Enter**.
2. **Wait until your prompt comes back** before you paste the next box. Some boxes take a few minutes.
3. Do the **Check** below the box. Continue only if it matches.
4. **Something different?** Stop, read the message and open [Part 9](#part-9--fix-a-problem).

Good to know:

- The start of your prompt shows who you are: `root@` manages the server, `deploy@` runs your apps. Each step says which one you need.
- `sudo -iu deploy` switches from root to deploy. `exit` goes back to root.
- Passwords stay invisible while you type. That is normal.
- If the prompt shows only `>`, the paste was cut off. Press **Ctrl + C** and paste the whole box again.

---

# PART 1 — PREPARE THE SERVER

---

## STEP 1 — Connect With Termius

1. Open **Termius → Hosts → New Host**.
2. Enter the **IP address**. Keep port **22** unless your provider gave you another one.
3. Enter the username **root** and your password or SSH key.
4. Save, connect and accept the server.

If your provider gave you the username `ubuntu`, connect with that name, then type `sudo -i` and press **Enter**. Do this every time you connect.

Now check that the server is suitable:

```bash
(
. /etc/os-release
kernel=$(uname -r | cut -d. -f1,2)
ram=$(awk '/MemTotal/ {print int($2/1024)}' /proc/meminfo)
fail() { echo "STOP: $1"; exit 1; }
[ "$(id -u)" = 0 ] || fail 'you are not root. Type: sudo -i'
[ "$VERSION_ID" = 24.04 ] || fail "this is Ubuntu $VERSION_ID. Reinstall the server with Ubuntu 24.04"
[ "$(printf '%s\n' 6.19 "$kernel" | sort -V | head -1)" = "$kernel" ] && [ "$kernel" != 6.19 ] || fail "Linux kernel $kernel can crash MongoDB 8. Ask your provider for the standard 24.04 image"
grep -qwE 'avx|atomics' /proc/cpuinfo || fail 'this processor cannot run MongoDB 8. Ask your provider for a CPU with AVX'
[ "$ram" -ge 1800 ] || fail "only $ram MB RAM. Choose a server with at least 2 GB"
echo 'OK — this server is suitable'
)
```

---

## STEP 2 — Update the Server

This takes a few minutes, then restarts the server.

```bash
(
set -e
export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a
cloud-init status --wait >/dev/null 2>&1 || true
for try in {1..30}; do
  apt-get update && apt-get -y -o DPkg::Lock::Timeout=600 -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold upgrade && break
  [ "$try" != 30 ] || { echo 'STOP: the update failed'; exit 1; }
  echo 'Ubuntu is busy. Trying again in 20 seconds...'; sleep 20
done
echo 'OK — updated. The server restarts now'
reboot
)
```

Termius disconnects. **Wait one minute, then connect again.**

---

## STEP 3 — Install the Programs

**1. Install everything the server needs:**

```bash
apt-get -o DPkg::Lock::Timeout=600 install -y git curl nano build-essential nginx cron certbot python3-certbot-nginx ufw docker.io openssl
```

**2. Start the services:**

```bash
systemctl enable --now nginx cron docker
```

**3. Add spare memory.** This stops builds from failing on small servers.

```bash
[ -e /swapfile ] || (fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && echo '/swapfile none swap sw 0 0' >> /etc/fstab)
swapon -a; free -h
```

**Check:** the `Swap` line shows `2.0Gi`.

---

## STEP 4 — Turn On the Firewall

**In your VPS provider's website:** if it has a firewall page, allow TCP ports **22**, **80** and **443**. If you connect on another SSH port, allow that instead of 22.

**In Termius:**

```bash
mkdir -p /run/sshd; for port in $(sshd -T | awk '/^port / {print $2}'); do ufw allow "$port/tcp"; done
```

```bash
ufw allow 80/tcp && ufw allow 443/tcp
```

```bash
ufw --force enable
```

**Check:** keep this window open and connect in a **second** Termius tab. If that works, continue. If it does not, type `ufw disable` in the first window.

---

## STEP 5 — Create the App User and Install Node.js

Your apps run as a separate user called `deploy`. That is safer than running them as `root`.

**1. Create the user:**

```bash
id deploy || adduser --disabled-password --gecos "" deploy
```

**2. Switch to that user:**

```bash
sudo -iu deploy
```

Your prompt now starts with `deploy@`.

**3. Install Node.js 22:**

```bash
[ -d ~/.nvm ] || git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
grep -q nvm.sh ~/.bashrc || echo '. ~/.nvm/nvm.sh' >> ~/.bashrc
. ~/.nvm/nvm.sh
```

```bash
nvm install 22 && nvm alias default 22
```

**4. Install PM2,** which keeps your apps running:

```bash
npm install -g pm2@6 && mkdir -p ~/projects ~/settings ~/uploads
```

**Check:** this prints a number starting with `v22` and one starting with `6`.

```bash
node --version && pm2 --version
```

---

## STEP 6 — Connect the Server to GitHub

You are still `deploy`.

**1. Create a key.** Invent a passphrase, type it twice and save it in your password manager. You need it each time you download code. If it asks to **overwrite**, answer `n`.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C my-vps
```

**2. Show the key:**

```bash
cat ~/.ssh/id_ed25519.pub
```

**3. Give it to GitHub.** Copy the whole line that starts with `ssh-ed25519`. Open [github.com/settings/keys](https://github.com/settings/keys), click **New SSH key**, paste the line and save.

**4. Tell the server how to recognise the real GitHub:**

```bash
echo 'github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl' > ~/.ssh/known_hosts
```

**5. Test it.** Type your passphrase when asked.

```bash
ssh -T git@github.com
```

**Check:** it says **successfully authenticated**. The words "does not provide shell access" are normal.

**6. Go back to root:**

```bash
exit
```

---

# PART 2 — INSTALL THE DATABASE

Do this part as `root`, once per server.

---

## STEP 7 — Start MongoDB

**1. Download MongoDB:**

```bash
docker pull mongo:8.0
```

**2. Create its storage and private key:**

```bash
docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -c '[ -e /data/configdb/rs.key ] || openssl rand -base64 512 > /data/configdb/rs.key; chmod 400 /data/configdb/rs.key; chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
```

**3. Start it:**

```bash
docker run -d --restart unless-stopped --name mongo-rs -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
```

**4. Wait 15 seconds,** then turn on the replica set. The app needs it.

```bash
docker exec mongo-rs mongosh --quiet --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

**5. Wait 15 seconds again,** then check:

```bash
docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'
```

**Check:** it says `true`. If it says `false`, wait and run the last box again.

---

## STEP 8 — Create the Database Passwords

The server invents the passwords and saves them where only root can read them. You never type them.

**1. Create the passwords:**

```bash
for name in admin backup; do [ -s /root/mongo-$name.yml ] || (umask 077; echo "password: \"$(openssl rand -hex 20)\"" > /root/mongo-$name.yml); done
```

**2. Create the database users:**

```bash
(
export ADMIN_PW=$(cut -d'"' -f2 /root/mongo-admin.yml) BACKUP_PW=$(cut -d'"' -f2 /root/mongo-backup.yml)
docker exec -e ADMIN_PW -e BACKUP_PW mongo-rs mongosh admin --quiet --norc --eval '
db.createUser({user:"siteAdmin",pwd:process.env.ADMIN_PW,roles:["root"]});
db.auth("siteAdmin",process.env.ADMIN_PW);
db.createUser({user:"dailyBackup",pwd:process.env.BACKUP_PW,roles:["backup"]});
print("OK — database users created");'
)
```

**Never delete** `/root/mongo-admin.yml`, `/root/mongo-backup.yml` or the Docker volumes `mongo-data` and `mongo-config`.

---

## STEP 9 — Turn On Daily Backups

The server saves a copy of the database and uploaded files every day and keeps each copy for about a week.

```bash
(
set -e
install -d -m 700 /var/backups/mongo /var/backups/vps-uploads
cat > /etc/cron.daily/mongo-backup <<'EOF'
#!/bin/bash
set -eu
umask 077
cd /var/backups/mongo
file="rs0-$(date -u +%F-%H%M%S).gz"
docker exec -i -u root mongo-rs mongodump --config=/dev/stdin --username=dailyBackup --authenticationDatabase=admin --archive --gzip --oplog --quiet < /root/mongo-backup.yml > "$file.partial"
gzip -t "$file.partial"
mv "$file.partial" "$file"
find . -maxdepth 1 -name 'rs0-*' -type f -mtime +6 -delete
EOF
cat > /etc/cron.daily/vps-uploads <<'EOF'
#!/bin/bash
set -eu
umask 077
test -d /home/deploy/uploads || exit 0
cd /var/backups/vps-uploads
file="uploads-$(date -u +%F-%H%M%S).tar.gz"
sudo -Hu deploy tar -C /home/deploy -czf - uploads > "$file.partial"
gzip -t "$file.partial"
mv "$file.partial" "$file"
find . -maxdepth 1 -name 'uploads-*' -type f -mtime +6 -delete
EOF
chmod 700 /etc/cron.daily/mongo-backup /etc/cron.daily/vps-uploads
/etc/cron.daily/mongo-backup
ls -lh /var/backups/mongo
echo 'OK — backups are on'
)
```

These copies are on the same server. If the server is lost, they are lost too. **Turn on snapshots or backups in your VPS provider's website as well.**

---

# PART 3 — PREPARE YOUR WEBSITE

---

## STEP 10 — Point Your Domain to the Server

Open the website where you manage your domain and find **DNS settings**. Add two records:

| Type | Name | Value |
|---|---|---|
| A | `shop` | Your server's IP address |
| A | `api.shop` | The same IP address |

- Use your own names instead of `shop`.
- **Cloudflare:** set both records to **DNS only** (grey cloud).
- Delete any **AAAA** record with the same name.

---

## STEP 11 — Save Your Website's Names

As `root`, paste this box and answer the questions. The server remembers your answers, so you can copy the later boxes **without changing anything**.

| Question | Example |
|---|---|
| Project name | `shop` |
| Website address | `shop.example.com` |
| API address | `api.shop.example.com` |
| Backend repository | `your-github-name/your-project` |
| Frontend repository | Press **Enter** if it is the same repository |

```bash
(
read -rp 'Project name: ' app
read -rp 'Website address: ' web
read -rp 'API address: ' api
read -rp 'Backend repository: ' back
read -rp 'Frontend repository: ' front
host='^([a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+[a-z]{2,63}$'
repo='^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$'
front=${front:-$back}
[[ $app =~ ^[a-z0-9][a-z0-9_-]{0,31}$ ]] || { echo 'STOP: use only small letters and numbers in the project name'; exit 1; }
[[ $web =~ $host && $api =~ $host && $web != "$api" ]] || { echo 'STOP: check the two addresses. Leave out https://'; exit 1; }
[[ $back =~ $repo && $front =~ $repo ]] || { echo 'STOP: a repository looks like name/project'; exit 1; }
mkdir -p /etc/vps-sites
file=/etc/vps-sites/$app.env
[ ! -e "$file" ] || { echo "STOP: $app already exists. Use Step 12 to choose it"; exit 1; }
n=0; while grep -qs "BACKEND_PORT=$((5000+n))$" /etc/vps-sites/*.env || [ -n "$(ss -Hltn "sport = :$((5000+n)) or sport = :$((3000+n))")" ]; do n=$((n+1)); done
printf '%s\n' "APP=$app" "WEB=$web" "API=$api" "BACKEND_REPO=$back" "FRONTEND_REPO=$front" "BACKEND_PORT=$((5000+n))" "FRONTEND_PORT=$((3000+n))" > "$file"
cat "$file"
echo 'OK — names saved'
)
```

**Typed something wrong?** Correct it with `nano /etc/vps-sites/shop.env`, using your project name. Save with **Ctrl + O**, **Enter**, then **Ctrl + X**.

---

## STEP 12 — Choose the Website

This tells the server which website you are working on. Type your project name.

```bash
read -rp 'Project name: ' name; [ -f "/etc/vps-sites/$name.env" ] && ln -sfn "/etc/vps-sites/$name.env" /etc/vps-sites/current || echo 'STOP: unknown name'
```

```bash
for f in /root/.bashrc /home/deploy/.bashrc; do grep -q vps-sites "$f" || echo '[ -r /etc/vps-sites/current ] && . /etc/vps-sites/current' >> "$f"; done; . /etc/vps-sites/current; echo "Working on: $APP"
```

**Check:** it shows your project name.

Now check your domain:

```bash
curl -4 -s https://checkip.amazonaws.com; getent ahosts "$WEB" | grep STREAM; getent ahosts "$API" | grep STREAM
```

**Check:** all three lines start with the **same IP address**. If a line is missing or different, wait 10 minutes and try again. Do not continue before they match.

---

## STEP 13 — Create the Website's Database

As `root`. This creates a database user and saves the server's settings in one private file.

```bash
(
set -e
. /etc/vps-sites/current
file=/home/deploy/settings/$APP.env
[ ! -e "$file" ] || { echo 'STOP: this website already has a database'; exit 1; }
export APP ADMIN_PW=$(cut -d'"' -f2 /root/mongo-admin.yml) APP_PW=$(openssl rand -hex 20)
docker exec -e APP -e ADMIN_PW -e APP_PW mongo-rs mongosh admin --quiet --norc --eval '
db.auth("siteAdmin",process.env.ADMIN_PW);
const d=db.getSiblingDB("app_"+process.env.APP), u="user_"+process.env.APP;
if (d.getUser(u)) d.changeUserPassword(u,process.env.APP_PW);
else d.createUser({user:u,pwd:process.env.APP_PW,roles:["readWrite"]});'
umask 077
cat > "$file" <<EOF
DATABASE_URL='mongodb://user_$APP:$APP_PW@127.0.0.1:27017/app_$APP?authSource=app_$APP&replicaSet=rs0&directConnection=true'
NODE_ENV=production
VPS_MODE=true
PORT=$BACKEND_PORT
FRONTEND_BASE_URL=https://$WEB
RESET_PASS_LINK=https://$WEB/auth/reset-password
GOOGLE_CALLBACK_URL=https://$WEB/api/v1/auth/google/callback
FACEBOOK_CALLBACK_URL=https://$WEB/api/v1/auth/facebook/callback
UPLOAD_PROVIDER=vps
VPS_UPLOAD_DIR=/home/deploy/uploads/$APP
VPS_UPLOAD_ORIGIN=https://$API
VPS_FILES_DIR=/home/deploy/uploads/$APP/private
MAIL_PROVIDER=brevo
EOF
chown deploy:deploy "$file"
echo 'OK — database and settings created'
)
```

**What about `.env`?** Your `backend/.env` comes with the code from GitHub. The settings file above only replaces the values that must be different on the server, such as the database address. You do not edit `.env` on the server.

---

<a id="services"></a>

## STEP 14 — Check Your Code on Your Computer

⚠️ **Do this step on your own computer, not in Termius.** Your code must already be pushed to `main`.

1. **Check the sender.** The address in `backend/src/shared/emailSender.ts` must be **your** address, verified in Brevo under **Senders**. If you change it, push the change.
2. **Check Brevo.** Under **Security → Authorized IPs**, add your server's IP address or turn the restriction off.
3. **Scan the code.** Open the project in VS Code, choose **Terminal → New Terminal** (on Windows, **Git Bash**) and paste:

```bash
(
set -eu
fail() { echo "STOP: $1"; exit 1; }
cd "$(git rev-parse --show-toplevel)"
[ "$(git branch --show-current)" = main ] || fail 'switch to the main branch first'
[ -z "$(git status --porcelain)" ] || fail 'you have changes that are not committed and pushed'
slug=$(git remote get-url origin | sed -E 's#^(git@github\.com:|https://([^@/]*@)?github\.com/)##; s#/$##; s#\.git$##')
printf '%s\n' "$slug" | grep -Eq '^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$' || fail 'this project is not on GitHub'
guard=.github/scripts/github-malware-guard.mjs
if [ -f "$guard" ] || [ -f backend/src/shared/prisma.ts ]; then
  tmp=$(mktemp -d)
  trap 'rm -rf "$tmp"' EXIT
  git show "HEAD:$guard" > "$tmp/guard.mjs"
  pin=$(node -e 'console.log(require("crypto").createHash("sha256").update(require("fs").readFileSync(process.argv[1])).digest("hex"))' "$tmp/guard.mjs")
  git show HEAD:.github/workflows/repository-malware-scan.yml | grep -F "$pin " | grep -Fq '"$scanner"' || fail 'the malware scanner was changed'
  node "$tmp/guard.mjs" scan HEAD || fail 'malware check failed'
  node "$tmp/guard.mjs" worktree || fail 'malware check failed'
fi
sha=$(git rev-parse HEAD)
[ "$(git ls-remote origin refs/heads/main | cut -f1)" = "$sha" ] || fail 'GitHub has a different version. Push your code or check who changed it'
echo 'OK — copy the next line:'
echo "$sha"
)
```

**Copy the last line and keep it.** It is the version number of your clean code. Before running anything, you will check that the server downloaded the same version.

**Backend and frontend in separate repositories?** Run the box in both and keep both numbers.

---

# PART 4 — DEPLOY THE BACKEND

---

## STEP 15 — Clone the Backend

Go back to **Termius**.

**1. Switch to the app user:**

```bash
sudo -iu deploy
```

**2. Download the code from GitHub.** Type your passphrase when asked.

If the backend and frontend are in **one repository** (this starter is):

```bash
git clone "git@github.com:$BACKEND_REPO.git" ~/projects/$APP
```

Only if they are in **two separate repositories**, use this instead:

```bash
git clone "git@github.com:$BACKEND_REPO.git" ~/projects/$APP/backend
```

**3. Check the version:**

```bash
cd ~/projects/$APP/backend && git rev-parse HEAD
```

**Check:** the number is **the same** as the one from Step 14. If it is different, stop: someone changed the code on GitHub. Repeat Step 14 before you continue.

---

## STEP 16 — Build the Backend

You are still `deploy`.

**1. Check the email keys.** The answer must be `2`. Otherwise, fill in `BREVO_SMTP_USER` and `BREVO_SMTP_PASS` in `backend/.env` on your computer and push. Then follow [Part 7](#part-7--publish-a-new-version) from Step 25, and come back here.

```bash
cd ~/projects/$APP/backend && grep -cE '^BREVO_SMTP_(USER|PASS)=.+' .env
```

**2. Install the packages.** This takes a few minutes.

```bash
cd ~/projects/$APP/backend && npm ci --include=dev
```

npm may show warnings about vulnerabilities. Ignore them here, and **do not** run `npm audit fix --force`. It can break the app.

**3. Create the database tables:**

```bash
(set -a; . ~/settings/$APP.env; cd ~/projects/$APP/backend && npx prisma db push)
```

**Check:** it says **Your database indexes are now in sync**.

**4. Build:**

```bash
cd ~/projects/$APP/backend && npm run build && echo 'OK — backend built'
```

---

## STEP 17 — Start the Backend

**1. Create the uploads folder:**

```bash
mkdir -p -m 700 ~/uploads/$APP
```

**2. Start it:**

```bash
(set -a; . ~/settings/$APP.env; cd ~/projects/$APP/backend && pm2 start npm --name "$APP-backend" -- start)
```

**3. Wait 10 seconds,** then test it:

```bash
curl -s http://127.0.0.1:$BACKEND_PORT/; echo
```

**Check:** it says **The server is running!** If not, run `pm2 logs "$APP-backend" --lines 40 --nostream` to see the error.

---

# PART 5 — DEPLOY THE FRONTEND

You are still `deploy`.

---

## STEP 18 — Clone the Frontend

**One repository?** You already downloaded the frontend in Step 15. **Go to Step 19.**

**Two repositories?** Download it now and check the version, as in Step 15:

```bash
git clone "git@github.com:$FRONTEND_REPO.git" ~/projects/$APP/frontend
```

```bash
cd ~/projects/$APP/frontend && git rev-parse HEAD
```

---

## STEP 19 — Build the Frontend

**1. Tell the frontend its web addresses:**

```bash
cat > ~/projects/$APP/frontend/.env.production.local <<EOF
NEXT_PUBLIC_ENV=production
NEXT_PUBLIC_PORT=$BACKEND_PORT
NEXT_PUBLIC_BASE_URL=https://$WEB/api/v1
NEXT_PUBLIC_DEV_BASE_URL=https://$WEB/api/v1
NEXT_PUBLIC_WS_URL=wss://$WEB/ws
EOF
```

**2. Install the packages:**

```bash
cd ~/projects/$APP/frontend && npm ci --include=dev
```

**3. Build.** This takes a few minutes.

```bash
cd ~/projects/$APP/frontend && npm run build && cp -r public .next/standalone/ && cp -r .next/static .next/standalone/.next/ && echo 'OK — frontend built'
```

---

## STEP 20 — Start the Frontend

**1. Start it:**

```bash
cd ~/projects/$APP/frontend && PORT=$FRONTEND_PORT HOSTNAME=127.0.0.1 NODE_ENV=production pm2 start .next/standalone/server.js --name "$APP-frontend"
```

**2. Wait 10 seconds,** then test it:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:$FRONTEND_PORT/
```

**Check:** it says `200`.

**3. Remember both apps after a restart:**

```bash
pm2 save
```

**4. Go back to root:**

```bash
exit
```

**5. Start the apps by themselves after a restart:**

```bash
echo '@reboot deploy /bin/bash -c ". /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

---

# PART 6 — PUT IT ONLINE

Do this part as `root`.

---

## STEP 21 — Connect Your Domain

Nginx receives visitors and sends them to your apps.

**1. Create the Nginx settings:**

```bash
(
. /etc/vps-sites/current
headers='proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
    client_max_body_size 20m;
    access_log off;'
upload="location = /api/v1/users/upload-file {
        proxy_pass http://127.0.0.1:$BACKEND_PORT;
        client_max_body_size 501m;
        proxy_request_buffering off;
    }"
cat > "/etc/nginx/conf.d/$APP.conf" <<EOF
server {
    listen 80;
    server_name $WEB;
    $headers
    $upload
    location /api/v1/ { proxy_pass http://127.0.0.1:$BACKEND_PORT; }
    location = /ws { proxy_pass http://127.0.0.1:$BACKEND_PORT; }
    location / { proxy_pass http://127.0.0.1:$FRONTEND_PORT; }
}
server {
    listen 80;
    server_name $API;
    $headers
    $upload
    location / { proxy_pass http://127.0.0.1:$BACKEND_PORT; }
}
EOF
)
```

**2. Test and load them:**

```bash
nginx -t && systemctl reload nginx && echo 'OK — Nginx is ready'
```

---

## STEP 22 — Turn On HTTPS

```bash
. /etc/vps-sites/current; certbot --nginx --redirect -d "$WEB" -d "$API"
```

| Question | Your answer |
|---|---|
| Enter email address | Your email |
| Agree to the terms | `Y` |
| Share your email with EFF | `N` |

**Check:** it says **Congratulations** or **Successfully deployed certificate**. HTTPS renews itself from now on.

Now test both addresses:

```bash
curl -s -o /dev/null -w '%{http_code}\n' "https://$WEB/"; curl -s "https://$API/"; echo
```

**Check:** the first line is `200` and the second says **The server is running!**

---

## STEP 23 — Try the Website

- [ ] Open your website address. The home page appears.
- [ ] Sign up with your own email. The code arrives.
- [ ] Sign out and sign in again.
- [ ] Upload a profile photo.
- [ ] Open **Dashboard → Profile → My Files**. Upload a file and download it again.

**Make yourself admin.** After you sign up and enter the emailed code, run this as `root` and type your email:

```bash
(
. /etc/vps-sites/current
read -rp 'Your email: ' EMAIL
export APP EMAIL ADMIN_PW=$(cut -d'"' -f2 /root/mongo-admin.yml)
docker exec -e APP -e EMAIL -e ADMIN_PW mongo-rs mongosh admin --quiet --norc --eval '
db.auth("siteAdmin",process.env.ADMIN_PW);
const r=db.getSiblingDB("app_"+process.env.APP).users.updateOne({email:process.env.EMAIL,emailVerified:true},{$set:{role:"ADMIN",isApproved:true}});
print(r.matchedCount ? "OK — sign out and sign in again" : "STOP: no verified account uses that email");'
)
```

---

## STEP 24 — Test a Restart

```bash
reboot
```

**Wait two minutes**, connect again and check both apps:

```bash
sudo -iu deploy bash -ic 'pm2 list'
```

**Check:** both say **online**, and your website opens. Then test HTTPS renewal and backups:

```bash
certbot renew --dry-run
```

```bash
/etc/cron.daily/mongo-backup && /etc/cron.daily/vps-uploads && ls -lh /var/backups/mongo /var/backups/vps-uploads
```

---

# 🎉 YOUR WEBSITE IS LIVE

You can close Termius. The website keeps running.

---

# PART 7 — PUBLISH A NEW VERSION

---

## STEP 25 — Download the New Code

1. Push your new code to `main`.
2. Repeat **[Step 14](#step-14--check-your-code-on-your-computer)** on your computer and copy the new version number.
3. In Termius, as `root`, save a backup:

```bash
/etc/cron.daily/mongo-backup && echo 'OK — backup saved'
```

4. **More than one website?** Choose the right one with the first box of [Step 12](#step-12--choose-the-website).
5. Switch to the app user:

```bash
sudo -iu deploy
```

6. Download the new code without using it yet:

```bash
cd ~/projects/$APP/backend && git fetch origin main && git rev-parse FETCH_HEAD
```

**Check:** the last line is **the same** as your version number. If not, stop and repeat Step 14.

7. Use the new code:

```bash
git merge --ff-only FETCH_HEAD
```

**Two repositories?** Repeat 6 and 7 with `frontend` instead of `backend` if the frontend changed.

---

## STEP 26 — Update the Backend

Skip this step if only the frontend changed. Run one box at a time.

```bash
cd ~/projects/$APP/backend && npm ci --include=dev
```

```bash
(set -a; . ~/settings/$APP.env; cd ~/projects/$APP/backend && npx prisma db push)
```

```bash
cd ~/projects/$APP/backend && npm run build && echo 'OK — backend built'
```

```bash
(set -a; . ~/settings/$APP.env; pm2 restart "$APP-backend" --update-env && pm2 save)
```

---

## STEP 27 — Update the Frontend

Skip this step if only the backend changed.

```bash
cd ~/projects/$APP/frontend && npm ci --include=dev
```

```bash
cd ~/projects/$APP/frontend && npm run build && cp -r public .next/standalone/ && cp -r .next/static .next/standalone/.next/ && echo 'OK — frontend built'
```

```bash
pm2 restart "$APP-frontend" && pm2 save
```

Return to root, then open your website and try the change:

```bash
exit
```

**The new version is broken?** Undo the change on your computer with `git revert`, push it and repeat this part.

---

# PART 8 — ADD ANOTHER WEBSITE

Use the same server. Repeat **Parts 3 to 6** with a new project name and two new addresses, for example `food`, `food.example.com` and `api.food.example.com`.

The server chooses free ports. Your GitHub key must be able to open the new project. Plan about 1 GB of RAM per website.

---

# PART 9 — FIX A PROBLEM

## Look at the Apps

Switch to the app user with `sudo -iu deploy`, then:

| I want to… | Type |
|---|---|
| See if the apps are running | `pm2 list` |
| Read backend errors | `pm2 logs "$APP-backend" --lines 40 --nostream` |
| Read frontend errors | `pm2 logs "$APP-frontend" --lines 40 --nostream` |
| Restart the backend | `pm2 restart "$APP-backend"` |
| Restart the frontend | `pm2 restart "$APP-frontend"` |
| Go back to root | `exit` |

Logs can contain private data, so do not post them publicly.

## Common Problems

| Problem | What to do |
|---|---|
| I lost the connection | Reconnect. In Parts 4, 5 and 7, type `sudo -iu deploy` again. Repeat the last box. |
| `$APP` is empty, or a path looks wrong | Repeat [Step 12](#step-12--choose-the-website), then type `sudo -iu deploy` again. |
| `Could not get lock` or `Unable to lock` | Ubuntu is updating itself. Wait five minutes and repeat the box. |
| `Permission denied (publickey)` | Repeat Step 6, parts 2 to 5. |
| `destination path already exists` | The code is already downloaded. Continue with the version check. |
| The container name `mongo-rs` is already in use | MongoDB already exists. Run `docker start mongo-rs` and continue. |
| `already initialized` in Step 7 | That part is already done. Continue. |
| `already exists` in Step 8 | That part is already done. Continue. |
| `Script already launched` | The app already runs. Use the restart command above. |
| The build stopped with **Killed** | The server ran out of memory. Choose a bigger server plan and repeat the box. |
| Certbot failed | Check your domain with the last box of Step 12. Make sure ports 80 and 443 are open at your provider. |
| The website shows **502** | An app is not running. Read its errors, then restart it. |
| Emails do not arrive | Check spam, then Brevo's **Transactional → Logs**. Check the sender and authorized IPs in Step 14. |
| Uploads fail | One file can be up to 500 MB. Each user gets 2 GB and 100 files. Run `df -h /` to see free disk space. |
| The database is down | As root, run `docker start mongo-rs`, then `docker logs --tail 30 mongo-rs`. |

**Never delete the database, its Docker volumes or its password files to fix an error.** Take a snapshot at your provider and ask for help instead.

---

# PART 10 — RESTORE A BACKUP

⚠️ Restoring **replaces** current data with older data. Use it only when data is lost or damaged.

## Restore the Database

The box shows your backups, then asks which one to use. It saves a fresh copy first.

```bash
(
set -euo pipefail
read -rp 'Project name: ' app
[ -f "/etc/vps-sites/$app.env" ] || { echo 'STOP: unknown project'; exit 1; }
ls -1 /var/backups/mongo/rs0-*.gz
read -rp 'Paste the backup file to use: ' file
gzip -t "$file"
read -rp "This replaces all data of $app. Type $app to continue: " answer
[ "$answer" = "$app" ] || { echo 'STOP: cancelled. Nothing changed'; exit 1; }
docker cp "$file" mongo-rs:/tmp/restore.gz
/etc/cron.daily/mongo-backup
docker exec -i -u root mongo-rs mongorestore --config=/dev/stdin --username=siteAdmin --authenticationDatabase=admin --archive=/tmp/restore.gz --gzip --drop --nsInclude="app_$app.*" < /root/mongo-admin.yml
docker exec -u root mongo-rs rm /tmp/restore.gz
echo 'OK — database restored'
)
```

## Restore Uploaded Files

This brings back missing files. Newer files stay.

```bash
(
set -euo pipefail
read -rp 'Project name: ' app
[ -f "/etc/vps-sites/$app.env" ] || { echo 'STOP: unknown project'; exit 1; }
ls -1 /var/backups/vps-uploads/uploads-*.tar.gz
read -rp 'Paste the backup file to use: ' file
gzip -t "$file"
cd /home/deploy
sudo -Hu deploy tar -C /home/deploy -xzf - "uploads/$app" < "$file"
echo 'OK — files restored'
)
```

---

# PART 11 — EXTRA OPTIONS

Skip this part unless you need it.

## Change the Photo or Email Service

Put the new service's keys in `backend/.env` and publish them with Part 7. Then, as `deploy`, open the server's settings:

```bash
nano ~/settings/$APP.env
```

| Setting | Choices |
|---|---|
| `UPLOAD_PROVIDER` | `vps` or `cloudinary` |
| `MAIL_PROVIDER` | `brevo` or `vps` |
| `VPS_MAIL_FROM` | Add this line only for `vps` email, such as `VPS_MAIL_FROM=noreply@example.com` |

Save with **Ctrl + O**, **Enter**, **Ctrl + X**. Then restart the backend:

```bash
(set -a; . ~/settings/$APP.env; pm2 restart "$APP-backend" --update-env && pm2 save)
```

Old photos keep working. Test a photo and an email afterwards.

## Send Email From Your Own Server

Brevo is easier and more reliable. Choose this only if your provider says **yes** to all three questions:

- Can my server send email on outgoing port 25?
- Is my IP address permanent?
- Can I set reverse DNS (PTR)?

**1. Two settings in your browser**

- In your domain's DNS, add an **A** record named `mail` with your server's IP address.
- In your VPS provider's website, set **reverse DNS** for the IP address to `mail.example.com`, using your domain.

**2. Install the mail programs in Termius.** Use this only on a server that has no mail setup. For **Signing domain**, type your domain, such as `example.com`.

```bash
(
set -eu
read -rp 'Signing domain: ' domain
read -rp 'Server IP address: ' ip
[[ "$domain" =~ ^([a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+[a-z]{2,63}$ ]] || { echo 'STOP: check the domain'; exit 1; }
python3 -c 'import ipaddress,sys; assert ipaddress.IPv4Address(sys.argv[1]).is_global' "$ip"
host="mail.$domain"
test ! -e /etc/postfix/main.cf && test ! -e /etc/opendkim.conf && test ! -e /etc/opendkim/keys || { echo 'STOP: mail is already set up here'; exit 1; }
apt-get update
apt-get install -y dnsutils
dig +short A "$host" | grep -Fxq "$ip" || { echo "STOP: the A record for $host is not ready"; exit 1; }
dig +short -x "$ip" | grep -Fixq "$host." || { echo 'STOP: reverse DNS is not ready'; exit 1; }
printf '%s\n' "postfix postfix/mailname string $host" 'postfix postfix/main_mailer_type select Local only' | debconf-set-selections
DEBIAN_FRONTEND=noninteractive apt-get install -y postfix opendkim opendkim-tools
install -d -m 750 -o opendkim -g opendkim /etc/opendkim/keys
sudo -u opendkim opendkim-genkey -b 2048 -D /etc/opendkim/keys -d "$domain" -s vps
chmod 600 /etc/opendkim/keys/vps.private
cat > /etc/opendkim.conf <<DKIM
Syslog yes
Mode s
UserID opendkim
UMask 007
PidFile /run/opendkim/opendkim.pid
Socket inet:8891@127.0.0.1
Canonicalization relaxed/simple
Domain $domain
Selector vps
KeyFile /etc/opendkim/keys/vps.private
DKIM
postconf -e "myhostname = $host" "mydomain = $domain" 'myorigin = $mydomain' \
 'inet_interfaces = loopback-only' 'inet_protocols = ipv4' 'mynetworks = 127.0.0.0/8' \
 'mydestination = $myhostname, localhost.localdomain, localhost' \
 'relayhost =' 'default_transport = smtp' 'relay_transport = relay' \
 'smtpd_relay_restrictions = permit_mynetworks, reject_unauth_destination' \
 'smtpd_milters = inet:127.0.0.1:8891' 'non_smtpd_milters = $smtpd_milters' \
 'milter_default_action = tempfail' 'milter_protocol = 6' 'smtp_tls_security_level = encrypt'
postfix check
systemctl enable opendkim postfix
systemctl restart opendkim
systemctl restart postfix
echo
echo 'Record 1 name:  vps._domainkey'
echo 'Record 1 value:'
python3 -c 'import re; print("".join(re.findall(r"\"([^\"]*)\"",open("/etc/opendkim/keys/vps.txt").read())))'
echo 'Record 2 name:  @'
echo "Record 2 value: v=spf1 ip4:$ip -all"
echo 'Record 3 name:  _dmarc'
echo 'Record 3 value: v=DMARC1; p=none'
echo 'OK — add these three TXT records to your DNS'
)
```

**3. Add the three TXT records** to your domain's DNS.

- **Already have a record that starts with `v=spf1`?** Do not add a second one. Add `ip4:YOUR-SERVER-IP` to it, just before its last word.
- **Already have a `_dmarc` record?** Keep it as it is.

**4. Check.** Wait 10 minutes, then run:

```bash
opendkim-testkey -d "$(postconf -h mydomain)" -s vps -k /etc/opendkim/keys/vps.private -vvv
```

Look for **key OK**. Then follow [Change the photo or email service](#change-the-photo-or-email-service) and set `MAIL_PROVIDER=vps`.

If an email does not arrive, run `postqueue -p` to see waiting messages and the reason.

## Move an Existing Website Here

This guide creates an **empty** database. It does not copy old users or files. Keep the old website running, deploy here under a test address, copy the data and test it before you change the live domain. Ask a developer to help with the data copy.

---

# END OF GUIDE
