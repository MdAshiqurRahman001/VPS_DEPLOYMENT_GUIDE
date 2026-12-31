# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server | Node.js | Express.js | Prisma | Self-Hosted MongoDB | Replica Set | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Task | Section |
|---|---|
| Understand how it works | [How It Works](#how-it-works) |
| Set up a fresh VPS | Part 1 (Steps 1–8) |
| Deploy the backend and frontend | Part 2 (Steps 9–14) |
| Put the website online | Part 3 (Steps 15–17) |
| Update the website after a GitHub push | Part 4 |
| Deploy another project | Part 5 |
| Change keys, photo storage or email | Part 6 |
| Fix a problem | Part 7 |
| Restore a backup | Part 8 |
| Copy an existing database | Part 9 |

**New website? Follow Steps 1 to 17 in order.** The other parts are for later.

**Already did Steps 1 to 10, or got stuck at Step 11, 12 or 13 of the earlier guide?** Push your newest code to GitHub, then continue at **Step 11**. It keeps your server, database and project settings. If the code on the server was changed, it offers you a clean copy.

---

# How It Works

You use **the same boxes for every project**. They look at your code and choose the right way.

| The box checks | Result |
|---|---|
| Are the backend and frontend in **one repository**? | One link. Both are downloaded, built and started together |
| Are they in **two repositories**? | It asks for the backend link, then the frontend link. The backend is built first, then the frontend |
| Did `.env` come **from GitHub**? | It uses that `.env`. Otherwise it opens a ready-made one for you |
| Where should **photos** go? | You choose: this VPS, Cloudinary or DigitalOcean Spaces |
| Who sends **email**? | You choose: Brevo or a Gmail app password |

They also create the database, passwords, ports, website addresses and backups.

## Your Code Is Never Changed on the Server

The code on the server is an exact copy of GitHub. The boxes only build it. Everything that differs on the server is saved **outside** your code, in `/home/deploy/settings/`.

```text
backend/.env                       your keys (from GitHub, or made in Step 12)
        +
/home/deploy/settings/shop.env     server values: database, port, addresses,
        ↓                          photo storage, email, extra keys
the running backend                if both have the same name, the settings file wins
```

So your `.env` can keep its development values, such as `localhost` addresses.

## How the App Chooses Photo Storage and Email

The backend reads two names when it starts:

| Name | Allowed values | Keys it needs |
|---|---|---|
| `UPLOAD_PROVIDER` | `vps` | None |
| | `cloudinary` | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| | `digitalocean` | `DO_SPACE_ENDPOINT`, `DO_SPACE_ACCESS_KEY`, `DO_SPACE_SECRET_KEY`, `DO_SPACE_BUCKET` |
| `MAIL_PROVIDER` | `brevo` | `BREVO_SMTP_USER`, `BREVO_SMTP_PASS`, and your sender in `MAIL_FROM` |
| | `gmail` | `EMAIL`, `APP_PASS` |

- **Step 13 sets them for you.** It asks what you want and saves the answer in the settings file.
- **Name is empty** (for example on your computer)? The app uses the first provider whose keys are filled in: Cloudinary, then DigitalOcean, then the VPS. For email: Brevo, then Gmail.
- **My Files** (private user files) are always saved on the VPS.

---

# What This Guide Creates

**One repository** (like this code base):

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
└── projects/
    └── shop/             ← the repo
        ├── .git/
        ├── package.json
        ├── backend/
        └── frontend/
```

**Two separate repositories:**

```text
Ubuntu VPS
│
├── Nginx, Node.js, PM2, Certbot, Docker + MongoDB (same as above)
│
└── projects/
    ├── shop/
    │   ├── backend/      ← backend repo
    │   └── frontend/     ← frontend repo
    ├── food/
    │   ├── backend/
    │   └── frontend/
    └── travel/
        ├── backend/
        └── frontend/
```

You can mix both kinds on one server.

**Where to find things on the server:**

| What | Where |
|---|---|
| Your code | `/home/deploy/projects/shop` |
| Backend settings of this server | `/home/deploy/settings/shop.env` |
| Frontend settings of this server | `/home/deploy/settings/shop-frontend.env` |
| Photos and user files | `/home/deploy/uploads/shop` |
| Addresses and ports | `/etc/vps-sites/shop.env` |
| Nginx settings | `/etc/nginx/conf.d/shop.conf` |
| Database backups | `/var/backups/mongo` |
| File backups | `/var/backups/vps-uploads` |

---

# Before Starting

You need:

- A VPS with **Ubuntu 24.04 LTS**, at least **2 GB RAM** (4 GB is better) and 30 GB disk. Do **not** choose 26.04: its newer Linux kernel can crash MongoDB 8.
- The server's **IP address** and **root login**
- **Termius** installed
- A **domain name**
- Your code on **GitHub**, on the repository's default branch
- A **password manager** to save one passphrase

This guide fits projects built like this code base: Express + Prisma (MongoDB) backend, Next.js frontend, and the same names in `.env`.

> ⚠️ **Fix these before real users join.** The starter app still lets a stranger sign up as an admin, read every user's data, including password hashes and login codes, and reset other people's passwords. Deploy it for testing, but finish tasks **T08a to T08d** in [TASKS.md](TASKS.md) and block the `role` field on sign-up before you share the address.

---

# How to Follow This Guide

1. Copy **one box**, paste it into Termius and press **Enter**.
2. Wait until the box finishes. Some take a few minutes.
3. **`OK`** at the end means continue with the next step.
4. **`STOP`**, or no `OK`? Read the message, fix that one thing and paste the same box again.

You never edit a box. If a box needs something from you, it asks.

- Passwords stay invisible while you type. That is normal.
- **Disconnected?** Connect again and paste the same box again. For Steps 11 to 14, first run `sudo -iu deploy`.
- **When a file opens (nano):** paste or edit, then press **Ctrl + O**, **Enter**, **Ctrl + X**.

---

# PART 1 — INITIAL VPS SETUP

Do this part **once per server**, as `root`.

**Already did Part 1?** Go to Part 2. Only if Step 10 stops with `do Step 7 first`, your server comes from a much older guide: run Steps 3, 5, 7 and 8. They keep what you have and add what is missing.

---

## STEP 1 — Connect and Check the Server

1. Open **Termius → Hosts → New Host**.
2. Enter the **IP address**, the username **root** and your password or SSH key.
3. Connect and accept the server.

Your provider gave you the username `ubuntu`? Connect with it, then type `sudo -i` every time.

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

This takes a few minutes, then the server restarts.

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

This installs Nginx, Certbot, Docker and the other tools, and adds spare memory for builds.

```bash
(
set -e
export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a
apt-get update
apt-get -o DPkg::Lock::Timeout=600 install -y git curl nano sudo build-essential nginx cron certbot python3-certbot-nginx ufw openssl dnsutils
command -v docker >/dev/null || apt-get -o DPkg::Lock::Timeout=600 install -y docker.io
systemctl enable --now nginx cron docker
if [ -z "$(swapon --show)" ] && [ ! -e /swapfile ]; then
  fallocate -l 2G /swapfile
  chmod 600 /swapfile
  mkswap /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
  swapon /swapfile
fi
echo 'OK — programs installed'
)
```

---

## STEP 4 — Turn On the Firewall

**First, in your VPS provider's website:** if it has a firewall page, allow TCP ports **22**, **80** and **443**. If you connect on another SSH port, allow that instead of 22.

```bash
(
set -e
mkdir -p /run/sshd
for port in $(sshd -T | awk '/^port / {print $2}') 80 443; do ufw allow "$port/tcp"; done
ufw --force enable
echo 'OK — firewall is on'
)
```

**Check:** keep this window open and connect in a **second** Termius tab. If it does not connect, type `ufw disable` in the first window.

---

## STEP 5 — Create the App User and Install Node.js

This creates the user `deploy`, installs Node.js 22 and PM2, and adds a small command that checks downloaded code for the known malware.

```bash
(
set -e
cd /
id deploy >/dev/null 2>&1 || adduser --disabled-password --gecos "" deploy
sudo -Hu deploy bash -c '
cd ~ && mkdir -p projects settings uploads && chmod 700 settings uploads &&
{ [ -d .nvm ] || git clone -q -c advice.detachedHead=false --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git .nvm; } &&
{ grep -q nvm.sh .bashrc || echo ". ~/.nvm/nvm.sh" >> .bashrc; } &&
. .nvm/nvm.sh && nvm install 22 && nvm alias default 22 && npm install -g pm2@6 && node --version && pm2 --version'
echo '@reboot deploy /bin/bash -c ". /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
mkdir -p /etc/vps-sites
for f in /root/.bashrc /home/deploy/.bashrc; do
  grep -q vps-sites "$f" || echo '[ -r /etc/vps-sites/current ] && . /etc/vps-sites/current' >> "$f"
done
cat > /usr/local/bin/check-code <<'EOF'
#!/bin/bash
# check-code FOLDER [NEW-COMMIT OLD-COMMIT] — reads the code and never runs it
set -eu
stop() { echo "STOP: $1"; exit 1; }
cd "$1"
new=$(git rev-parse "${2:-HEAD}^{commit}")
old=${3:+$(git rev-parse "$3^{commit}")}
scanner=.github/scripts/github-malware-guard.mjs
saved=$HOME/settings/scanner.mjs
trusted=3ad896b1fd8d610da980c23d746f6c2c2506fd6fe23ff73cb6f363169305ba1a
if [ ! -s "$saved" ] && git cat-file -e "$new:$scanner" 2>/dev/null; then
  git show "$new:$scanner" > "$saved.new"
  if ! echo "$trusted  $saved.new" | sha256sum --check --status; then
    rm "$saved.new"; stop 'the malware scanner in this code is not the one this guide trusts'
  fi
  mv "$saved.new" "$saved"
fi
if git cat-file -e "$new:backend/src/shared/prisma.ts" 2>/dev/null; then
  git cat-file -e "$new:$scanner" 2>/dev/null || stop 'the malware scanner was deleted from this code'
fi
if [ -s "$saved" ]; then
  result=$(node "$saved" scan "$new" $old) && [[ $result == *passed* ]] || stop 'the malware check failed. Do not run this code'
fi
bad='node(\.exe)? +(\./)?init( |"|&|;)|"runOn"\s*:\s*"folderOpen"|[ \t]{50,}\S.*(require\s*\(|child_process|eval\s*\(|global\.\w+\s*=|\\x[0-9a-f]{2})'
if git grep -nIlP "$bad" "$new" -- ':!*.md' ':!.github'; then stop 'these files look like malware. Do not run this code'; fi
echo 'OK — no known malware found'
EOF
chmod 755 /usr/local/bin/check-code
echo 'OK — Node.js and PM2 are ready'
)
```

---

## STEP 6 — Connect the Server to GitHub

**1. Create the key.** Invent a passphrase, type it twice and save it in your password manager. You type it each time you download code.

```bash
(
set -e
cd /home/deploy
sudo -Hu deploy bash -c '
mkdir -p -m 700 ~/.ssh
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C production-vps
grep -qs "^github.com ssh-ed25519" ~/.ssh/known_hosts || echo "github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl" >> ~/.ssh/known_hosts
echo; echo "Copy the next line into GitHub:"; cat ~/.ssh/id_ed25519.pub'
)
```

**2. Add it to GitHub.** Open [github.com/settings/keys](https://github.com/settings/keys), click **New SSH key**, paste the line that starts with `ssh-ed25519` and click **Add SSH key**.

**3. Test it:**

```bash
cd /home/deploy; sudo -Hu deploy ssh -T git@github.com
```

**Check:** it says **successfully authenticated**. "Does not provide shell access" is normal.

---

## STEP 7 — Install MongoDB

This installs MongoDB 8 with the replica set `rs0`, creates the database administrator and saves its password where only root can read it.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
if docker inspect mongo-rs >/dev/null 2>&1; then
  docker start mongo-rs >/dev/null
else
  [ -z "$(ss -Hltn 'sport = :27017')" ] || stop 'another MongoDB already uses port 27017'
  docker pull mongo:8.0
  docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -c '[ -s /data/configdb/rs.key ] || openssl rand -base64 512 > /data/configdb/rs.key; chmod 400 /data/configdb/rs.key; chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
  docker run -d --restart unless-stopped --name mongo-rs -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
fi
echo 'Waiting for MongoDB...'
for try in {1..40}; do
  [ "$(docker exec mongo-rs mongosh --quiet --norc --eval 'db.hello().isWritablePrimary' 2>/dev/null)" != true ] || break
  [ "$try" != 40 ] || stop 'MongoDB did not start. Run: docker logs --tail 30 mongo-rs'
  docker exec mongo-rs mongosh --quiet --norc --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})' >/dev/null 2>&1 || true
  sleep 3
done
for name in guide backup; do
  [ -s /root/mongo-$name.yml ] || (umask 077; echo "password: \"$(openssl rand -hex 20)\"" > /root/mongo-$name.yml)
done
export GUIDE_PW=$(cut -d'"' -f2 /root/mongo-guide.yml) BACKUP_PW=$(cut -d'"' -f2 /root/mongo-backup.yml) OLD_PW=
users() {
  docker exec -e GUIDE_PW -e BACKUP_PW -e OLD_PW mongo-rs mongosh admin --quiet --norc --eval '
const e=process.env, login=(u,p)=>{try{return db.auth(u,p).ok===1}catch(x){return false}};
if(!login("guideAdmin",e.GUIDE_PW)){
  if(e.OLD_PW && !login("siteAdmin",e.OLD_PW)) quit(3);
  try{db.createUser({user:"guideAdmin",pwd:e.GUIDE_PW,roles:["root"]})}catch(x){quit(2)}
  if(!login("guideAdmin",e.GUIDE_PW)) quit(3);
}
if(db.getUser("dailyBackup")) db.changeUserPassword("dailyBackup",e.BACKUP_PW);
else db.createUser({user:"dailyBackup",pwd:e.BACKUP_PW,roles:["backup"]});' >/dev/null
}
if ! users; then
  read -rsp 'MongoDB administrator (siteAdmin) password you saved earlier: ' OLD_PW; echo
  users || stop 'that password did not work'
fi
echo 'OK — MongoDB is ready'
)
```

It asks for a password **only** if you created `siteAdmin` yourself with an earlier version of this guide.

**Never delete** `/root/mongo-guide.yml`, `/root/mongo-backup.yml` or the Docker volumes `mongo-data` and `mongo-config`.

---

## STEP 8 — Turn On Daily Backups

The server saves the databases and uploaded files every day and keeps each copy for about a week.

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

These copies are on the same server. **Turn on snapshots or backups in your VPS provider's website as well.**

---

# ✅ INITIAL VPS SETUP COMPLETE

You never repeat Part 1 for another project.

---

# PART 2 — DEPLOY THE PROJECT

---

## STEP 9 — Point Your Domain to the Server

Open the **DNS settings** of your domain. This example uses `shop.example.com` for the website and `api.shop.example.com` for the API.

| Type | Name | Value |
|---|---|---|
| A | `shop` | Your server's IP address |
| A | `api.shop` | The same IP address |

- Website on the main domain, such as `example.com`? Use the names `@` and `api`.
- **Cloudflare:** set the records to **DNS only** (grey cloud).
- Delete any **AAAA** record with the same names.

---

## STEP 10 — Create the Project

As `root`. Answer three questions:

| Question | Example |
|---|---|
| Project name | `shop` |
| Website address | `shop.example.com` |
| API address | `api.shop.example.com` |

The box chooses free ports, creates the database `app_shop` with its own password and saves the server settings.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -u)" = 0 ] || stop 'type exit first, to go back to root'
[ -s /root/mongo-guide.yml ] || stop 'do Step 7 first'
read -rp 'Project name: ' APP
read -rp 'Website address: ' WEB
read -rp 'API address: ' API
host='^([a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+[a-z]{2,63}$'
[[ $APP =~ ^[a-z0-9][a-z0-9_-]{0,31}$ && $APP != current ]] || stop 'use only small letters and numbers in the project name'
[[ $WEB =~ $host && $API =~ $host && $WEB != "$API" ]] || stop 'check the two addresses. Use small letters and leave out https://'
site=/etc/vps-sites/$APP.env
[ ! -e "$site" ] && [ ! -e "/home/deploy/projects/$APP" ] || stop "$APP already exists. Choose another name"
! grep -rqsE "server_name[^;]* ($WEB|$API)[ ;]" /etc/nginx/conf.d /etc/nginx/sites-enabled || stop 'one of these addresses is already used on this server'
n=0
while grep -rqsE ":($((5000+n))|$((3000+n)));" /etc/nginx/conf.d || grep -qs "BACKEND_PORT=$((5000+n))$" /etc/vps-sites/*.env || [ -n "$(ss -Hltn "sport = :$((5000+n)) or sport = :$((3000+n))")" ]; do n=$((n+1)); done
export APP GUIDE_PW=$(cut -d'"' -f2 /root/mongo-guide.yml) APP_PW=$(openssl rand -hex 20)
docker exec -e APP -e GUIDE_PW -e APP_PW mongo-rs mongosh admin --quiet --norc --eval '
db.auth("guideAdmin",process.env.GUIDE_PW);
const d=db.getSiblingDB("app_"+process.env.APP), u="user_"+process.env.APP;
if (d.getUser(u)) d.changeUserPassword(u,process.env.APP_PW);
else d.createUser({user:u,pwd:process.env.APP_PW,roles:["readWrite"]});' >/dev/null
settings=/home/deploy/settings/$APP.env
install -m 600 -o deploy -g deploy /dev/null "$settings"
cat > "$settings" <<EOF
DATABASE_URL='mongodb://user_$APP:$APP_PW@127.0.0.1:27017/app_$APP?authSource=app_$APP&replicaSet=rs0&directConnection=true'
NODE_ENV=production
VPS_MODE=true
PORT=$((5000+n))
FRONTEND_BASE_URL=https://$WEB
RESET_PASS_LINK=https://$WEB/auth/reset-password
GOOGLE_CALLBACK_URL=https://$WEB/api/v1/auth/google/callback
FACEBOOK_CALLBACK_URL=https://$WEB/api/v1/auth/facebook/callback
VPS_UPLOAD_DIR=/home/deploy/uploads/$APP
VPS_UPLOAD_ORIGIN=https://$API
VPS_FILES_DIR=/home/deploy/uploads/$APP/private
EOF
printf '%s\n' "APP=$APP" "WEB=$WEB" "API=$API" "BACKEND_PORT=$((5000+n))" "FRONTEND_PORT=$((3000+n))" > "$site"
ln -sfn "$site" /etc/vps-sites/current
cat "$site"
echo 'OK — project created'
)
```

These settings are saved outside your code and win over the same names in `.env`.

---

## STEP 11 — Download the Code

**1. Switch to the app user.** Stay `deploy` until Step 14.

```bash
sudo -iu deploy
```

**2. Download.** On your GitHub repository page, copy the address from the browser or from **Code → SSH**.

- **One repository:** paste its link. The box finds the backend and the frontend in it.
- **Two repositories:** paste the backend link. The box then asks for the frontend link.

The folders can have any name. The box finds the backend by `express` and the frontend by `next` in `package.json`.

```bash
(
[ "$(id -un)" = deploy ] || { echo 'STOP: type this first: sudo -iu deploy'; exit 1; }
cat > ~/settings/get-code.sh <<'EOF'
# get-code.sh — downloads the project or its newest version. It never edits the code.
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
. /etc/vps-sites/current
base=~/projects/$APP; new=~/projects/.new-$APP; saved=~/settings/$APP
find_part() {
  git -C "$1" ls-files | grep -E '(^|/)package\.json$' | awk -F/ '{print NF, $0}' | sort -n | cut -d' ' -f2- | while read -r file; do
    kind=
    if grep -qE '"next" *:' "$1/$file"; then kind=frontend
    elif grep -qE '"express" *:' "$1/$file"; then kind=backend; fi
    if [ "$kind" = "$2" ]; then dirname "$1/$file"; break; fi
  done || true
}
look() {
  BACKEND=; FRONTEND=; repos=()
  if [ -d "$base/.git" ]; then repos=("$base")
  else for part in backend frontend; do [ ! -d "$base/$part/.git" ] || repos+=("$base/$part"); done; fi
  for repo in "${repos[@]}"; do
    [ -n "$BACKEND" ] || BACKEND=$(find_part "$repo" backend)
    [ -n "$FRONTEND" ] || FRONTEND=$(find_part "$repo" frontend)
  done
}
look
changed=
for repo in "${repos[@]}"; do
  git -C "$repo" fetch origin "$(git -C "$repo" branch --show-current)"
  list=$(git -C "$repo" status --porcelain | grep -vE '(\.env[^/]*|tsconfig\.json)"?$' || true)
  if ! git -C "$repo" merge-base --is-ancestor HEAD FETCH_HEAD; then
    list+=$'\n   This server has commits that GitHub does not have.\n   You did not make them here? Then someone rewrote the GitHub history. Answer n and check GitHub first.'
  fi
  if [ -n "$list" ]; then changed=1; echo "The code on this server is different from GitHub: $repo"; echo "$list"; fi
done
if [ -n "$changed" ]; then
  answer=
  while [[ $answer != [yn] ]]; do read -rp 'Put this changed copy aside and download a clean one? (y/n): ' answer; done
  [ "$answer" = y ] || stop 'nothing was done. Make your changes on your computer and push them'
  if [ -n "$BACKEND" ] && [ -s "$BACKEND/.env" ] && ! git -C "$BACKEND" ls-files --error-unmatch .env >/dev/null 2>&1; then cp -p "$BACKEND/.env" "$saved-old.env"; fi
  aside=~/projects/.changed-$APP-$(date +%Y%m%d-%H%M%S)
  mv "$base" "$aside"
  rm -f "$saved-backend.done" "$saved-frontend.done"
  echo "The changed copy is in $aside"
  look
fi
for repo in "${repos[@]}"; do
  if [ "$(git -C "$repo" rev-parse FETCH_HEAD)" != "$(git -C "$repo" rev-parse HEAD)" ]; then
    # Check exactly what changes on this server. A bad commit that was already cleaned on GitHub does not block the update.
    update=$(git -C "$repo" -c user.name=check -c user.email=check@localhost commit-tree 'FETCH_HEAD^{tree}' -p HEAD -m check)
    check-code "$repo" "$update" HEAD
  fi
done
for repo in "${repos[@]}"; do
  git -C "$repo" merge --ff-only FETCH_HEAD || stop 'the newest code could not be added. The reason is shown above'
done
look
while [ -z "$BACKEND" ] || [ -z "$FRONTEND" ]; do
  [ ! -d "$base/.git" ] || stop 'this repository has only one part. Its package.json files must use express (backend) and next (frontend)'
  if [ -z "$BACKEND$FRONTEND" ]; then question='GitHub link (two repositories? The backend link): '
  elif [ -z "$FRONTEND" ]; then question='Frontend GitHub link: '
  else question='Backend GitHub link: '; fi
  read -rp "$question" link
  repo=$(printf %s "$link" | sed -E 's#^(git clone +)?(git@github\.com:|https://github\.com/)?##; s#[ /]*$##; s#\.git$##')
  [[ $repo =~ ^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$ ]] || stop 'that is not a GitHub repository link'
  rm -rf "$new"
  git clone "git@github.com:$repo.git" "$new"
  check-code "$new"
  b=$(find_part "$new" backend); f=$(find_part "$new" frontend)
  if [ -n "$b" ] && [ -n "$f" ]; then
    [ ! -e "$base" ] || stop 'this repository has both parts, but one part is already here. Paste the link of the missing part'
    mv "$new" "$base"
  elif [ -n "$b" ] && [ -z "$BACKEND" ]; then mkdir -p "$base"; mv "$new" "$base/backend"
  elif [ -n "$f" ] && [ -z "$FRONTEND" ]; then mkdir -p "$base"; mv "$new" "$base/frontend"
  elif [ -n "$b$f" ]; then stop 'you already have this part. Paste the link of the other part'
  else stop 'no Express backend or Next.js frontend found in this repository'; fi
  look
done
if [ -s "$saved-old.env" ] && [ ! -e "$BACKEND/.env" ]; then mv "$saved-old.env" "$BACKEND/.env"; fi
printf 'BACKEND=%q\nFRONTEND=%q\n' "$BACKEND" "$FRONTEND" > "$saved.dirs"
echo
if [ -d "$base/.git" ]; then echo 'ONE repository'; else echo 'TWO repositories'; fi
echo "Backend:  $BACKEND"
echo "Frontend: $FRONTEND"
if [ -n "$changed" ]; then echo 'This clean copy is not built yet. The website can be down until Step 14 is done again'; fi
echo 'OK — the newest code is here'
EOF
bash ~/settings/get-code.sh
)
```

**Check:** the last lines show your backend and frontend folders.

- **Pushed a fix to GitHub?** Paste this box again. It gets the newest code.
- **It says the code on this server is different from GitHub?** Someone or something edited files here. Answer `y`. Your old copy is kept, and you get a clean one. Then do Step 12 to Step 14 again.

---

## STEP 12 — Check the `.env` Files

**Backend.** The box checks whether `.env` came from GitHub.

- **It did:** the box uses it. You do nothing.
- **It did not:** a file opens. The secret keys are already in it, and the cursor is on the empty line below them. **Paste your keys there**, then press **Ctrl + O**, **Enter**, **Ctrl + X**.

What to paste: everything from `backend/.env` on your computer, or only the keys you use. Nothing needs to be deleted first:

- The same name appears twice? The **lower** one counts, so your pasted value wins.
- Lines without a value are removed when you save.
- `localhost` addresses and the old `DATABASE_URL` do no harm. The server uses its own values.
- Photo and email keys can wait. Step 13 asks for them.

**Frontend.** You do nothing. The box saves your live addresses in the settings folder, and the build uses them instead of the ones in `.env`.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
[ -s ~/settings/$APP.dirs ] || stop 'do Step 11 first'
. ~/settings/$APP.dirs
umask 077
cd "$BACKEND"
if git ls-files --error-unmatch .env >/dev/null 2>&1; then
  echo 'The backend .env came from GitHub. Using it.'
  fix='Add it on your computer, push, then paste Step 11 and Step 12 again'
else
  fix='Paste this box again and add it'
  tidy() { sed -i -E "/^[A-Za-z0-9_]+ *= *(\"\"|'')? *\r?$/d" .env; }
  [ -s .env ] || cat > .env <<EOF
# Already done. Do not change these.
JWT_SECRET="$(openssl rand -hex 32)"
EXPIRES_IN="60d"
REFRESH_TOKEN_SECRET="$(openssl rand -hex 32)"
REFRESH_TOKEN_EXPIRES_IN="120d"
RESET_PASS_TOKEN="$(openssl rand -hex 32)"
RESET_PASS_TOKEN_EXPIRES_IN="10m"
BCRYPT_SALT_ROUNDS=12

# Paste your keys below this line
EOF
  tidy
  [ -z "$(tail -c 1 .env)" ] || echo >> .env
  [ -z "$(tail -n 1 .env)" ] || echo >> .env
  nano "+$(wc -l < .env)" .env
  tidy
fi
for key in JWT_SECRET REFRESH_TOKEN_SECRET RESET_PASS_TOKEN EXPIRES_IN BCRYPT_SALT_ROUNDS; do
  grep -qE "^$key *= *[\"']?[^\"' ]" .env || stop "$key is missing in the backend .env. $fix"
done
[ -s ~/settings/$APP-frontend.env ] || cat > ~/settings/$APP-frontend.env <<EOF
NEXT_PUBLIC_ENV=production
NEXT_PUBLIC_PORT=$BACKEND_PORT
NEXT_PUBLIC_BASE_URL=https://$WEB/api/v1
NEXT_PUBLIC_DEV_BASE_URL=https://$WEB/api/v1
NEXT_PUBLIC_WS_URL=wss://$WEB/ws
EOF
echo 'OK — the backend and frontend settings are ready'
)
```

---

<a id="services"></a>

## STEP 13 — Choose Photo Storage and Email

The box asks two questions. Type the number.

| Photos | Good to know |
|---|---|
| **1** This VPS | Free, no account needed. Included in the daily backup |
| **2** Cloudinary | Needs a Cloudinary account |
| **3** DigitalOcean Spaces | Needs a Space and its keys |

| Email | Good to know |
|---|---|
| **1** Brevo | Works on every VPS. Best for real users |
| **2** Gmail app password | Quick to set up. About 500 emails a day. Some VPS providers, such as DigitalOcean, block its port |

**Get these ready first:**

- **Brevo:** in Brevo, verify your sender address under **Senders**. Under **Security → Authorized IPs**, add your server's IP address or turn the restriction off.
- **Gmail:** turn on 2-Step Verification in your Google account, then create a password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). Your normal Gmail password does not work.

If the keys are already in `.env`, the box asks whether to use them. If not, it asks you to paste them. Secret keys stay invisible.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
[ -s ~/settings/$APP-frontend.env ] || stop 'do Step 12 first'
. ~/settings/$APP.dirs
cd "$BACKEND"
umask 077
settings=~/settings/$APP.env; draft=$settings.new
cp "$settings" "$draft"
cat > ~/settings/check-services.cjs <<'EOF'
// check-services.cjs — signs in to the chosen services. It sends and uploads nothing.
const use = (name) => require(require.resolve(name, { paths: [process.cwd()] }));
use('dotenv').config();
const e = process.env;
const stop = (text, error) => {
  console.log('Reason: ' + (error.response || error.message || error.error?.message || error.name));
  console.log('STOP: ' + text);
  process.exit(1);
};
setTimeout(() => stop('no answer from the photo or email service', { message: 'timeout' }), 45000).unref();
(async () => {
  if (e.UPLOAD_PROVIDER === 'cloudinary') {
    const { v2 } = use('cloudinary');
    v2.config({ cloud_name: e.CLOUDINARY_CLOUD_NAME, api_key: e.CLOUDINARY_API_KEY, api_secret: e.CLOUDINARY_API_SECRET });
    await v2.api.ping().catch((error) => stop('Cloudinary did not accept these keys', error));
  }
  if (e.UPLOAD_PROVIDER === 'digitalocean') {
    const { S3Client, HeadBucketCommand } = use('@aws-sdk/client-s3');
    const client = new S3Client({
      region: 'us-east-1', endpoint: e.DO_SPACE_ENDPOINT,
      credentials: { accessKeyId: e.DO_SPACE_ACCESS_KEY, secretAccessKey: e.DO_SPACE_SECRET_KEY },
    });
    await client.send(new HeadBucketCommand({ Bucket: e.DO_SPACE_BUCKET })).catch((error) => stop(
      error.$metadata?.httpStatusCode === 404
        ? 'this Space does not exist. Check DO_SPACE_BUCKET, and the region in DO_SPACE_ENDPOINT'
        : 'DigitalOcean did not accept these keys', error));
  }
  console.log('Photo storage works: ' + e.UPLOAD_PROVIDER);
  const gmail = e.MAIL_PROVIDER === 'gmail';
  await use('nodemailer').createTransport({
    host: gmail ? 'smtp.gmail.com' : 'smtp-relay.brevo.com', port: gmail ? 587 : 2525, connectionTimeout: 15000,
    auth: gmail ? { user: e.EMAIL, pass: e.APP_PASS.replace(/\s/g, '') } : { user: e.BREVO_SMTP_USER, pass: e.BREVO_SMTP_PASS },
  }).verify().catch((error) => stop(
    error.code === 'EAUTH'
      ? (gmail ? 'Gmail did not accept EMAIL and APP_PASS. Use an app password' : 'Brevo did not accept the login. Check the SMTP key and the authorized IPs')
      : (gmail ? 'your VPS provider blocks Gmail (port 587). Choose Brevo' : 'Brevo cannot be reached on port 2525'), error));
  console.log('Email login works: ' + e.MAIL_PROVIDER);
  process.exit(0);
})();
EOF
pick() { while :; do read -rp "$1" answer; [[ ! $answer =~ ^[$2]$ ]] || return 0; done; }
have() { grep -hE "^$1 *= *[\"']?[^\"' ]" "$draft" .env | grep -qvE "= *[\"']?your[_-]"; }
save() { sed -i "/^$1=/d" "$draft"; printf '%s=%q\n' "$1" "$2" >> "$draft"; }
keys() {
  local name=$1 key value again=y; shift
  for key in "$@"; do if have "$key"; then again=n; fi; done
  if [ $again = n ]; then pick "Use the $name keys you already have? (y/n): " yn; [ "$answer" = y ] || again=y; fi
  for key in "$@"; do
    if [ $again = n ] && have "$key"; then continue; fi
    value=
    while [ -z "$value" ]; do
      case $key in
        EMAIL) read -rp 'EMAIL (your email address; it also gets the support messages): ' value;;
        MAIL_FROM) read -rp 'MAIL_FROM (your sender address, verified in Brevo): ' value;;
        *PASS|*SECRET*|*_KEY) read -rsp "$key (invisible): " value; echo;;
        *) read -rp "$key: " value;;
      esac
    done
    save "$key" "$value"
  done
}
supports() { grep -rqsF "$2" src || stop "this project's code cannot use $1 yet. Nothing was changed. See \"The Code Cannot Use My Choice\" in Part 7"; }
echo 'Where should photos be saved?  1 = this VPS  2 = Cloudinary  3 = DigitalOcean Spaces'
pick 'Type 1, 2 or 3: ' 123
case $answer in
  1) supports 'VPS storage' UPLOAD_PROVIDER; photos=vps;;
  2) supports Cloudinary CLOUDINARY_CLOUD_NAME; photos=cloudinary
     keys Cloudinary CLOUDINARY_CLOUD_NAME CLOUDINARY_API_KEY CLOUDINARY_API_SECRET;;
  3) supports 'DigitalOcean Spaces' 'digitalocean:'; photos=digitalocean
     keys DigitalOcean DO_SPACE_ENDPOINT DO_SPACE_BUCKET DO_SPACE_ACCESS_KEY DO_SPACE_SECRET_KEY;;
esac
echo 'Who sends the email?  1 = Brevo  2 = Gmail app password'
pick 'Type 1 or 2: ' 12
case $answer in
  1) supports Brevo smtp-relay.brevo.com; mail=brevo
     keys Brevo BREVO_SMTP_USER BREVO_SMTP_PASS MAIL_FROM
     have EMAIL || keys 'support inbox' EMAIL
     grep -rqsF MAIL_FROM src/config || echo 'NOTE: this older code ignores MAIL_FROM. Its sender address is written in src/shared/emailSender.ts';;
  2) supports Gmail smtp.gmail.com; mail=gmail
     keys Gmail EMAIL APP_PASS;;
esac
save UPLOAD_PROVIDER $photos
save MAIL_PROVIDER $mail
mkdir -p -m 700 ~/uploads/$APP
if [ -d node_modules/nodemailer ]; then
  (set -a; . "$draft"; set +a; node ~/settings/check-services.cjs) || { rm "$draft"; echo 'Nothing was changed. Paste this box again'; exit 1; }
fi
mv "$draft" "$settings"
if pm2 describe "$APP-backend" >/dev/null 2>&1; then
  (set -a; . "$settings"; set +a; pm2 restart "$APP-backend" --update-env >/dev/null)
  pm2 save >/dev/null
fi
echo "OK — photos: $photos, email: $mail"
)
```

Step 14 signs in to these services before it starts the website, so a wrong key shows up there and not when a user signs up.

---

## STEP 14 — Build and Start the Website

This builds the backend, creates the database tables, starts it and tests it. Then it does the same for the frontend. It takes several minutes.

```bash
(
[ "$(id -un)" = deploy ] || { echo 'STOP: type this first: sudo -iu deploy'; exit 1; }
cat > ~/settings/build.sh <<'EOF'
# build.sh — builds and starts the parts that changed: first the backend, then the frontend
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
. /etc/vps-sites/current
settings=~/settings/$APP
[ -s "$settings.dirs" ] || stop 'do Step 11 first'
[ -s "$settings-frontend.env" ] || stop 'do Step 12 first'
grep -q '^MAIL_PROVIDER=' "$settings.env" || stop 'do Step 13 first'
. "$settings.dirs"
ready() {
  [ "$(git -C "$2" rev-parse HEAD:./)" = "$(cat "$settings-$1.done" 2>/dev/null)" ] && pm2 describe "$APP-$1" 2>/dev/null | grep -q online
}
test_app() {
  echo 'Testing...'
  for try in {1..30}; do
    case $(curl -s -m 5 -o /dev/null -w '%{http_code}' "http://127.0.0.1:$2/" || true) in
      2*|3*|4*) pm2 save >/dev/null; return 0;;
    esac
    sleep 2
  done
  pm2 logs "$APP-$1" --lines 25 --nostream
  stop "the $1 does not answer. Read the error above"
}
lockfile() { [ -f package-lock.json ] || stop "package-lock.json is missing in the $1. Run npm install on your computer and push it"; }
if ready backend "$BACKEND"; then echo 'Backend: already up to date'; else
  echo '===== BACKEND ====='
  (
  cd "$BACKEND"
  lockfile backend
  set -a; . "$settings.env"; set +a
  npm ci --include=dev
  node ~/settings/check-services.cjs || stop 'fix this with Step 13, then paste this box again'
  npx prisma generate
  npx prisma db push
  npm run build
  pm2 delete "$APP-backend" >/dev/null 2>&1 || true
  pm2 start npm --name "$APP-backend" -- start
  )
  test_app backend "$BACKEND_PORT"
  git -C "$BACKEND" rev-parse HEAD:./ > "$settings-backend.done"
  echo 'Backend: running'
fi
if ready frontend "$FRONTEND"; then echo 'Frontend: already up to date'; else
  echo '===== FRONTEND ====='
  (
  cd "$FRONTEND"
  lockfile frontend
  set -a; . "$settings-frontend.env"; set +a
  npm ci --include=dev
  npm run build
  pm2 delete "$APP-frontend" >/dev/null 2>&1 || true
  if [ -f .next/standalone/server.js ]; then
    [ ! -d public ] || cp -r public .next/standalone/
    cp -r .next/static .next/standalone/.next/
    PORT=$FRONTEND_PORT HOSTNAME=127.0.0.1 NODE_ENV=production pm2 start .next/standalone/server.js --name "$APP-frontend"
  else
    NODE_ENV=production pm2 start node_modules/next/dist/bin/next --name "$APP-frontend" -- start -H 127.0.0.1 -p "$FRONTEND_PORT"
  fi
  )
  test_app frontend "$FRONTEND_PORT"
  git -C "$FRONTEND" rev-parse HEAD:./ > "$settings-frontend.done"
  echo 'Frontend: running'
fi
echo 'OK — the backend and frontend are running'
EOF
bash ~/settings/build.sh
)
```

- **It stopped?** Fix the one thing it names and paste the box again. It continues with the part that is not ready.
- npm may show warnings about vulnerabilities. Ignore them here, and **do not** run `npm audit fix --force`. It can break the app.

Go back to root:

```bash
exit
```

---

# PART 3 — PUT IT ONLINE

Do this part as `root`.

---

## STEP 15 — Connect the Domain and Turn On HTTPS

This checks your DNS, sets up Nginx, gets a free Let's Encrypt certificate and tests both addresses. By running it, you accept the [Let's Encrypt terms](https://letsencrypt.org/repository/).

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -u)" = 0 ] || stop 'type exit first, to go back to root'
. /etc/vps-sites/current
ip=$(curl -4 -s https://checkip.amazonaws.com)
for name in "$WEB" "$API"; do
  got=$(dig +short A "$name" @1.1.1.1 | tail -1)
  [ -n "$got" ] || stop "$name has no A record yet. Check Step 9, wait 10 minutes and try again"
  [ "$got" = "$ip" ] || hostname -I | grep -qwF "$got" || stop "$name points to $got, but this server is $ip. Check Step 9 (Cloudflare: grey cloud)"
  [ -z "$(dig +short AAAA "$name" @1.1.1.1)" ] || stop "delete the AAAA record of $name"
done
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
nginx -t
systemctl reload nginx
certbot --nginx --non-interactive --agree-tos --register-unsafely-without-email --redirect --keep-until-expiring --cert-name "$WEB" -d "$WEB" -d "$API" || stop 'no certificate. Check that ports 80 and 443 are open at your provider'
sleep 2
web=$(curl -s -m 20 -o /dev/null -w '%{http_code}' "https://$WEB/" || true)
api=$(curl -s -m 20 -o /dev/null -w '%{http_code}' "https://$API/" || true)
echo "Website: $web  API: $api"
case $web in 2*|3*) ;; *) stop 'the website does not open. See Part 7';; esac
case $api in 2*|3*|4*) ;; *) stop 'the API does not answer. See Part 7';; esac
echo "OK — open https://$WEB in your browser"
)
```

HTTPS renews itself from now on.

---

## STEP 16 — Try the Website and Become Admin

- [ ] Open your website. The home page appears.
- [ ] Sign up with your own email. The code arrives. Check the spam folder too.
- [ ] Sign out and sign in again.
- [ ] Upload a profile photo.
- [ ] Open **Dashboard → Profile → My Files**. Upload a file and download it again.

**Make yourself admin.** After you sign up and enter the emailed code, run this as `root` and type your email:

```bash
(
. /etc/vps-sites/current
read -rp 'Your email: ' EMAIL
export APP EMAIL ADMIN_PW=$(cut -d'"' -f2 /root/mongo-guide.yml)
docker exec -e APP -e EMAIL -e ADMIN_PW mongo-rs mongosh admin --quiet --norc --eval '
db.auth("guideAdmin",process.env.ADMIN_PW);
const r=db.getSiblingDB("app_"+process.env.APP).users.updateOne({email:process.env.EMAIL,emailVerified:true},{$set:{role:"ADMIN",isApproved:true}});
print(r.matchedCount ? "OK — sign out and sign in again" : "STOP: no verified account uses that email");'
)
```

---

## STEP 17 — Test a Restart

```bash
reboot
```

**Wait two minutes**, connect again and paste:

```bash
(
. /etc/vps-sites/current
problems=
bad() { problems+="STOP: $1"$'\n'; }
sudo -iu deploy bash -ic 'pm2 list'
for address in "$WEB" "$API"; do
  code=$(curl -s -m 20 -o /dev/null -w '%{http_code}' "https://$address/")
  echo "$address: $code"
  case $code in 2*|3*|4*) ;; *) bad "$address does not open. See Part 7";; esac
done
certbot renew --dry-run || bad 'HTTPS renewal does not work. Check ports 80 and 443 at your provider'
/etc/cron.daily/mongo-backup || bad 'the database backup failed'
/etc/cron.daily/vps-uploads || bad 'the file backup failed'
ls -lh /var/backups/mongo /var/backups/vps-uploads
echo; echo "${problems:-OK — everything survived the restart}"
)
```

**Check:** both apps are **online** and the website shows `200`.

---

# 🎉 DEPLOYMENT COMPLETE

You can close Termius. The website keeps running.

---

# PART 4 — UPDATE THE WEBSITE

Use this after **every** push to GitHub. It works for one repository and for two, and rebuilds only the part that changed.

**1. As `root`,** save a backup and choose the project:

```bash
(
set -euo pipefail
[ "$(id -u)" = 0 ] || { echo 'STOP: type exit first, to go back to root'; exit 1; }
read -rp 'Project name: ' name
[ -f "/etc/vps-sites/$name.env" ] || { echo 'STOP: unknown project'; exit 1; }
ln -sfn "/etc/vps-sites/$name.env" /etc/vps-sites/current
/etc/cron.daily/mongo-backup
echo "OK — backup saved. Working on $name"
)
```

**2. Switch to the app user:**

```bash
sudo -iu deploy
```

**3. Update.** Type your GitHub passphrase when asked:

```bash
bash ~/settings/get-code.sh && bash ~/settings/build.sh
```

**Check:** it ends with `OK — the backend and frontend are running`.

**4. Go back to root:**

```bash
exit
```

- The website can show errors for a few minutes while it builds.
- **`.env` is on GitHub?** Change it on your computer and push. This update uses the new values. Keys you typed in Step 13 are the exception: they stay in the settings file until you change them with Step 13.
- **Build failed?** Fix the code on your computer, push it and paste box 3 again.
- **The new version is broken?** Undo it on your computer with `git revert`, push it and update again.
- **Asked about data loss by Prisma?** Answer `n` and ask a developer first.

---

# PART 5 — DEPLOY ANOTHER PROJECT

Repeat **Steps 9 to 17** with a new project name and new addresses. Never repeat Part 1.

| | Project 1 | Project 2 |
|---|---|---|
| Project name | `shop` | `food` |
| Website | `shop.example.com` | `food.example.com` |
| API | `api.shop.example.com` | `api.food.example.com` |
| Ports (automatic) | 3000 / 5000 | 3001 / 5001 |
| Database (automatic) | `app_shop` | `app_food` |

- One project can be one repository and the other two repositories.
- Each project has its own choice of photo storage and email.
- Plan about 1 GB RAM per project.
- Host only projects you trust together. They run as the same user and can read each other's files.

---

# PART 6 — CHANGE SETTINGS

First choose the project with box 1 of [Part 4](#part-4--update-the-website), then run `sudo -iu deploy`.

## Change Photo Storage or Email

Paste the [Step 13](#services) box again and give new answers. It tests the new keys, saves them and restarts the backend. If a key is wrong, nothing changes. Old photos keep working.

**Only a key changed?** Paste the same box, choose the same provider and answer `n` to "Use the keys you already have?".

## Change Another Backend Key

For example Stripe or Google.

- **`.env` is on GitHub:** change it on your computer, push and use Part 4.
- **`.env` is not on GitHub:** edit it on the server, then restart:

```bash
(. /etc/vps-sites/current; . ~/settings/$APP.dirs; nano "$BACKEND/.env"; set -a; . ~/settings/$APP.env; pm2 restart "$APP-backend" --update-env)
```

## Change a Frontend Value

The file opens. Add or change a line, then save and close. The box rebuilds the frontend.

```bash
(. /etc/vps-sites/current; nano ~/settings/$APP-frontend.env; rm -f ~/settings/$APP-frontend.done; bash ~/settings/build.sh)
```

---

# PART 7 — TROUBLESHOOTING

Run `sudo -iu deploy` first, then:

| I want to… | Type |
|---|---|
| See if the apps are running | `pm2 list` |
| Read backend errors | `pm2 logs "$APP-backend" --lines 40 --nostream` |
| Read frontend errors | `pm2 logs "$APP-frontend" --lines 40 --nostream` |
| Restart the backend | `pm2 restart "$APP-backend"` |
| Restart the frontend | `pm2 restart "$APP-frontend"` |
| See which storage and email are used | `grep PROVIDER ~/settings/$APP.env` |
| Go back to root | `exit` |

Logs can contain private data, so do not post them publicly.

| Problem | What to do |
|---|---|
| I lost the connection | Connect again and paste the same box. For Steps 11 to 14, first run `sudo -iu deploy`. |
| The prompt shows only `>` | The paste was cut off. Press **Ctrl + C** and paste the whole box again. |
| It works on the wrong project | Choose the project with box 1 of Part 4. |
| I typed a wrong address in Step 10 | Before Step 11: run `rm /etc/vps-sites/shop.env` as root, with your project name, and repeat Step 10. |
| `Could not get lock` | Ubuntu is updating itself. Wait five minutes and paste the box again. |
| `Permission denied (publickey)` | Repeat Step 6. The GitHub account must be able to open the repository. |
| `No such file or directory` for `get-code.sh` or `build.sh` | This server was set up with an earlier guide. Do Steps 11 to 14 once for this project. |
| `The code on this server is different from GitHub` | Files were edited on the server. Answer `y` to get a clean copy. The website can be down until you paste the Step 14 box. |
| `the malware check failed` | The new code was **not** used, and the website keeps running the old version. Clean GitHub from your computer first (tell your coding agent `git pull`, then `commit and push`), then paste the box again. |
| `the malware scanner … is not the one this guide trusts` | Someone changed the scanner. If it was you, put its new SHA-256 in the `trusted=` line of Step 5 and run Step 5 again. If not, treat it as malware. |
| `This server has commits that GitHub does not have` | Someone force-pushed to GitHub, or committed on the server. Answer `n` and check the newest commits on GitHub. If they are yours and clean, paste the box again and answer `y`. |
| The build stopped with **Killed** | The server ran out of memory. Choose a bigger plan and paste the box again. |
| The website shows **502** | An app is not running. Read its errors, then restart it. |
| `needs these values in .env` in the backend errors | A key is empty. Paste the Step 13 box again. |
| `Gmail did not accept` | Use the 16-letter app password, not your normal password. `EMAIL` must be the same Gmail account. |
| `your VPS provider blocks Gmail` | Choose Brevo in Step 13. It uses another port. |
| Emails do not arrive (Brevo) | Check spam, then Brevo's **Transactional → Logs**, your sender address and the authorized IPs. |
| Emails do not arrive (Gmail) | Check spam and the **Sent** folder of that Gmail account. |
| `this Space does not exist` | Check the bucket name and region in DigitalOcean, then paste Step 13 again and answer `n` to type new keys. |
| Photo uploads fail | Use a JPEG, PNG or WebP photo up to 5 MB. |
| File uploads fail | One file can be up to 500 MB. Each user gets 2 GB and 100 files. Run `df -h /` to see free disk space. |
| The database is down | As root, run `docker start mongo-rs`, then `docker logs --tail 30 mongo-rs`. |

**Never delete the database, its Docker volumes or its password files to fix an error.** Take a snapshot at your provider and ask for help instead.

<a id="older-code"></a>

## The Code Cannot Use My Choice

Step 13 stops with `this project's code cannot use … yet` when the project was made from an **older** copy of this code base. The box changes nothing. You have two ways:

1. **Quick:** paste Step 13 again and choose a provider the project already supports.
2. **Add the support, on your computer, never on the server.** Open the project in your code editor, give your coding agent this text with the correct path, then test and push. On the server, paste the Step 11 box again and continue with Step 13.

```text
Add photo storage and email provider selection to this project. Copy how my starter does it, from the folder <path to Fullstack-code-base>/backend:
- src/config/index.ts: chooseProvider, uploads, emailSender, vpsMode
- src/helpars/fileUploader.ts: uploadImage, uploadSingle, receivePrivateFile
- src/shared/emailSender.ts
- src/app/middlewares/globalErrorHandler.ts: the MulterError part
- src/app.ts: the /uploads/:filename route
- src/server.ts and src/shared/prisma.ts: vpsMode
- package.json: sharp and busboy, then run npm install so package-lock.json is updated
- tests/providers.test.cjs and tests/vps.test.cjs
Every place that uploads a photo must call fileUploader.uploadImage. Keep all other behavior. Do not edit .env. Run the type check and both tests.
```

---

# PART 8 — RESTORE A BACKUP

⚠️ Restoring **replaces** current data with older data. Use it only when data is lost or damaged. Run these boxes as `root`.

## Restore the Database

The box shows your backups, asks which one to use and saves a fresh copy first.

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
docker exec -i -u root mongo-rs mongorestore --config=/dev/stdin --username=guideAdmin --authenticationDatabase=admin --archive=/tmp/restore.gz --gzip --drop --nsInclude="app_$app.*" < /root/mongo-guide.yml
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

# PART 9 — COPY AN EXISTING DATABASE

The guide creates an **empty** database. Use this part only if the project already has users in another MongoDB, such as Atlas.

⚠️ This **replaces** everything in the project's new database. Stop the old website first, so no new data is lost. The old database is only read.

- In Atlas, open **Network Access** and allow your server's IP address.
- Finish Step 14, then run this as `root`. Press **Enter** at the second question to use the `DATABASE_URL` from the backend `.env`.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -u)" = 0 ] || stop 'type exit first, to go back to root'
read -rp 'Project name: ' app
[ -f "/etc/vps-sites/$app.env" ] || stop 'unknown project'
read -rsp 'Old DATABASE_URL (Enter = use the backend .env): ' url; echo
[ -n "$url" ] || url=$(sudo -Hu deploy bash -c '. ~/settings/$1.dirs; cat "$BACKEND/.env"' _ "$app" | sed -n 's/^DATABASE_URL *= *//p' | tail -1 | tr -d "\"'\r")
[[ $url =~ ^mongodb(\+srv)?://[^/]+/([A-Za-z0-9_-]+)(\?.*)?$ ]] || stop 'the address must contain the database name, like ...mongodb.net/mydb?...'
from=${BASH_REMATCH[2]}
read -rp "Replace all data of $app with the old database $from? Type $app to continue: " answer
[ "$answer" = "$app" ] || stop 'cancelled. Nothing changed'
/etc/cron.daily/mongo-backup
printf 'uri: "%s"\n' "$url" | docker exec -i mongo-rs mongodump --config=/dev/stdin --archive=/tmp/old.gz --gzip
docker exec -i mongo-rs mongorestore --config=/dev/stdin --username=guideAdmin --authenticationDatabase=admin --archive=/tmp/old.gz --gzip --drop --nsInclude="$from.*" --nsFrom="$from.*" --nsTo="app_$app.*" < /root/mongo-guide.yml
docker exec mongo-rs rm /tmp/old.gz
echo 'OK — database copied. Test sign-in and old records'
)
```

Photos on Cloudinary keep working. Files stored on the old server are not copied.

---

# IMPORTANT RULES

1. Paste boxes as the user the step names: `root` or `deploy`.
2. Stop when a box says `STOP`.
3. Never open MongoDB port 27017 to the internet.
4. Never delete the Docker volumes `mongo-data` and `mongo-config`.
5. Never change code on the server. Change it on your computer, push it and use Part 4.
6. `.env` on GitHub holds real passwords. Keep that repository **private**.
7. Never use `pm2 restart all` to update one project.
8. Keep a copy of your backups outside the VPS.
9. A single-node replica set has no automatic failover.

---

# QUICK REFERENCE

| What you want to do | Follow |
|---|---|
| Set up a new VPS | Part 1 |
| Deploy a project | Steps 9–17 |
| Update a project | Part 4 |
| Deploy another project | Part 5 |
| Change keys, storage or email | Part 6 |
| Fix a problem | Part 7 |
| Restore a backup | Part 8 |
| Move an old database here | Part 9 |

---

# END OF GUIDE
