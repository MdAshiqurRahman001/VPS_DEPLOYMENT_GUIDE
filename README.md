# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server | Node.js | Express.js | Prisma | Self-Hosted MongoDB | Replica Set | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Task | Section |
|---|---|
| Set up a fresh VPS | Part 1 (Steps 1–8) |
| Deploy the backend | Part 2 (Steps 9–14) |
| Deploy the frontend | Part 3 (Steps 15–17) |
| Put the website online | Part 4 (Steps 18–21) |
| Update the website after a GitHub push | Part 5 |
| Deploy another project | Part 6 |
| Change settings, storage or email | Part 7 |
| Troubleshooting | Part 8 |
| Restore a backup | Part 9 |
| Copy an existing database | Part 10 |

**New website? Follow Steps 1 to 21 in order.** The other parts are for later.

---

# What the Commands Do for You

You use **the same commands for every project**. They look at your code and choose the right way.

| The command checks | If yes | If no |
|---|---|---|
| Are `backend/` and `frontend/` in **one repository**? | Clones it once | Clones the backend, then asks for the frontend link |
| Did `.env` come **from GitHub**? | Uses that `.env` | Opens a ready-made `.env` for you to fill in |
| Do you use **Cloudinary**? | Saves photos there | Saves photos on your VPS |
| Do you use **Brevo**? | Sends email with it | Sends email from your VPS |

They also create the database, passwords, ports, website addresses and backups.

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
- **Disconnected?** Connect again and paste the same box again. For Steps 11 to 17, first run `sudo -iu deploy`.
- **When a file opens (nano):** paste or edit, then press **Ctrl + O**, **Enter**, **Ctrl + X**.

---

# PART 1 — INITIAL VPS SETUP

Do this part **once per server**, as `root`.

**Server already set up with an earlier version of this guide?** Run only Steps 3, 5, 7 and 8. They keep what you have and add what is missing. Then go to Part 2.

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

# PART 2 — BACKEND DEPLOYMENT

---

## STEP 9 — Point Your Domain to the Server

Open the **DNS settings** of your domain. This example uses `shop.example.com` for the website and `api.shop.example.com` for the API.

| Type | Name | Value | When |
|---|---|---|---|
| A | `shop` | Your server's IP address | Always |
| A | `api.shop` | The same IP address | Always |
| A | `mail.shop` | The same IP address | Only if you do **not** use Brevo |

- Website on the main domain, such as `example.com`? Use the names `@`, `api` and `mail`.
- **Cloudflare:** set the records to **DNS only** (grey cloud).
- Delete any **AAAA** record with the same names.

**Not using Brevo?** Do these two things now, because they can take time:

1. In your VPS provider's website, set **reverse DNS (PTR)** of your IP address to `mail.shop.example.com` (`mail.` + your website address).
2. Ask your provider to **open outgoing port 25**. Many providers block it. If they refuse, use Brevo.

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

These server settings always win over the same names in `.env`. So your `.env` can keep its development values, such as the old `DATABASE_URL`.

---

## STEP 11 — Clone the Code

**1. Switch to the app user.** Stay `deploy` until Step 17.

```bash
sudo -iu deploy
```

**2. Download the code.** On your GitHub repository page, copy the address from the browser or from **Code → SSH**. Separate repositories? Use the **backend** link here.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
base=~/projects/$APP; new=~/projects/.new-$APP
[ ! -e "$base" ] || { echo 'OK — the code is already here'; exit 0; }
read -rp 'GitHub link: ' link
repo=$(printf %s "$link" | sed -E 's#^(git clone +)?(git@github\.com:|https://github\.com/)?##; s#[ /]*$##; s#\.git$##')
[[ $repo =~ ^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$ ]] || stop 'that is not a GitHub repository link'
rm -rf "$new"
git clone "git@github.com:$repo.git" "$new"
check-code "$new"
if [ -f "$new/backend/package.json" ] && [ -f "$new/frontend/package.json" ]; then
  mv "$new" "$base"
  echo 'OK — ONE repository: backend and frontend are both downloaded'
elif [ -f "$new/package.json" ] && ! grep -q '"next"' "$new/package.json"; then
  mkdir "$base"; mv "$new" "$base/backend"
  echo 'OK — SEPARATE repositories: backend downloaded. The frontend follows in Step 15'
else
  stop 'no backend found in this repository. Paste the backend link'
fi
)
```

---

## STEP 12 — Check the Backend `.env`

The box checks whether `.env` came from GitHub.

- **It did:** the box uses it. You do nothing.
- **It did not:** answer `y` to paste your own `.env`, or `n` to get a ready-made one with the same names as this code base. Fill in the services you use, then save. The secret keys are already created.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
cd ~/projects/$APP/backend
umask 077
if git ls-files --error-unmatch .env >/dev/null 2>&1; then
  echo '.env came from GitHub. Using it.'
else
  if [ ! -s .env ]; then
    read -rp 'No .env on GitHub. Paste your own? (y/n): ' own
    [ "$own" = y ] || cat > .env <<EOF
# Fill in only the services you use. Leave the rest empty.
EMAIL=""
APP_PASS=""
BREVO_SMTP_USER=""
BREVO_SMTP_PASS=""

CLOUDINARY_CLOUD_NAME=""
CLOUDINARY_API_KEY=""
CLOUDINARY_API_SECRET=""
ENVIRONMENT_VARIABLE=""

DO_SPACE_ENDPOINT=""
DO_SPACE_ORIGIN_ENDPOINT=""
DO_SPACE_ACCESS_KEY=""
DO_SPACE_SECRET_KEY=""
DO_SPACE_BUCKET=""

STRIPE_PUBLISHABLE_KEY=""
STRIPE_SECRET_KEY=""
STRIPE_WEBHOOK_SECRET=""

PAYPAL_CLIENT_ID=""
PAYPAL_CLIENT_SECRET=""
PAYPAL_MODE="sandbox"

GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
FACEBOOK_APP_ID=""
FACEBOOK_APP_SECRET=""
GOOGLE_MAPS_API_KEY=""
AI_API_KEY=""

# Already done. Do not change these.
JWT_SECRET="$(openssl rand -hex 32)"
EXPIRES_IN="60d"
REFRESH_TOKEN_SECRET="$(openssl rand -hex 32)"
REFRESH_TOKEN_EXPIRES_IN="120d"
RESET_PASS_TOKEN="$(openssl rand -hex 32)"
RESET_PASS_TOKEN_EXPIRES_IN="10m"
BCRYPT_SALT_ROUNDS=12
# The server sets these: DATABASE_URL, NODE_ENV, PORT, FRONTEND_BASE_URL,
# RESET_PASS_LINK, GOOGLE_CALLBACK_URL, FACEBOOK_CALLBACK_URL
EOF
  fi
  nano .env
fi
for key in JWT_SECRET REFRESH_TOKEN_SECRET RESET_PASS_TOKEN EXPIRES_IN BCRYPT_SALT_ROUNDS; do
  grep -qE "^$key *= *[\"']?[^\"' ]" .env || stop "$key is missing in backend/.env"
done
echo 'OK — backend .env is ready'
)
```

---

<a id="services"></a>

## STEP 13 — Choose Photo Storage and Email

Answer two questions with `y` or `n`.

| Question | `y` | `n` |
|---|---|---|
| Do you use Cloudinary? | Photos go to Cloudinary | Photos are saved **on your VPS** |
| Do you use Brevo? | Email goes through Brevo | Email is sent **from your VPS** |

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
cd ~/projects/$APP/backend
settings=~/settings/$APP.env
ask() { while :; do read -rp "$1 (y/n): " answer; case $answer in y|n) return;; esac; done; }
need() { for key in "$@"; do grep -qE "^$key *= *[\"']?[^\"' ]" .env || stop "$key is empty in backend/.env"; done; }
can() { grep -rqs "$1" src || stop "this project's code has no VPS $2. Answer y"; }
ask 'Do you use Cloudinary for photos?'
if [ "$answer" = y ]; then need CLOUDINARY_CLOUD_NAME CLOUDINARY_API_KEY CLOUDINARY_API_SECRET; photos=cloudinary
else can UPLOAD_PROVIDER storage; photos=vps; fi
ask 'Do you use Brevo for email?'
if [ "$answer" = y ]; then need BREVO_SMTP_USER BREVO_SMTP_PASS; mail=brevo
else can MAIL_PROVIDER email; mail=vps; fi
sed -i -E '/^(UPLOAD_PROVIDER|MAIL_PROVIDER|VPS_MAIL_FROM)=/d' "$settings"
printf '%s\n' "UPLOAD_PROVIDER=$photos" "MAIL_PROVIDER=$mail" >> "$settings"
[ "$mail" != vps ] || echo "VPS_MAIL_FROM=noreply@${WEB#www.}" >> "$settings"
mkdir -p -m 700 ~/uploads/$APP
if pm2 describe "$APP-backend" >/dev/null 2>&1; then
  set -a; . "$settings"; set +a
  pm2 restart "$APP-backend" --update-env >/dev/null; pm2 save >/dev/null
fi
echo "OK — photos: $photos, email: $mail"
[ "$mail" != vps ] || echo 'Remember Step 19: it turns on email from this VPS'
)
```

**Using Brevo?** Check two things, or no sign-up code arrives:

- The sender address in `backend/src/shared/emailSender.ts` must be **your** address, verified in Brevo under **Senders**.
- In Brevo, under **Security → Authorized IPs**, add your server's IP address or turn the restriction off.

---

## STEP 14 — Build and Start the Backend

This installs the packages, creates the database tables, builds the backend, starts it and tests it. It takes a few minutes.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
cd ~/projects/$APP/backend
grep -q '^MAIL_PROVIDER=' ~/settings/$APP.env || stop 'do Step 13 first'
[ -f package-lock.json ] || stop 'package-lock.json is missing. Run npm install on your computer and push it'
set -a; . ~/settings/$APP.env; set +a
npm ci --include=dev
npx prisma generate
npx prisma db push
npm run build
pm2 delete "$APP-backend" >/dev/null 2>&1 || true
pm2 start npm --name "$APP-backend" -- start
echo 'Testing...'
for try in {1..30}; do
  code=$(curl -s -m 5 -o /dev/null -w '%{http_code}' "http://127.0.0.1:$BACKEND_PORT/" || true)
  case $code in 2*|3*|4*) break;; esac
  [ "$try" != 30 ] || { pm2 logs "$APP-backend" --lines 25 --nostream; stop 'the backend does not answer. Read the error above'; }
  sleep 2
done
pm2 save
git rev-parse HEAD:./ > ~/settings/$APP-backend.done
echo 'OK — backend is running'
)
```

npm may show warnings about vulnerabilities. Ignore them here, and **do not** run `npm audit fix --force`. It can break the app.

---

# PART 3 — FRONTEND DEPLOYMENT

You are still `deploy`.

---

## STEP 15 — Get the Frontend

**One repository:** the box says the frontend is already here. **Separate repositories:** it asks for the **frontend** link.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
base=~/projects/$APP; new=~/projects/.new-$APP
[ -d "$base/backend" ] || stop 'do Step 11 first'
[ ! -e "$base/frontend" ] || { echo 'OK — the frontend is already here'; exit 0; }
read -rp 'Frontend GitHub link: ' link
repo=$(printf %s "$link" | sed -E 's#^(git clone +)?(git@github\.com:|https://github\.com/)?##; s#[ /]*$##; s#\.git$##')
[[ $repo =~ ^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$ ]] || stop 'that is not a GitHub repository link'
rm -rf "$new"
git clone "git@github.com:$repo.git" "$new"
check-code "$new"
grep -qs '"next"' "$new/package.json" || stop 'this repository is not a Next.js frontend. Paste the frontend link'
mv "$new" "$base/frontend"
echo 'OK — frontend downloaded'
)
```

---

## STEP 16 — Set the Frontend Addresses

The box writes your live addresses to `.env.production.local`. Next.js uses them instead of the ones in `.env`.

- **`.env` came from GitHub:** you do nothing.
- **It did not:** the file opens with everything filled in. Add extra values only if your frontend needs them, then save and close.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
cd ~/projects/$APP/frontend
[ -s .env.production.local ] || cat > .env.production.local <<EOF
NEXT_PUBLIC_ENV=production
NEXT_PUBLIC_PORT=$BACKEND_PORT
NEXT_PUBLIC_BASE_URL=https://$WEB/api/v1
NEXT_PUBLIC_DEV_BASE_URL=https://$WEB/api/v1
NEXT_PUBLIC_WS_URL=wss://$WEB/ws
EOF
if git ls-files --error-unmatch .env >/dev/null 2>&1; then
  echo '.env came from GitHub. Using it with your live addresses.'
else
  nano .env.production.local
fi
grep -q '^NEXT_PUBLIC_BASE_URL=.' .env.production.local || stop 'NEXT_PUBLIC_BASE_URL is missing'
echo 'OK — frontend settings are ready'
)
```

---

## STEP 17 — Build and Start the Frontend

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
cd ~/projects/$APP/frontend
[ -s .env.production.local ] || stop 'do Step 16 first'
[ -f package-lock.json ] || stop 'package-lock.json is missing. Run npm install on your computer and push it'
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
echo 'Testing...'
for try in {1..30}; do
  code=$(curl -s -m 5 -o /dev/null -w '%{http_code}' "http://127.0.0.1:$FRONTEND_PORT/" || true)
  case $code in 2*|3*) break;; esac
  [ "$try" != 30 ] || { pm2 logs "$APP-frontend" --lines 25 --nostream; stop 'the frontend does not answer. Read the error above'; }
  sleep 2
done
pm2 save
git rev-parse HEAD:./ > ~/settings/$APP-frontend.done
echo 'OK — frontend is running'
)
```

Go back to root:

```bash
exit
```

---

# PART 4 — PUT IT ONLINE

Do this part as `root`.

---

## STEP 18 — Connect the Domain and Turn On HTTPS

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
case $web in 2*|3*) ;; *) stop 'the website does not open. See Part 8';; esac
case $api in 2*|3*|4*) ;; *) stop 'the API does not answer. See Part 8';; esac
echo "OK — open https://$WEB in your browser"
)
```

HTTPS renews itself from now on.

---

## STEP 19 — Turn On Email From Your VPS

**Using Brevo? Skip this step.**

You need the `mail` record, reverse DNS and open port 25 from Step 9. The box checks them first.

**1. Install the mail server:**

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -u)" = 0 ] || stop 'type exit first, to go back to root'
. /etc/vps-sites/current
domain=$(sed -n 's/^VPS_MAIL_FROM=noreply@//p' "/home/deploy/settings/$APP.env")
[[ $domain =~ ^([a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+[a-z]{2,63}$ ]] || stop 'this project uses Brevo. Skip this step'
ip=$(curl -4 -s https://checkip.amazonaws.com)
if [ ! -e /etc/opendkim/KeyTable ]; then
  [ ! -e /etc/postfix/main.cf ] && [ ! -e /etc/opendkim.conf ] || stop 'another mail setup already exists on this server'
  host=mail.$domain
  dig +short A "$host" @1.1.1.1 | grep -Fxq "$ip" || stop "the A record of $host must be $ip"
  dig +short -x "$ip" @1.1.1.1 | grep -Fixq "$host." || stop "reverse DNS (PTR) of $ip must be $host. Set it at your VPS provider"
  timeout 15 bash -c '</dev/tcp/gmail-smtp-in.l.google.com/25' 2>/dev/null || stop 'your provider blocks outgoing port 25. Ask them to open it, or repeat Step 13 and use Brevo'
  mkdir -p /etc/opendkim
  touch /etc/opendkim/KeyTable /etc/opendkim/SigningTable
  echo "$host" > /etc/opendkim/mail-host
fi
host=$(cat /etc/opendkim/mail-host)
printf '%s\n' "postfix postfix/mailname string $host" 'postfix postfix/main_mailer_type select Local only' | debconf-set-selections
DEBIAN_FRONTEND=noninteractive apt-get -o DPkg::Lock::Timeout=600 -o Dpkg::Options::=--force-confold install -y postfix opendkim opendkim-tools
keys=/etc/opendkim/keys/$domain
install -d -m 750 -o opendkim -g opendkim /etc/opendkim/keys "$keys"
[ -s "$keys/vps.private" ] || sudo -u opendkim opendkim-genkey -b 2048 -D "$keys" -d "$domain" -s vps
chmod 600 "$keys/vps.private"
grep -qF "$keys/" /etc/opendkim/KeyTable || {
  echo "vps._domainkey.$domain $domain:vps:$keys/vps.private" >> /etc/opendkim/KeyTable
  echo "*@$domain vps._domainkey.$domain" >> /etc/opendkim/SigningTable
}
cat > /etc/opendkim.conf <<EOF
Syslog yes
Mode s
UserID opendkim
UMask 007
PidFile /run/opendkim/opendkim.pid
Socket inet:8891@127.0.0.1
Canonicalization relaxed/simple
KeyTable /etc/opendkim/KeyTable
SigningTable refile:/etc/opendkim/SigningTable
EOF
postconf -e "myhostname = $host" "mydomain = ${host#mail.}" 'myorigin = $mydomain' \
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
echo '===== Add these three TXT records to your DNS ====='
echo; echo "Name:  vps._domainkey.$domain"
echo "Value: $(grep -o '"[^"]*"' "$keys/vps.txt" | tr -d '"\n')"
echo; echo "Name:  $domain"
echo "Value: v=spf1 ip4:$ip -all"
echo; echo "Name:  _dmarc.$domain"
echo 'Value: v=DMARC1; p=none'
echo; echo 'OK — mail server installed'
)
```

**2. Add the three TXT records** it shows to your DNS.

- Most DNS pages add your main domain themselves. Then leave it out of the name: `vps._domainkey.shop.example.com` becomes `vps._domainkey.shop`, and `example.com` alone becomes `@`.
- A record that starts with `v=spf1` already exists for the same name? Do not add a second one. Add `ip4:YOUR-SERVER-IP` to it, before its last word.
- A `_dmarc` record already exists? Keep it.

**3. Wait 10 minutes, then test.** Type your own email address when asked:

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
. /etc/vps-sites/current
from=$(sed -n 's/^VPS_MAIL_FROM=//p' "/home/deploy/settings/$APP.env"); domain=${from#*@}
key=$(grep -o '"[^"]*"' "/etc/opendkim/keys/$domain/vps.txt" | tr -d '" \n')
dig +short TXT "vps._domainkey.$domain" @1.1.1.1 | tr -d '" \n' | grep -qF "${key##*p=}" || stop 'the vps._domainkey record is missing or wrong'
dig +short TXT "$domain" @1.1.1.1 | grep -q 'v=spf1' || stop 'the v=spf1 record is missing'
read -rp 'Your email address: ' to
[[ $to =~ ^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+$ ]] || stop 'that is not an email address'
start=$(date '+%F %T')
printf 'From: %s\nTo: %s\nSubject: Test from my VPS\n\nEmail from my VPS works.\n' "$from" "$to" | sendmail -f "$from" "$to"
echo 'Sending...'
for try in {1..30}; do
  sleep 2
  result=$(journalctl -q --no-pager --since "$start" | grep -F "to=<$to>" | grep -F status= | tail -1 || true)
  case $result in
    *status=sent*) echo 'OK — email sent. Check your inbox and spam folder'; exit 0;;
    *status=*) echo "${result#*status=}"; stop 'the email was not delivered. The reason is shown above';;
  esac
done
stop 'no answer from the receiving mail server yet. Wait 10 minutes and try again'
)
```

---

## STEP 20 — Try the Website and Become Admin

- [ ] Open your website. The home page appears.
- [ ] Sign up with your own email. The code arrives.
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

## STEP 21 — Test a Restart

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
  case $code in 2*|3*|4*) ;; *) bad "$address does not open. See Part 8";; esac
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

# PART 5 — UPDATE THE WEBSITE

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
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -un)" = deploy ] || stop 'type this first: sudo -iu deploy'
. /etc/vps-sites/current
cd ~/projects/$APP
if [ -d .git ]; then repos=.; else repos='backend frontend'; fi
for repo in $repos; do
  git -C $repo fetch origin "$(git -C $repo branch --show-current)"
  if [ "$(git -C $repo rev-parse FETCH_HEAD)" != "$(git -C $repo rev-parse HEAD)" ]; then check-code $repo FETCH_HEAD HEAD; fi
done
for repo in $repos; do git -C $repo merge --ff-only FETCH_HEAD || stop 'GitHub history was changed. Check who did it before you continue'; done
changed() { [ "$(git -C $1 rev-parse HEAD:./)" != "$(cat ~/settings/$APP-$1.done 2>/dev/null)" ]; }
answers() {
  for try in {1..30}; do
    case $(curl -s -m 5 -o /dev/null -w '%{http_code}' "http://127.0.0.1:$2/" || true) in 2*|3*|4*) return 0;; esac
    sleep 2
  done
  pm2 logs "$APP-$1" --lines 25 --nostream; stop "the $1 does not answer. Read the error above"
}
if changed backend; then
  echo '===== Updating the backend ====='
  (
  set -a; . ~/settings/$APP.env; set +a
  cd backend
  npm ci --include=dev
  npx prisma generate
  npx prisma db push
  npm run build
  pm2 restart "$APP-backend" --update-env
  )
  answers backend "$BACKEND_PORT"
  git -C backend rev-parse HEAD:./ > ~/settings/$APP-backend.done
else echo 'Backend: no changes'; fi
if changed frontend; then
  echo '===== Updating the frontend ====='
  (
  cd frontend
  npm ci --include=dev
  npm run build
  if [ -f .next/standalone/server.js ]; then
    [ ! -d public ] || cp -r public .next/standalone/
    cp -r .next/static .next/standalone/.next/
  fi
  pm2 restart "$APP-frontend"
  )
  answers frontend "$FRONTEND_PORT"
  git -C frontend rev-parse HEAD:./ > ~/settings/$APP-frontend.done
else echo 'Frontend: no changes'; fi
pm2 save >/dev/null
echo 'OK — website updated'
)
```

**4. Go back to root:**

```bash
exit
```

- The website can show errors for a few minutes while it builds.
- **`.env` is on GitHub?** Change it on your computer and push. This update uses the new values.
- **Build failed?** Fix the code on your computer, push it and paste box 3 again.
- **The new version is broken?** Undo it on your computer with `git revert`, push it and update again.
- **Asked about data loss by Prisma?** Answer `n` and ask a developer first.

---

# PART 6 — DEPLOY ANOTHER PROJECT

Repeat **Steps 9 to 21** with a new project name and new addresses. Never repeat Part 1.

| | Project 1 | Project 2 |
|---|---|---|
| Project name | `shop` | `food` |
| Website | `shop.example.com` | `food.example.com` |
| API | `api.shop.example.com` | `api.food.example.com` |
| Ports (automatic) | 3000 / 5000 | 3001 / 5001 |
| Database (automatic) | `app_shop` | `app_food` |

- One project can be one repository and the other two repositories.
- **Second project with VPS email:** the mail server and reverse DNS are shared, so add no second `mail` record and do not change the PTR. Step 19 only adds a key and shows the three TXT records of the new address.
- Plan about 1 GB RAM per project.
- Host only projects you trust together. They run as the same user and can read each other's files.

---

# PART 7 — CHANGE SETTINGS

First choose the project with box 1 of [Part 5](#part-5--update-the-website), then run `sudo -iu deploy`.

## Switch Between Cloudinary, Brevo and the VPS

Run the [Step 13](#services) box again and give new answers. It restarts the backend. If you change to VPS email, also do Step 19 as `root`. Old photos keep working.

## Change the Backend `.env` That Is Not on GitHub

```bash
nano ~/projects/$APP/backend/.env
```

```bash
(set -a; . ~/settings/$APP.env; pm2 restart "$APP-backend" --update-env)
```

## Change the Frontend Settings

```bash
nano ~/projects/$APP/frontend/.env.production.local && rm -f ~/settings/$APP-frontend.done
```

Then paste box 3 of [Part 5](#part-5--update-the-website). It rebuilds the frontend.

---

# PART 8 — TROUBLESHOOTING

Run `sudo -iu deploy` first, then:

| I want to… | Type |
|---|---|
| See if the apps are running | `pm2 list` |
| Read backend errors | `pm2 logs "$APP-backend" --lines 40 --nostream` |
| Read frontend errors | `pm2 logs "$APP-frontend" --lines 40 --nostream` |
| Restart the backend | `pm2 restart "$APP-backend"` |
| Restart the frontend | `pm2 restart "$APP-frontend"` |
| Go back to root | `exit` |

Logs can contain private data, so do not post them publicly.

| Problem | What to do |
|---|---|
| I lost the connection | Connect again and paste the same box. For Steps 11 to 17, first run `sudo -iu deploy`. |
| The prompt shows only `>` | The paste was cut off. Press **Ctrl + C** and paste the whole box again. |
| It works on the wrong project | Choose the project with box 1 of Part 5. |
| I typed a wrong address in Step 10 | Before Step 11: run `rm /etc/vps-sites/shop.env` as root, with your project name, and repeat Step 10. |
| `Could not get lock` | Ubuntu is updating itself. Wait five minutes and paste the box again. |
| `Permission denied (publickey)` | Repeat Step 6. The GitHub account must be able to open the repository. |
| `the malware check failed` | **Do not run the code.** Clean the repository on your computer first, then paste the box again. |
| `the malware scanner … is not the one this guide trusts` | Someone changed the scanner. If it was you, put its new SHA-256 in the `trusted=` line of Step 5 and run Step 5 again. If not, treat it as malware. |
| The build stopped with **Killed** | The server ran out of memory. Choose a bigger plan and paste the box again. |
| The website shows **502** | An app is not running. Read its errors, then restart it. |
| Emails do not arrive (Brevo) | Check spam, then Brevo's **Transactional → Logs**, the sender and the authorized IPs. |
| Emails do not arrive (VPS) | As root, run `postqueue -p` to see waiting emails and the reason, then `journalctl -t postfix/smtp -n 20`. |
| Uploads fail | One file can be up to 500 MB. Each user gets 2 GB and 100 files. Run `df -h /` to see free disk space. |
| The database is down | As root, run `docker start mongo-rs`, then `docker logs --tail 30 mongo-rs`. |

**Never delete the database, its Docker volumes or its password files to fix an error.** Take a snapshot at your provider and ask for help instead.

---

# PART 9 — RESTORE A BACKUP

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

# PART 10 — COPY AN EXISTING DATABASE

The guide creates an **empty** database. Use this part only if the project already has users in another MongoDB, such as Atlas.

⚠️ This **replaces** everything in the project's new database. Stop the old website first, so no new data is lost. The old database is only read.

- In Atlas, open **Network Access** and allow your server's IP address.
- Finish Step 14, then run this as `root`. Press **Enter** at the second question to use the `DATABASE_URL` from `backend/.env`.

```bash
(
set -euo pipefail
stop() { echo "STOP: $1"; exit 1; }
[ "$(id -u)" = 0 ] || stop 'type exit first, to go back to root'
read -rp 'Project name: ' app
[ -f "/etc/vps-sites/$app.env" ] || stop 'unknown project'
read -rsp 'Old DATABASE_URL (Enter = use backend/.env): ' url; echo
[ -n "$url" ] || url=$(sed -n 's/^DATABASE_URL *= *//p' "/home/deploy/projects/$app/backend/.env" | tail -1 | tr -d "\"'\r")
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
5. Never change code on the server. Change it on your computer, push it and use Part 5.
6. `.env` on GitHub holds real passwords. Keep that repository **private**.
7. Never use `pm2 restart all` to update one project.
8. Keep a copy of your backups outside the VPS.
9. A single-node replica set has no automatic failover.

---

# QUICK REFERENCE

| What you want to do | Follow |
|---|---|
| Set up a new VPS | Part 1 |
| Deploy a project | Steps 9–21 |
| Update a project | Part 5 |
| Deploy another project | Part 6 |
| Switch storage or email | Part 7 |
| Fix a problem | Part 8 |
| Restore a backup | Part 9 |
| Move an old database here | Part 10 |

---

# END OF GUIDE
