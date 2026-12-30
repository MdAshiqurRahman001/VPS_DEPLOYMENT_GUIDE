# 🚀 Complete VPS Deployment Guide Using Termius

Ubuntu Server | Node.js | Express.js | Prisma | Self-Hosted MongoDB | Replica Set | Next.js | PM2 | Nginx | HTTPS | File Storage | Email

---

# Table of Contents

| Task | Section |
|---|---|
| Set up a fresh Ubuntu VPS | Part 1 · Steps 1–7 |
| Install MongoDB and configure the replica set | Part 2 · Steps 8–12 |
| Set up automatic database and upload backups | Part 3 · Steps 13–15 |
| Install the deployment command | Part 4 · Steps 16–18 |
| Choose file storage and outgoing email | Part 5 · Steps 19–20 |
| Deploy the backend and frontend together | Part 6 · Steps 21–25 |
| Test the website, email, files and backups | Part 7 · Steps 26–28 |
| Update the backend, frontend or both | Part 8 |
| Change settings or providers | Part 9 |
| Troubleshoot and recover | Part 10 |
| Check backups and move existing data | Part 11 |
| Deploy another project | Part 12 |

For a new website on a fresh VPS, follow Parts 1–7 in order. Parts 8–12 cover work you do later.

**Already have users or files?** The new-project command creates an empty database. Keep the current website running until you have tested a separate restore of your database and uploads. Plan the migration before changing live DNS.

---

# Before Starting

- [ ] A new Ubuntu 24.04 or 26.04 LTS server with a public IPv4 address, SSH port, root login and password or SSH key. This guide uses an x86-64 server with AVX support.
- [ ] A domain you own. You need two unused addresses, one for the website and one for the app's data service, called the API.
- [ ] A GitHub account that can read the project. The reviewed version must already be on the `main` branch. Local edits have to be published before the server can use them.
- [ ] A password manager. Replace any passwords or keys that you previously shared in messages or logs.

Each app needs its own `package.json`, `package-lock.json` and `npm run build`. The backend needs `npm start`, Express, Prisma 6, MongoDB, a working homepage at `/` and the same environment keys as this starter. The frontend needs a Next.js server build. Both apps must listen on `127.0.0.1`.

Use the reviewed backend with `VPS_MODE`, private file support and the photo and email options you plan to use. Only MongoDB runs in Docker. Leave the project's Docker Compose stack stopped. Projects share a Linux account, so only put projects you trust together on this server.

You need Termius on your computer and Bash on the VPS. For the code check on your computer, install Git, Node.js and `shasum`.

Use a test project first. If malicious code has run on the server, rebuild it from a trusted image and replace exposed credentials before deploying.

---

# What This Guide Creates

```text
Ubuntu VPS
│
├── Nginx
├── Node.js 22
├── PM2
├── Certbot
├── Docker
│   └── MongoDB Community Edition 8.0
│       ├── Replica Set: rs0
│       ├── app_shop
│       ├── app_food
│       └── app_travel
├── /home/deploy/projects/
│   ├── shop/
│   ├── food/
│   └── travel/
├── /home/deploy/uploads/
│   ├── shop/
│   ├── food/
│   └── travel/
└── Postfix and OpenDKIM (only for VPS email)
```

Each deployment creates one project. The three names above are examples.

## One GitHub Repository or Two Separate Repositories

This starter has both apps in one GitHub repository. The installer finds them automatically. If you keep the apps in separate repositories, give it the backend first. It will ask for the frontend when needed.

```text
One repository                   Two repositories
/home/deploy/projects/shop/      /home/deploy/projects/shop/
├── .git/                        ├── backend/
├── package.json                 │   ├── .git/
├── backend/                     │   └── package.json
│   └── package.json             └── frontend/
└── frontend/                        ├── .git/
    └── package.json                 └── package.json
```

In both cases the backend ends up at `/home/deploy/projects/shop/backend`. You do not create any project folders or run `git clone` yourself for the apps.

---

# Multiple Project Planning

| Project | Website | API | Frontend port | Backend port | Database |
|---|---|---|---|---|---|
| shop | shop.example.com | api.shop.example.com | 3000 | 5000 | app_shop |
| food | food.example.com | api.food.example.com | 3001 | 5001 | app_food |
| travel | travel.example.com | api.travel.example.com | 3002 | 5002 | app_travel |

The installer chooses free ports automatically. Your numbers may differ.

Each project has its own database user, password, settings, processes and HTTPS certificate. All projects share one server and one MongoDB instance. A single-member replica set supports transactions. If the VPS goes down, every site goes down with it.

**Choose your names.** Here is one example. Use your own domain in place of `example.com`.

| What you will be asked | Example answer |
|---|---|
| Project name | `shop` |
| Website hostname | `shop.example.com` |
| API hostname | `api.shop.example.com` |

**Save three different passwords** in your password manager. The names below are labels. When the server asks, enter the password you saved under that label. Never paste them into a command box or chat.

| Label | What to generate | When to use it |
|---|---|---|
| `siteAdmin` | A strong random password | Manages the database server and creates database users |
| `dailyBackup` | Exactly 40 characters, letters and numbers only | Makes daily backups |
| `shop database` | Exactly 40 characters, letters and numbers only | Connects this website. Make a new one for each project. |

---

# How to Follow This Guide

1. Read the account name above the command. `root` manages the server. `deploy` runs your apps.
2. Copy one complete Bash box into Termius unless the step says **your computer**.
3. Press **Enter** and wait for it to finish.
4. When asked a question, type your own answer and press **Enter**. Hidden password typing is normal.
5. Compare the result with the check below the box.
6. Continue only when the check passes. If a command fails, stop and read the error. Keep existing files and databases.

**Browser** means your GitHub, domain or VPS dashboard. Boxes marked as examples or expected results show what you should see. Do not run them.

## How to Save Files in Nano

1. Press **Ctrl + O** (letter O).
2. Press **Enter** to confirm the filename.
3. Press **Ctrl + X** to close Nano.

---

# PART 1 — INITIAL VPS SETUP

Complete this part once on a fresh VPS.

---

## STEP 1 — Connect to the VPS Using Termius

1. Open **Termius → Hosts → New Host**.
2. Enter the server's **IP address** and **SSH port** from your VPS provider.
3. Set the username to **root**. Enter your server password or select your SSH key.
4. Save and connect. Check the server fingerprint against the one your VPS provider gives you before accepting it.
5. Paste this first box.

```bash
whoami
grep -qm1 -w avx /proc/cpuinfo && echo Ready || echo 'STOP: AVX unavailable'
```

**Check** — You should see `root` and `Ready`. If AVX is unavailable, ask your provider for a compatible server before installing MongoDB.

---

## STEP 2 — Update Ubuntu and Install Required Software

```bash
apt update
```

```bash
apt upgrade
```

Press **Y**, then **Enter** if Ubuntu asks to continue. If a restart is required, restart the server, reconnect as root, then continue below.

```bash
apt install -y python3 ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot python3-certbot-nginx ufw &&
systemctl enable --now nginx cron certbot.timer
```

This installs the web server, HTTPS tools and a timer for backups, along with the tools needed to build the apps.

---

## STEP 3 — Configure the Firewall Without Losing SSH Access

**Browser** — In your VPS provider's firewall, allow your SSH port and TCP ports **80** and **443**. Keep the app and database ports private, including 3000–3999, 5000–5999 and 27017.

**Termius** — Check the port your connection uses.

```bash
echo "Current SSH port: ${SSH_CONNECTION##* }"
```

**Check** — The number must match the SSH port in Termius. If it is blank or different, stop. Keep this connection open.

```bash
(
set -e
port=${SSH_CONNECTION##* }
[[ "$port" =~ ^[0-9]+$ ]] || exit 1
ufw allow "$port/tcp"
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status
)
```

If asked, type **y** and press **Enter**. Open a **second** Termius connection. Make sure you can still sign in before closing the first one.

---

## STEP 4 — Create the Deploy User and Enable PM2 on Reboot

Run this once on a new server. Skip it if `deploy` already exists. Keep this account out of the Docker group.

```bash
adduser --disabled-password --gecos "" deploy
```

The next box tells the server to restart saved apps after a reboot. Skip it if PM2 already starts automatically.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

Switch to the app account. Your prompt should now start with `deploy@`. If you are unsure, type `whoami` and check that it prints `deploy`.

```bash
sudo -iu deploy
```

---

## STEP 5 — Install Node.js 22 and PM2

Run as `deploy`.

Node.js runs the apps. PM2 keeps them running after you close Termius.

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm &&
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc &&
. "$HOME/.nvm/nvm.sh" &&
nvm install 22 &&
nvm alias default 22 &&
npm install -g pm2@6 &&
install -d -m 700 ~/.ssh ~/projects &&
node --version
pm2 --version
```

**Check** — Look for `v22.` and `6.` at the start of the two version numbers.

---

## STEP 6 — Create the GitHub SSH Key

Run as `deploy`.

If this account already has a working GitHub key, skip to the connection test. Otherwise, paste the next box. Choose a passphrase, enter it twice and save it in your password manager. If asked to overwrite a key, answer **no**.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C production-vps &&
cat ~/.ssh/id_ed25519.pub
```

**Browser** — Copy the complete line that starts with `ssh-ed25519`. Never share the private key.

1. Open [GitHub SSH keys](https://github.com/settings/keys) for an account that can read your project. Prefer read-only repository access.
2. Click **New SSH key**. Enter a title such as `Production VPS`.
3. Choose **Authentication Key**, paste the public line and click **Add SSH key**.

---

## STEP 7 — Test GitHub Access and Return to Root

**Termius · deploy** — Test the connection.

```bash
ssh -T git@github.com
```

If GitHub asks whether you trust it, compare the fingerprint with [GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) before typing `yes`. Enter the SSH key passphrase if asked.

**Check** — Look for **successfully authenticated** and the expected GitHub username. The message about no shell access is normal.

Return to the administrator account.

```bash
exit
```

**Check** — Look for `root@` or type `whoami`. Stay on `root` for the remaining Termius steps unless the guide says otherwise.

---

# PART 2 — INSTALL SELF-HOSTED MONGODB

**Termius · root** — MongoDB stores accounts and other app records. Set it up once. Each project gets its own database. All of them share this one server. If it goes offline, there is no second server to take over.

---

## STEP 8 — Install Docker

Skip the first box if Docker is already installed.

```bash
apt update &&
apt install -y docker.io cron iproute2 &&
systemctl enable --now docker cron
```

```bash
docker version
```

**Check** — Find **Server** in the output. Its version must be **28 or higher** for this setup. For an older version, follow the [Docker Ubuntu installation steps](https://docs.docker.com/engine/install/ubuntu/) and check again. [Why the version matters](https://docs.docker.com/engine/network/port-publishing/).

---

## STEP 9 — Check for an Existing Database

```bash
ss -Hlt 'sport = :27017' &&
docker ps -a &&
docker volume ls
```

**Stop** if you see a listener on port `27017`, a container called `mongo-rs`, or storage called `mongo-data` or `mongo-config`. You may already have a database. Never delete it to make this step work.

---

## STEP 10 — Start MongoDB Community Edition 8.0

Paste the whole box once. It creates private storage, starts MongoDB and waits up to a minute for it to respond. It stops if the database port is exposed.

```bash
(
set -e
docker pull mongo:8.0
docker volume create mongo-data
docker volume create mongo-config
docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -ec 'test ! -e /data/configdb/rs.key; test ! -e /data/db/WiredTiger; openssl rand -base64 512 > /data/configdb/rs.key; chmod 400 /data/configdb/rs.key; chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
docker network create mongo-private
docker run -d --restart unless-stopped --name mongo-rs --network mongo-private -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
address=$(docker port mongo-rs 27017)
echo "$address"
[[ "$address" == "127.0.0.1:27017" ]] || { echo "STOP: check the database port"; exit 1; }
for attempt in {1..30}; do
  if docker exec mongo-rs mongosh --quiet --eval 'db.runCommand({ping:1}).ok' 2>/dev/null | grep -qx 1; then
    echo "MongoDB is ready"
    exit 0
  fi
  sleep 2
done
echo "STOP: inspect docker logs --tail 30 mongo-rs"
exit 1
)
```

**Check** — Look for `127.0.0.1:27017` and `MongoDB is ready`. If it stops, check the container before trying anything else. Never generate a second key for an existing database.

---

## STEP 11 — Configure the MongoDB Replica Set rs0

Run the next box **only once**. It creates a group named `rs0` and waits for the database to accept changes.

```bash
(
set -e
docker exec mongo-rs mongosh --quiet --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
for attempt in {1..30}; do
  if docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary' | grep -qx true; then
    echo "Ready for the administrator"
    exit 0
  fi
  sleep 2
done
echo "STOP: the database is still starting"
exit 1
)
```

**Check** — When you see `Ready for the administrator`, create the administrator below. If it is still starting, wait and run **only this check** until you see `true`.

```bash
docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'
```

---

## STEP 12 — Create the MongoDB Administrator

Paste this box once. Enter the password saved under **siteAdmin** twice. The first prompt creates the account. The second tests it.

```bash
docker exec -it mongo-rs mongosh admin --quiet --eval 'db.createUser({user:"siteAdmin",pwd:passwordPrompt(),roles:["root"]})' &&
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print(db.hello().setName,db.hello().isWritablePrimary)'
```

**Check** — Look for `rs0 true`.

---

# PART 3 — AUTOMATIC DATABASE AND FILE BACKUPS

**Termius · root** — These backups cover two things. The first saves database records. The second saves uploaded files and local photos. Install both, even if Cloudinary stores your photos.

---

## STEP 13 — Create the Backup User

The next box asks for **three passwords**. Use the saved passwords in this order.

1. **siteAdmin** to sign in.
2. **dailyBackup** to create the account.
3. **dailyBackup** again to save it in a file only root can read.

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print("Enter backup password"); db.createUser({user:"dailyBackup",pwd:passwordPrompt(),roles:["backup"]})' &&
(
set -eC
umask 077
read -rsp "Backup password: " PASS
echo
[[ "$PASS" =~ ^[A-Za-z0-9]{40}$ ]] || { echo 'STOP: expected 40 letters and digits'; exit 1; }
printf 'password: "%s"\n' "$PASS" > /root/mongo-backup.yml
)
```

**Check** — Look for `ok: 1` when the account is created. If you mistype the last password, repeat only the lines from `(` through `)` to save it. Keep the existing account.

---

## STEP 14 — Install and Test the Daily MongoDB Backup

Paste the whole box once. It saves a copy now and schedules a new one every day.

```bash
(
set -eC
install -d -m 700 /var/backups/mongo
cat > /etc/cron.daily/mongo-backup <<'EOF'
#!/bin/bash
set -eu
umask 077

cd /var/backups/mongo

file="rs0-$(date -u +%F-%H%M%S).gz"

docker exec -i -u root mongo-rs mongodump --config=/dev/stdin --username=dailyBackup --authenticationDatabase=admin --archive --gzip --oplog < /root/mongo-backup.yml > "$file.partial"

test -s "$file.partial"

mv "$file.partial" "$file"

find . -maxdepth 1 -name 'rs0-*.gz' -type f -mtime +6 -delete
EOF
chmod 700 /etc/cron.daily/mongo-backup &&
/etc/cron.daily/mongo-backup &&
ls -lh /var/backups/mongo
)
```

**Check** — Look for a file ending in `.gz` with a size above zero. A file ending in `.partial` means the backup did not finish.

---

## STEP 15 — Install the Daily Upload Backup

```bash
(
set -euC
install -d -m 700 /var/backups/vps-uploads
cat > /etc/cron.daily/vps-uploads <<'BACKUP'
#!/bin/bash
set -eu
umask 077
test -d /home/deploy/uploads || exit 0
cd /var/backups/vps-uploads
file="uploads-$(date -u +%F-%H%M%S).tar.gz"
sudo -Hu deploy tar -C /home/deploy -czf - uploads > "$file.partial"
tar -tzf "$file.partial" >/dev/null
mv "$file.partial" "$file"
find . -maxdepth 1 -name 'uploads-*.tar.gz' -type f -mtime +6 -delete
BACKUP
chmod 700 /etc/cron.daily/vps-uploads
)
```

This starts saving copies when the uploads folder exists. You will test it after your first upload. Both jobs keep about a week of copies on the VPS. Each file archive contains a full copy, so check disk space regularly.

**Keep another copy away from this server.** Arrange encrypted off-server backups and test restoring them somewhere safe. If you use Cloudinary, back up those photos separately too.

---

# ✅ INITIAL VPS AND MONGODB SETUP COMPLETE

Stay connected as `root`. The next part installs the command that deploys both apps.

---

# PART 4 — INSTALL THE DEPLOYMENT COMMAND

**Termius · root** — You are installing a custom command called `vps-project`. You will use it for every new website on this server.

---

## STEP 16 — Enable Automatic HTTPS Certificate Reloads

Make the web server reload renewed HTTPS certificates. Skip this box if you already installed this renewal hook.

```bash
apt install -y python3 nano iproute2 &&
install -d -m 755 /var/www/html /etc/letsencrypt/renewal-hooks/deploy &&
(
  set -eC
  hook=/etc/letsencrypt/renewal-hooks/deploy/vps-nginx
  printf '%s\n' '#!/bin/sh' 'nginx -t && systemctl reload nginx' > "$hook"
  chmod 755 "$hook"
)
```

---

## STEP 17 — Install vps-project

**Fresh server** — Run the short check below. It will print `Ready for installation`.

**Existing server with an older vps-project only** — Check that the existing command came from this guide. Type `upgrade` when prompted to save the old command before installing the replacement. Keep the project records and renewal hook. If a previous backup exists, stop and inspect it.

```bash
(
set -e
if [[ ! -e /usr/local/bin/vps-project ]]; then
  echo 'Ready for installation'
  exit 0
fi
read -rp 'Existing command found. Type upgrade to save and replace it: ' answer
[[ "$answer" == upgrade ]] || { echo 'Stopped. Existing command kept.'; exit 1; }
test ! -e /usr/local/bin/vps-project.previous
mv -n /usr/local/bin/vps-project /usr/local/bin/vps-project.previous
test ! -e /usr/local/bin/vps-project
echo 'Previous version saved'
)
```

### Installation

Continue only after seeing `Ready for installation` or `Previous version saved`.

Run as `root`. Copy the entire box from the first `(` through the last `)` in one paste. It installs the command without starting a deployment. Use the reviewed copy of this guide.

```bash
(
set -euC
temp=$(mktemp -d)
trap 'rm -f "$temp/project"; rmdir "$temp"' EXIT
cat > "$temp/project" <<'VPS_PY'
#!/usr/bin/python3 -I
import fcntl, getpass, json, os, re, shutil, socket, subprocess as sp, sys, tempfile, time
from pathlib import Path

HOME = Path('/home/deploy')
PROJECTS = HOME / 'projects'
STATE = Path('/var/lib/vps-project')
KEYS = {'backend': ['DATABASE_URL', 'NODE_ENV', 'PORT', 'BCRYPT_SALT_ROUNDS', 'JWT_SECRET', 'EXPIRES_IN', 'REFRESH_TOKEN_SECRET', 'REFRESH_TOKEN_EXPIRES_IN', 'RESET_PASS_TOKEN', 'RESET_PASS_TOKEN_EXPIRES_IN', 'RESET_PASS_LINK', 'EMAIL', 'APP_PASS', 'BREVO_SMTP_USER', 'BREVO_SMTP_PASS', 'DO_SPACE_ENDPOINT', 'DO_SPACE_ORIGIN_ENDPOINT', 'DO_SPACE_ACCESS_KEY', 'DO_SPACE_SECRET_KEY', 'DO_SPACE_BUCKET', 'CLOUDINARY_CLOUD_NAME', 'CLOUDINARY_API_KEY', 'CLOUDINARY_API_SECRET', 'ENVIRONMENT_VARIABLE', 'FRONTEND_BASE_URL', 'STRIPE_PUBLISHABLE_KEY', 'STRIPE_SECRET_KEY', 'STRIPE_WEBHOOK_SECRET', 'PAYPAL_CLIENT_ID', 'PAYPAL_CLIENT_SECRET', 'PAYPAL_MODE', 'GOOGLE_CLIENT_SECRET', 'GOOGLE_CLIENT_ID', 'GOOGLE_CALLBACK_URL', 'FACEBOOK_APP_ID', 'FACEBOOK_APP_SECRET', 'FACEBOOK_CALLBACK_URL', 'GOOGLE_MAPS_API_KEY', 'AI_API_KEY'], 'frontend': ['NEXT_PUBLIC_ENV', 'NEXT_PUBLIC_PORT', 'NEXT_PUBLIC_BASE_URL', 'NEXT_PUBLIC_DEV_BASE_URL', 'NEXT_PUBLIC_WS_URL']}

def check(ok, message):
    if not ok:
        raise SystemExit('STOP — ' + message)

def ask(label, pattern):
    answer = input(label + ': ').strip()
    check(re.fullmatch(pattern, answer), 'Invalid ' + label)
    return answer

def run(*args, **kw):
    return sp.run(args, check=True, **kw)

def output(*args, **kw):
    return run(*args, stdout=sp.PIPE, text=True, **kw).stdout.strip()

def git(path, *args):
    return output('git', '-C', path, *args)

def clone(path, label):
    spec = ask(label + ' (owner/repo@commit)', r'[\w-]+/[A-Za-z0-9_-][A-Za-z0-9_.-]*@[0-9a-f]{40}')
    repo, sha = spec.split('@')
    url = 'git@github.com:' + repo + '.git'
    run('git', 'clone', '--no-checkout', '--single-branch', '--branch', 'main', '--', url, path)
    check(git(path, 'remote', 'get-url', 'origin') == url and
          git(path, 'rev-parse', 'refs/remotes/origin/main') == sha and
          git(path, 'rev-parse', 'HEAD') == sha, 'Origin or reviewed main commit differs. Review on your computer.')
    run('git', '-C', path, 'checkout', '--detach', sha)

def validate(path, role):
    check(path.is_dir() and not path.is_symlink(), 'Missing or linked ' + role)
    for name in ['package.json', 'package-lock.json']:
        p = path / name
        check(p.is_file() and not p.is_symlink(), 'Missing or linked ' + str(p))
    pkg = json.loads((path/'package.json').read_text())
    check(pkg.get('scripts', {}).get('build'), 'Missing build script in ' + role)
    if role == 'backend':
        check((path/'prisma/schema.prisma').is_file() and pkg['scripts'].get('start'),
              'Expected a Prisma backend with npm start')
        seed = path/'src/shared/prisma.ts'
        if seed.exists() and 'initiateSuperAdmin(' in seed.read_text():
            check('if (!config.vpsMode) initiateSuperAdmin();' in seed.read_text(),
                  'Publish the reviewed VPS mode fix before deploying this starter.')
    else:
        check('next' in pkg.get('dependencies', {}), 'Expected Next.js frontend')

def prepare(base):
    check(not os.path.lexists(base), 'Existing directory. Use resume for an interrupted install.')
    stage = Path(tempfile.mkdtemp(prefix='.vps-', dir=PROJECTS))
    try:
        first = stage/'first'
        clone(first, 'Full project or backend')
        if any(os.path.lexists(first/k) for k in KEYS):
            print('One repository')
            tree = first
        else:
            print('Separate repositories')
            validate(first, 'backend')
            tree = stage/'split'
            tree.mkdir()
            first.rename(tree/'backend')
            clone(tree/'frontend', 'Frontend')
        for role in KEYS:
            validate(tree/role, role)
        check(not os.path.lexists(base), 'Destination occupied')
        tree.rename(base)
    finally:
        shutil.rmtree(stage)

def environment(path, role):
    env = path/'.env'
    tracked = git(path, 'ls-files', '--', '.env') == '.env'
    check(not env.is_symlink(), 'Linked .env')
    if tracked:
        check(env.is_file(), 'Tracked .env missing. Recover the reviewed file first.')
        print(role, 'uses tracked .env')
    elif not env.exists():
        with env.open('x') as f:
            for key in KEYS[role]:
                print(key + '=', file=f)
        print(role, 'has no tracked .env. Fill the template and save.')
        run('nano', env)
    else:
        print(role, 'keeps existing untracked .env')
    check(env.is_file(), 'Invalid .env')
    env.chmod(0o600)
    names = re.findall(r'^\s*(?:export\s+)?([A-Za-z_]\w*)\s*=', env.read_text(), re.M)
    check(set(KEYS[role]) <= set(names) and len(names) == len(set(names)),
          role + ' .env has missing or duplicate keys. Compare with the template.')
    if role == 'frontend':
        for suffix in ['.local', '.production', '.production.local']:
            check(not os.path.lexists(path/('.env'+suffix)), 'Review extra Next.js environment files first.')

def configure(c, private):
    app, web = c['app'], 'https://' + c['web']
    db = 'app_' + app
    password = getpass.getpass('Repeat the 40-character project database password: ')
    check(re.fullmatch('[A-Za-z0-9]{40}', password), 'Invalid database password format')
    url = f'mongodb://user_{app}:{password}@127.0.0.1:27017/{db}?authSource={db}&replicaSet=rs0&directConnection=true'
    api = web + '/api/v1'
    settings = dict(backend=dict(DATABASE_URL=url, NODE_ENV='production', VPS_MODE='true',
        PORT=str(c['bp']), FRONTEND_BASE_URL=web, RESET_PASS_LINK=web+'/auth/reset-password',
        GOOGLE_CALLBACK_URL=api+'/auth/google/callback', FACEBOOK_CALLBACK_URL=api+'/auth/facebook/callback'),
        frontend=dict(NEXT_PUBLIC_ENV='production', NEXT_PUBLIC_PORT=str(c['bp']),
        NEXT_PUBLIC_BASE_URL=api, NEXT_PUBLIC_DEV_BASE_URL=api, NEXT_PUBLIC_WS_URL='wss://'+c['web']+'/ws'))
    with private.open('x') as f:
        json.dump(settings, f)

def probe(url):
    for _ in range(20):
        r = sp.run(['curl','-s','--max-time','5','-o','/dev/null','-w','%{http_code}',url],
                   stdout=sp.PIPE, text=True)
        if not r.returncode and r.stdout in ('200','301','302','307','308'):
            print(url, r.stdout)
            return
        time.sleep(2)
    raise SystemExit('STOP — HTTP check failed for '+url)

def update(base):
    repos = [base] if (base/'.git').is_dir() else [base/k for k in KEYS]
    changes = []
    for repo in repos:
        url = git(repo,'remote','get-url','origin')
        check(re.fullmatch(r'git@github\.com:[\w-]+/[\w.-]+\.git', url), 'Unexpected remote')
        check(not git(repo,'status','--porcelain','--untracked-files=no'), 'Tracked edits require review')
        old = git(repo,'rev-parse','HEAD')
        print(repo.name, url, old)
        spec = input('Reviewed owner/repo@commit, or Enter to keep this revision: ').strip()
        if not spec:
            continue
        name, sep, sha = spec.partition('@')
        check(url == 'git@github.com:'+name+'.git' and re.fullmatch('[0-9a-f]{40}',sha), 'Unexpected repository or commit')
        run('git','-C',repo,'fetch','--no-tags','origin','refs/heads/main')
        check(git(repo,'rev-parse','FETCH_HEAD') == sha, 'Remote main differs from reviewed commit')
        run('git','-C',repo,'merge-base','--is-ancestor',old,sha)
        paths = git(repo,'diff','--no-renames','--name-only',old,sha).splitlines()
        check(not any(Path(p).name.startswith('.env') or p.endswith('schema.prisma') for p in paths),
              'Environment or schema change requires manual review.')
        check(not any(os.path.lexists(repo/p) for p in git(repo,'diff','--diff-filter=A','--no-renames','--name-only',old,sha).splitlines()),
              'Local file in the way. Inspect before updating.')
        changes.append((repo,sha))
    for repo,sha in changes:
        run('git','-C',repo,'checkout','--no-overwrite-ignore','--detach',sha)


def worker(c, action):
    check(getpass.getuser() == 'deploy' and os.getuid() != 0, 'Wrong application user')
    app = c['app']
    base = PROJECTS/app
    private = HOME/'.config/vps-project'/(app+'.json')
    if action == 'prepare':
        check(not os.path.lexists(private), 'Private settings already exist')
        run('pm2','ping')
        names = [p['name'] for p in json.loads(output('pm2','jlist'))]
        check(not any(app+'-'+k in names for k in KEYS), 'PM2 name already in use')
        prepare(base)
        return
    if action == 'update':
        update(base)
    for role in KEYS:
        validate(base/role, role)
        environment(base/role, role)
    if action == 'env':
        return
    private.parent.mkdir(parents=True, exist_ok=True)
    if not private.exists():
        configure(c, private)
    settings = json.loads(private.read_text())
    back, front = base/'backend', base/'frontend'
    be = dict(os.environ, **settings['backend'])
    folder = HOME/'uploads'/app
    check(folder.resolve()==folder, 'Linked upload directory')
    be['VPS_FILES_DIR'] = str(folder/'private')
    if 'uploads' in c:
        be.update(UPLOAD_PROVIDER=c['uploads'], MAIL_PROVIDER=c['mail'])
        if c['uploads']=='vps':
            check('VPS_UPLOAD_DIR' in (back/'src/config/index.ts').read_text(), 'Install the VPS upload changes first')
            folder.mkdir(mode=0o700, parents=True, exist_ok=True)
        if folder.is_dir():
            be.update(VPS_UPLOAD_DIR=str(folder), VPS_UPLOAD_ORIGIN='https://'+c['api'])
        if c['mail']=='vps':
            check('VPS_MAIL_FROM' in (back/'src/config/index.ts').read_text(), 'Install the VPS email changes first')
            be.update(VPS_MAIL_FROM=c['sender'])
    fe = dict(os.environ, **settings['frontend'])
    fe.update(PORT=str(c['fp']), HOSTNAME='127.0.0.1', NODE_ENV='production')
    run('node','-e', """
const env = require('node:util').parseEnv(require('fs').readFileSync('.env','utf8'));
const required = [];
if (process.env.UPLOAD_PROVIDER === 'cloudinary') required.push('CLOUDINARY_CLOUD_NAME','CLOUDINARY_API_KEY','CLOUDINARY_API_SECRET');
if (process.env.MAIL_PROVIDER === 'brevo') required.push('BREVO_SMTP_USER','BREVO_SMTP_PASS');
for (const key of required) {
  if (!env[key]?.trim()) { console.error('Missing ' + key); process.exitCode = 1; }
}
for (const key of ['JWT_SECRET','REFRESH_TOKEN_SECRET','RESET_PASS_TOKEN','BCRYPT_SALT_ROUNDS','EXPIRES_IN','REFRESH_TOKEN_EXPIRES_IN','RESET_PASS_TOKEN_EXPIRES_IN']) {
  if (!env[key]?.trim()) { console.error('Missing ' + key); process.exitCode = 1; }
}
""", cwd=back)
    for path, env in [(back,be),(front,fe)]:
        run('npm','ci','--include=dev',cwd=path,env=env)
        if path == back:
            run('./node_modules/.bin/prisma','generate',cwd=back,env=be)
            if action == 'build':
                run('./node_modules/.bin/prisma','db','push',cwd=back,env=be,stdin=sp.DEVNULL)
        run('npm','run','build',cwd=path,env=env)
    standalone = front/'.next/standalone'
    if (standalone/'server.js').is_file():
        for folder in ['public','.next/static']:
            if (front/folder).is_dir():
                shutil.copytree(front/folder, standalone/folder, dirs_exist_ok=True)
        start = ['.next/standalone/server.js']
    else:
        check((front/'.next/BUILD_ID').is_file(), 'Missing Next.js server build')
        start = ['./node_modules/next/dist/bin/next','--','start','-H','127.0.0.1','-p',str(c['fp'])]
    for role, path, env, cmd, port in [('backend',back,be,['npm','--','start'],c['bp']),
                                      ('frontend',front,fe,start,c['fp'])]:
        name = app+'-'+role
        if sp.run(['pm2','describe',name],stdout=sp.DEVNULL,stderr=sp.DEVNULL).returncode:
            run('pm2','start','--name',name,*cmd,cwd=path,env=env)
        else:
            run('pm2','restart',name,'--update-env',cwd=path,env=env)
        probe(f'http://127.0.0.1:{port}/')
        listeners = output('ss','-Hltn',f'sport = :{port}').splitlines()
        check(listeners and all(line.split()[3] == f'127.0.0.1:{port}' for line in listeners),
              'Bind both apps to IPv4 loopback before publishing.')
    run('pm2','save')

def free_port(first, used):
    for port in range(first, first+1000):
        if port not in used and not output('ss','-Hlt',f'sport = :{port}'):
            return port
    raise SystemExit('No free ports')

def proxy(location, port):
    return f"""
    location {location} {{
        proxy_pass http://127.0.0.1:{port};
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }}
"""

def nginx(c, live, private_files=True):
    api, web, bp = c['api'], c['web'], c['bp']
    cert = '/etc/letsencrypt/live/vps-'+c['app']
    default = 'return 301 https://$host$request_uri;' if live else 'return 404;'
    conf = f"""server {{
    listen 80;
    server_name {api} {web};
    location ^~ /.well-known/acme-challenge/ {{ root /var/www/html; }}
    location / {{ {default} }}
}}
"""
    if live:
        for site, routes in [(api,proxy('/',bp)),(web,proxy('/api/v1/',bp)+proxy('= /ws',bp)+proxy('/',c['fp']))]:
            if private_files:
                upload = proxy('= /api/v1/users/upload-file',bp)
                routes += upload.replace('        proxy_pass', '''        client_max_body_size 501m;
        proxy_request_buffering off;
        proxy_send_timeout 3600s;
        proxy_pass''')
            conf += f"""server {{
    listen 443 ssl;
    server_name {site};
    ssl_certificate {cert}/fullchain.pem;
    ssl_certificate_key {cert}/privkey.pem;
    client_max_body_size 20m;
    access_log off;
    {routes}
}}
"""
    return conf

def upgrade_upload_route(c):
    file = Path('/etc/nginx/conf.d/vps-'+c['app']+'.conf')
    previous = file.read_text()
    if previous == nginx(c, True):
        return
    if previous != nginx(c, True, private_files=False):
        print('Custom Nginx configuration preserved. Check the upload location in both HTTPS server blocks.')
        return
    temp = file.with_suffix('.pending')
    temp.write_text(nginx(c, True))
    temp.replace(file)
    try:
        run('nginx','-t')
        run('systemctl','reload','nginx')
    except sp.CalledProcessError:
        file.write_text(previous)
        raise

def publish(c):
    file = Path('/etc/nginx/conf.d/vps-'+c['app']+'.conf')
    pending, ready = nginx(c,False), nginx(c,True)
    def reload():
        run('nginx','-t')
        run('systemctl','reload','nginx')
    if not file.exists():
        with file.open('x') as f:
            f.write(pending)
    check(file.read_text() in (pending,ready), 'Nginx file was changed. Inspect before resuming.')
    reload()
    run('certbot','certonly','--webroot','-w','/var/www/html','--keep-until-expiring',
        '--cert-name','vps-'+c['app'],'-d',c['api'],'-d',c['web'])
    if file.read_text() == pending:
        temp = file.with_suffix('.pending')
        temp.write_text(ready)
        temp.replace(file)
        try:
            reload()
        except sp.CalledProcessError:
            file.write_text(pending)
            reload()
            raise
    for site in [c['api'],c['web']]:
        probe('https://'+site+'/')

def as_deploy(c, action):
    run('sudo','-Hu','deploy','bash','-c',
        '. "$HOME/.nvm/nvm.sh" && nvm use 22 >/dev/null && exec /usr/bin/python3 -I "$@"',
        'vps',str(Path(__file__).resolve()),'worker',json.dumps(c),action,cwd=HOME)

def main():
    os.umask(0o077)
    if sys.argv[1:2] == ['worker']:
        worker(json.loads(sys.argv[2]), sys.argv[3])
        return
    check(os.getuid()==0, 'Run as root')
    STATE.mkdir(exist_ok=True)
    with (STATE/'lock').open('a') as lock:
        try:
            fcntl.flock(lock, fcntl.LOCK_EX|fcntl.LOCK_NB)
        except BlockingIOError:
            sys.exit('Another deployment is running. Wait for it to finish.')
        deploy_project()

def providers(c):
    c['uploads'] = ask('Photo storage (vps/cloudinary)', 'vps|cloudinary')
    c['mail'] = ask('Outgoing mail (vps/brevo)', 'vps|brevo')
    if c['mail']=='vps':
        run('systemctl','is-active','--quiet','opendkim')
        domain = output('postconf','-h','mydomain')
        check(output('postconf','-h','inet_interfaces')=='loopback-only', 'Review Postfix listener')
        check(output('postconf','-h','smtpd_milters')=='inet:127.0.0.1:8891', 'Review DKIM signing')
        with socket.create_connection(('127.0.0.1',25),timeout=5) as smtp:
            check(smtp.recv(512).startswith(b'220'), 'Postfix SMTP unavailable')
            smtp.sendall(b'QUIT\r\n')
        c['sender'] = ask('Verified sender address at '+domain,r'[a-z0-9][a-z0-9._+-]*@'+re.escape(domain))
    else:
        c.pop('sender',None)

def deploy_project():
    mode = sys.argv[1:] or ['new']
    check(mode in (['new'],['resume'],['rebuild'],['update'],['providers']), 'Use new, resume, update, providers or rebuild')
    app = ask('Project name',r'[a-z0-9][a-z0-9_-]{0,31}')
    file = STATE/(app+'.json')
    def save(step):
        c['step'] = step
        temp = file.with_suffix('.tmp')
        temp.write_text(json.dumps(c))
        temp.replace(file)
    if mode == ['new']:
        check(not file.exists(), 'Project registered. Use resume or rebuild.')
        host = r'(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,63}'
        web, api = ask('Website hostname',host), ask('API hostname',host)
        check(web!=api, 'Use distinct hostnames')
        used = set()
        configs = output('nginx','-T')
        for site in (web,api):
            socket.gethostbyname(site)
            check(not re.search(r'(?m)^\s*server_name\s+[^;]*?(?<!\S)'+re.escape(site)+r'(?=[;\s])',configs),
                  'Hostname already configured')
        for old in STATE.glob('*.json'):
            row = json.loads(old.read_text())
            check(not {row['api'],row['web']} & {api,web}, 'Hostname reserved')
            used.update([row['bp'],row['fp']])
        check(not Path('/etc/nginx/conf.d/vps-'+app+'.conf').exists(), 'Nginx file exists')
        check(not Path('/etc/letsencrypt/live/vps-'+app).exists(), 'Certificate name exists')
        c = dict(app=app,web=web,api=api,bp=free_port(5000,used),fp=free_port(3000,used))
        providers(c)
        as_deploy(c,'prepare')
        save('env')
    else:
        check(file.exists(), 'Unknown project')
        c = json.loads(file.read_text())
    print('Backend port',c['bp'],'Frontend port',c['fp'])
    if mode in (['rebuild'],['update'],['providers']):
        check(c['step']=='done', 'Use resume first')
        if mode==['providers']:
            providers(c)
        run('/etc/cron.daily/mongo-backup')
        if mode==['providers']:
            save('done')
        as_deploy(c,mode[0])
        upgrade_upload_route(c)
        for site in (c['web'],c['api']):
            probe('https://'+site+'/')
        return
    if c['step']=='env':
        as_deploy(c,'env')
        save('database')
    if c['step']=='database':
        print('Enter siteAdmin password first, then your new 40-character project password.')
        run('docker','exec','-it','-e','PROJECT='+app,'mongo-rs','mongosh','admin','-u','siteAdmin','--quiet','--eval',"""
const a=process.env.PROJECT, d=db.getSiblingDB('app_'+a);
if (!db.hello().isWritablePrimary || db.hello().setName!=='rs0') throw Error('Check rs0');
if (d.getUser('user_'+a) || d.getCollectionNames().length) throw Error('Database or user exists');
print('New project password');
const p=passwordPrompt();
if(!/^[A-Za-z0-9]{40}$/.test(p)) throw Error('Use 40 letters and digits');
d.createUser({user:'user_'+a,pwd:p,roles:['readWrite']});
""")
        save('build')
    if c['step']=='build':
        as_deploy(c,'build')
        save('publish')
    if c['step']=='publish':
        publish(c)
        save('done')
    print('Installation complete. Visit https://'+c['web'])

if __name__=='__main__':
    try:
        main()
    except sp.CalledProcessError as e:
        sys.exit('STOP — '+str(e.cmd[0])+' failed. Check the preceding output before retrying.')
VPS_PY
python3 -I -c 'import sys; compile(open(sys.argv[1]).read(),sys.argv[1],"exec")' "$temp/project"
test ! -e /usr/local/bin/vps-project
install -o root -g root -m 755 "$temp/project" /usr/local/bin/vps-project
echo "Installed vps-project"
)
```

Expected result

```text
Installed vps-project
```

---

## STEP 18 — Verify the Deployment Command

```bash
command -v vps-project
```

**Check** — You should see `/usr/local/bin/vps-project`. If you see nothing, do not continue.

---

# PART 5 — FILE STORAGE AND OUTGOING EMAIL

<a id="services"></a>

---

## STEP 19 — Choose Where to Store Photos and Send Email

Choose one row. Save both answers for the deployment prompts.

| What you want | Photo storage | Outgoing mail |
|---|---|---|
| Keep photos here and use Brevo for email | `vps` | `brevo` |
| Keep photos here and send email from this server | `vps` | `vps` |
| Use Cloudinary for photos and Brevo for email | `cloudinary` | `brevo` |
| Use Cloudinary for photos and this server for email | `cloudinary` | `vps` |

**If you already use Brevo**, the first row is the easiest starting point. The two VPS answers mean different things. Choosing VPS photos does not turn on VPS email.

- **VPS photos** — No photo account needed. Anyone with the link can see a public photo. Put personal documents in **My Files**.
- **Cloudinary** — Have your cloud name, API key and API secret ready.
- **Brevo** — Have your SMTP username and SMTP key ready. Verify the sender in `backend/src/shared/emailSender.ts` in your Brevo account. If it is someone else's address, correct it in the reviewed code before deploying.

- **VPS email** — Configure outgoing mail in the next step. No Brevo account is needed.

**Private files always use the VPS.** No additional storage account or bucket setup is required.

Sign in and open **Dashboard → Profile → My Files → Upload file**. Choose one file at a time. Videos, PDFs, audio, Office documents, archives and files without extensions are all accepted. The app keeps the original bytes and name. Only the signed-in owner can list, download or delete a file through the app. A download saves the file without previewing it. The server does not scan files for malware. Open only trusted files.

Each account gets 2 GiB and up to 100 files, with a limit of 500 MiB per upload. The installer sets `VPS_FILES_DIR` to a private folder such as `/home/deploy/uploads/shop/private` even when Cloudinary handles photos. Keep it outside the web root. Never expose the uploads directory with an Nginx alias. Server administrators and backup operators can read stored files. Deleting a file does not remove it from older backups.

**Public photos** — The local photo option accepts JPEG, PNG and WebP up to 5 MiB and 20 megapixels. The app saves a still WebP up to 2048 pixels per side under `/home/deploy/uploads/shop/`. [Why uploaded images are checked](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).

---

## STEP 20 — Configure VPS Email Only If You Chose vps for Mail

**Brevo users** — Leave the mail server settings unchanged. Only run the commands in this step if you chose VPS email. This sets up outgoing email only. It sends verification codes and password reset messages. Keep a separate inbox for replies and failed deliveries. Leave existing MX records in place.

### A. Ask your VPS provider first

- Can this server send mail on outbound TCP port 25?
- Is the public IPv4 address fixed?
- Can I set reverse DNS, also called a PTR record?

If any answer is no, choose **Brevo**. Opening incoming ports or changing the app's port will not fix blocked outgoing email.

### B. Browser · Connect the mail name to the server

Use one domain you control for all apps on this server. Each project can have its own sender address on that domain.

1. In your DNS dashboard add an A record named `mail` pointing to your server's public IPv4 address. Use DNS-only mode.
2. In your VPS dashboard set reverse DNS for that IP to `mail.example.com`, replacing the example with your domain.
3. Wait for both changes to take effect. Check [Google's sender requirements](https://support.google.com/mail/answer/81126?hl=en).

### C. Termius · root · Install the mail tools once

Use this only on a server without existing mail software or signing keys. If you already have a mail setup, keep it and ask its administrator to check compatibility. Keep incoming ports 25, 465, 587 and 8891 closed. Other local processes on this server can send mail, so only run trusted apps.

When asked for **Signing domain**, enter your domain without `mail.`. For **VPS public IPv4**, enter the server IP. If setup stops, check the error before retrying. Keep the existing signing key.

```bash
(
set -eu
read -rp 'Signing domain: ' domain
read -rp 'VPS public IPv4: ' ip
[[ "$domain" =~ ^([a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+[a-z]{2,63}$ ]] || exit 1
python3 -c 'import ipaddress,sys; assert ipaddress.IPv4Address(sys.argv[1]).is_global' "$ip"
host="mail.$domain"
test ! -e /etc/postfix/main.cf && test ! -e /etc/opendkim.conf && test ! -e /etc/opendkim/keys || { echo 'Existing mail setup. Stop.'; exit 1; }
test -z "$(ss -Hltn 'sport = :25 or sport = :8891')" || { echo 'Mail port occupied'; exit 1; }
apt-get update
apt-get install -y dnsutils
dig +short A "$host" | grep -Fxq "$ip" || { echo 'A record mismatch'; exit 1; }
dig +short -x "$ip" | grep -Fixq "$host." || { echo 'PTR mismatch'; exit 1; }
printf '%s\n' "postfix postfix/mailname string $host" 'postfix postfix/main_mailer_type select Local only' | debconf-set-selections
DEBIAN_FRONTEND=noninteractive apt-get install -y postfix opendkim opendkim-tools
install -d -m 750 -o opendkim -g opendkim /etc/opendkim/keys
sudo -u opendkim opendkim-genkey -b 2048 -D /etc/opendkim/keys -d "$domain" -s vps
chmod 600 /etc/opendkim/keys/vps.private
cp -p /etc/opendkim.conf /etc/opendkim.conf.factory
cp -p /etc/postfix/main.cf /etc/postfix/main.cf.factory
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
opendkim -n -x /etc/opendkim.conf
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
ss -Hltn 'sport = :25 or sport = :8891'
echo "DKIM TXT name: vps._domainkey.$domain"
python3 -c 'import re; print("".join(re.findall(r"\"([^\"]*)\"",open("/etc/opendkim/keys/vps.txt").read())))'
echo "SPF for a domain with no existing SPF record: v=spf1 ip4:$ip -all"
)
```

**Check** — You should see only `127.0.0.1:25` and `127.0.0.1:8891` for these two ports. Stop if either is missing or public. Postfix sends the messages and OpenDKIM signs them. Delivery requires the receiving server to support STARTTLS. See the [Postfix](https://www.postfix.org/postconf.5.html) and [OpenDKIM](https://manpages.ubuntu.com/manpages/noble/man5/opendkim.conf.5.html) references.

### D. Browser · Add three DNS records

Use the public values printed in the last box. **Never copy the private key** named `vps.private`. Check whether your DNS dashboard automatically adds the domain.

| Record | DNS name | Value |
|---|---|---|
| TXT | `vps._domainkey` | Full public DKIM value printed above, joined as one logical TXT record |
| TXT | `@` | If SPF exists, insert the VPS `ip4:` mechanism before its final `all` mechanism and preserve other approved senders. Otherwise use the printed record after checking all legitimate senders. |
| TXT | `_dmarc` | Preserve any existing policy. For a new domain start with `v=DMARC1; p=none`, monitor and strengthen after validating all senders. |

Keep one SPF policy and one DMARC policy per name. Wait for your changes to take effect.

### E. Termius · root · Check the records

```bash
(
set -e
domain=$(postconf -h mydomain)
dig +short TXT "$domain"
dig +short TXT "_dmarc.$domain"
opendkim-testkey -d "$domain" -s vps -k /etc/opendkim/keys/vps.private -vvv
postfix status
systemctl is-active opendkim
)
```

**Check** — Look for `key OK`. The SPF and DMARC values should match what you entered. Save a sender address on this signing domain for the mail prompt.

---

# PART 6 — DEPLOY THE BACKEND AND FRONTEND TOGETHER

---

## STEP 21 — Point the Website and API Domains to the VPS

Open the DNS settings where you manage your domain. DNS tells browsers which server to visit. Choose **Add record** twice. For the example domain `example.com`, fill in these rows.

| Type | Name or host | Value or target |
|---|---|---|
| A | `shop` | Your VPS public IPv4 address |
| A | `api.shop` | The same IPv4 address |

Save both records. Use **DNS only** if your provider offers a proxy switch. If it adds your domain automatically, enter just the short names shown above. Otherwise enter the full addresses. Use unused names with no conflicting IPv6 records, sites or certificates.

**Termius · root** — Paste this check. When prompted, enter the full website address and then the full API address. Leave off `https://` and any slash.

```bash
(
for label in Website API; do
  read -rp "$label hostname: " name
  getent ahostsv4 "$name" | awk '{print $1}' | sort -u
done
)
```

**Check** — Both names must show your VPS IP address. If the new records have not appeared yet, wait and repeat this check.

---

## STEP 22 — Get the Reviewed GitHub Version on Your Computer

Switch to **your own computer**. Open the project folder in your editor and open a terminal there. Use Bash or the Mac terminal. You need Git, Node.js and `shasum`.

The next box prints a line that identifies the exact code you reviewed. The VPS checks this line against GitHub before it runs the app.

- **One repository** — Run the box once in the folder that contains both `backend` and `frontend`.
- **Two repositories** — Run it in the backend repository, then in the frontend repository. Label the two results so you can paste the backend one first.

Use a clean, trusted copy of the published `main` branch. Check the GitHub owner, branch, changes and workflow results. For other projects, review the code and dependencies too. The helper verifies the starter's local scanner. A matching version alone cannot tell you whether the code is safe.

```bash
(
set -eu
test "$(git branch --show-current)" = main
test -z "$(git status --porcelain)"
url=$(git remote get-url origin)
case "$url" in
  git@github.com:*) slug=${url#git@github.com:} ;;
  https://github.com/*) slug=${url#https://github.com/} ;;
  *) echo 'Unexpected GitHub URL'; exit 1 ;;
esac
slug=${slug%.git}
printf '%s\n' "$slug" | grep -Eq '^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$'
guard=.github/scripts/github-malware-guard.mjs
if test -f "$guard" || test -f backend/src/shared/prisma.ts || test -f .github/workflows/repository-malware-scan.yml; then
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/guard.mjs"; rmdir "$tmp"' EXIT
  git show "HEAD:$guard" > "$tmp/guard.mjs"
  pin=$(shasum -a 256 "$tmp/guard.mjs" | cut -d' ' -f1)
  git show HEAD:.github/workflows/repository-malware-scan.yml | grep -F "$pin " | grep -Fq '"$scanner"'
  node "$tmp/guard.mjs" scan HEAD
  node "$tmp/guard.mjs" worktree
fi
printf '%s@%s\n' "$slug" "$(git rev-parse HEAD)"
)
```

**Copy only the last line.** It looks like `owner/shop@` followed by 40 characters. Use your own result. If no such line appears, stop. Check the branch, unpublished edits and scanner results without deleting any work.

---

## STEP 23 — Run the Deployment Command in Termius

Return to Termius. Run this command **once**.

```bash
vps-project
```

Answer one question at a time. Press **Enter** after each answer.

| When it asks for… | What to type |
|---|---|
| Project name | `shop` or your own short name. Use lowercase letters, digits, hyphens or underscores. Start with a letter or digit. Maximum 32 characters. |
| Website hostname | Your first full address, such as `shop.example.com` |
| API hostname | Your second full address, such as `api.shop.example.com` |
| Photo storage | The first answer from your chosen row |
| Outgoing mail | The second answer from your chosen row |
| Verified sender, if asked | Your sender address on the domain you set up for VPS mail |
| Full project or backend | Paste the whole line from your computer for the combined project or backend |
| Frontend, if asked | Paste the second line from your computer |
| SSH passphrase, if asked | The passphrase saved in your password manager |

---

## STEP 24 — Check the Backend and Frontend .env Files

The installer checks each app separately. This starter already includes both `.env` settings files, so you will usually skip this step.

| What you see | What to do |
|---|---|
| `uses tracked .env` | Wait. The installer keeps the file from GitHub. |
| `keeps existing untracked .env` | Wait. The installer keeps the file already on the server. |
| Nano opens with blank settings | Fill in the settings you use. Keep every key name. |
| A tracked file is missing or keys are duplicated | Stop and fix the reviewed configuration. |

For the **frontend**, keep all five key names. The installer supplies their values. For the **backend**, enter the values you need after each `=` sign.

| Purpose | Values you supply |
|---|---|
| Account security | Generate three different long random values in your password manager for `JWT_SECRET`, `REFRESH_TOKEN_SECRET` and `RESET_PASS_TOKEN`. |
| Session settings | Use your project's approved values for `EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN`, `RESET_PASS_TOKEN_EXPIRES_IN` and `BCRYPT_SALT_ROUNDS`. |
| Support | A monitored inbox in `EMAIL` |
| Cloudinary, if selected | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| Brevo, if selected | `BREVO_SMTP_USER`, `BREVO_SMTP_PASS` |
| Other enabled integrations | Their own production keys, such as the Google or Facebook sign-in credentials |

The installer supplies the database connection, ports, production settings, website address, password reset link and sign-in callback addresses. Leave unused provider values blank. Never put private keys in the frontend.

**Save and close** — Press **Ctrl+O** (the letter O), **Enter**, then **Ctrl+X**. If a second file opens, do the same for that app.

---

## STEP 25 — Enter the Database Passwords and Enable HTTPS

**Database passwords come next.** For `shop`, enter these in order.

| Prompt | Password to use |
|---|---|
| MongoDB administrator login | `siteAdmin` |
| New project password | `shop database` |
| Repeat the 40-character project database password | The same `shop database` password again |

Let the installer finish. It creates a database, builds the two apps, starts them and connects your addresses. If Certbot asks, enter a working email address and review its terms.

**Check** — Wait for **Installation complete. Visit https://…**. Open that link.

For `shop`, the installer creates `app_shop` and `user_shop`, builds both apps, starts `shop-backend` and `shop-frontend` in PM2, then configures Nginx and HTTPS. You do not need to run separate build commands.

---

# PART 7 — VERIFY THE DEPLOYMENT

---

## STEP 26 — Test the Website, Sign-In and File Uploads

**Browser** — Use a test account. Tick each box before inviting users.

- [ ] Open both `https://` addresses. The website loads and the API says the server is running.
- [ ] Register, receive the email code, sign out and sign back in.
- [ ] Reset the password by email and sign in with the new password.
- [ ] Upload a profile photo. Check that its public link opens in a private browser window.
- [ ] Open **Dashboard → Profile → My Files**. Upload a PDF and a video over 20 MiB. Download them. A second account must not see either file.

**Private settings** — VPS settings override development values. For `shop`, keep `/home/deploy/.config/vps-project/shop.json`, `/var/lib/vps-project/shop.json`, logs and saved PM2 settings private. Anyone who can read a repository can read secrets committed to it.

**Extra checks** — If your site uses live updates, look for a WebSocket connection at `/ws` with HTTP 101. Browser API calls should use the website's `/api/v1/` path. Register the website's `/api/v1/auth/google/callback` or `/api/v1/auth/facebook/callback` with any sign-in providers you use. VPS mode skips the default development administrator. Create an administrator through your approved account process if needed.

---

## STEP 27 — Confirm Email Delivery

**Brevo** — Check the inbox and the delivery log for your test account. Confirm the sender address and complete a password reset. The Postfix commands below apply only to VPS email.

**VPS email**

Request one verification code and one password reset for your own test account. Check that they arrive before they expire. In the email's original headers, check that SPF, DKIM and DMARC all pass. Complete the password reset.

**Termius · root** — Check the outgoing queue and logs privately.

```bash
postqueue -p
journalctl --since '15 minutes ago' -t postfix/smtp -t postfix/smtpd -t opendkim --no-pager
```

A message ID means the server accepted the message. Check the inbox too. If mail times out, check outbound port 25. If mail is rejected, check the DNS records, signing service and IP reputation. Watch for delayed codes, handle bounced messages and limit repeated email requests. If delivery stays unreliable, switch to a configured Brevo account with `vps-project providers`. Messages already queued may still be delivered.

---

## STEP 28 — Test HTTPS Renewal, PM2 and the Upload Backup

**Termius · root** — Check automatic HTTPS renewal and the two running apps.

```bash
certbot renew --dry-run &&
sudo -iu deploy bash -c '. ~/.nvm/nvm.sh && pm2 list'
```

**Check** — Renewal should succeed. Look for `shop-backend` and `shop-frontend` with status `online`.

After your first private file upload, run the backup and check the available space.

```bash
/etc/cron.daily/vps-uploads && ls -lh /var/backups/vps-uploads
du -sh /home/deploy/uploads/*
df -h /home/deploy
```

**Check** — Look for a completed `.tar.gz` archive. Test restoring files and database records on a separate test server. Keep encrypted copies off the VPS.

---

# 🎉 DEPLOYMENT COMPLETE

Your website and API should now open over HTTPS. Once all checks pass, you can close Termius. PM2 keeps the apps running.

---

# PART 8 — UPDATE THE BACKEND, FRONTEND OR BOTH

**Termius · root** — Pick one row. For changes to a live website, choose a quiet time, record the installed versions and take a server snapshot. Both apps rebuild in place and may be temporarily unavailable.

---

## STEP 29 — Record the Installed Version and Back Up Your Files

Run as `root`. Enter the existing project name when asked.

```bash
(
set -e
read -rp 'Project name: ' app
[[ "$app" =~ ^[a-z0-9][a-z0-9_-]{0,31}$ ]] || exit 1
cd "/home/deploy/projects/$app"
for role in backend frontend; do
  printf '%s ' "$role"
  sudo -Hu deploy git -C "$PWD/$role" rev-parse HEAD
done
/etc/cron.daily/vps-uploads
df -h /home/deploy
)
```

Save both version numbers. The update command also runs the database backup before rebuilding.

---

## STEP 30 — Check the New Version on Your Computer

Switch to **your own computer**. Open the project folder in your editor and open a terminal there. Use Bash or the Mac terminal. You need Git, Node.js and `shasum`.

The next box prints a line that identifies the exact code you reviewed. The VPS checks this line against GitHub before it runs the app.

- **One repository** — Run the box once in the folder that contains both `backend` and `frontend`.
- **Two repositories** — Run it in each repository that changed. Label the two results so you can paste the backend one first.

Use a clean, trusted copy of the published `main` branch. Check the GitHub owner, branch, changes and workflow results. For other projects, review the code and dependencies too. The helper verifies the starter's local scanner. A matching version alone cannot tell you whether the code is safe.

```bash
(
set -eu
test "$(git branch --show-current)" = main
test -z "$(git status --porcelain)"
url=$(git remote get-url origin)
case "$url" in
  git@github.com:*) slug=${url#git@github.com:} ;;
  https://github.com/*) slug=${url#https://github.com/} ;;
  *) echo 'Unexpected GitHub URL'; exit 1 ;;
esac
slug=${slug%.git}
printf '%s\n' "$slug" | grep -Eq '^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$'
guard=.github/scripts/github-malware-guard.mjs
if test -f "$guard" || test -f backend/src/shared/prisma.ts || test -f .github/workflows/repository-malware-scan.yml; then
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/guard.mjs"; rmdir "$tmp"' EXIT
  git show "HEAD:$guard" > "$tmp/guard.mjs"
  pin=$(shasum -a 256 "$tmp/guard.mjs" | cut -d' ' -f1)
  git show HEAD:.github/workflows/repository-malware-scan.yml | grep -F "$pin " | grep -Fq '"$scanner"'
  node "$tmp/guard.mjs" scan HEAD
  node "$tmp/guard.mjs" worktree
fi
printf '%s@%s\n' "$slug" "$(git rev-parse HEAD)"
)
```

**Copy only the last line.** It looks like `owner/shop@` followed by 40 characters. Use your own result. If no such line appears, stop. Check the branch, unpublished edits and scanner results without deleting any work.

---

## STEP 31 — Publish the Reviewed Update

In Termius, run as `root`.

```bash
vps-project update
```

Enter the project name. Check the repository printed above each question.

| What changed | First prompt | Second prompt |
|---|---|---|
| One repository, any app | Paste the combined version line | No second prompt |
| Backend repository only | Paste the backend line | Press Enter |
| Frontend repository only | Press Enter | Paste the frontend line |
| Both separate repositories | Paste the backend line | Paste the frontend line |

The update stops if the new version changes an environment file or Prisma schema, or if the installed commit is outside the new history. Review those changes separately. Never reset a database to clear an error.

After the rebuild, check both processes.

```bash
sudo -iu deploy bash -c '. ~/.nvm/nvm.sh && pm2 list'
```

Both should say `online`. Open your website and test the changed feature.

---

# PART 9 — SPECIAL UPDATES

## Rebuild the Installed Code

Use this after correcting an existing server setting. It keeps the installed Git version. Enter your project name when asked.

```bash
vps-project rebuild
```

## Change Storage or Email Providers

Prepare your new credentials or local mail service first. Run as `root`.

```bash
vps-project providers
```

1. Enter the project name.
2. Choose `vps` or `cloudinary` for photos.
3. Choose `vps` or `brevo` for email.
4. For VPS mail, enter a sender on the signing domain.
5. Wait for both apps to restart. Test a photo and a password reset.

Existing files stay where they are. Keep old photo links available. Previously queued messages may still be sent.

## Enable Large Uploads on an Existing Site

For an existing installation, use the current installer, then run `vps-project update` with the reviewed code revision. The command adds a larger request limit to the file upload endpoint on both domains if the Nginx configuration still matches the previous template. If you customized Nginx, apply the same location manually in both HTTPS servers and test with `nginx -t` before reloading. If the app already has the new code, use `vps-project rebuild`.

For custom Nginx sites, copy the existing backend proxy location and its headers into a new exact-match location named `location = /api/v1/users/upload-file`. Inside that location use `client_max_body_size 501m;`, `proxy_request_buffering off;` and `proxy_send_timeout 3600s;`. Keep the normal limit on other requests. The extra MiB covers multipart form data.

After any manual Nginx change, test the configuration before reloading.

```bash
nginx -t && systemctl reload nginx
```

Test with a video larger than 20 MiB and smaller than 500 MiB.

## Test Uploads Locally Without Deploying

**Computer · Optional local development** — From the project root with Node 22, start the backend with a private folder for this session. Use a different folder for each project. Start the website with `npm run dev:frontend` in a second terminal. No environment file edits are needed.

```bash
VPS_FILES_DIR="$HOME/.local/share/shop/private" npm run dev:backend
```

---

# PART 10 — TROUBLESHOOTING AND RECOVERY

## Continue an Interrupted First Deployment

Reconnect as `root`. If the installer saved the project, run the following command and enter the same project name.

```bash
vps-project resume
```

If you see `Unknown project`, check both directories before retrying.

```bash
ls -la /var/lib/vps-project /home/deploy/projects
```

Only start a new installation if the project folder and registration are both absent. If only one exists, inspect the previous error. Keep existing data.

## Common Errors

**First, check where you are.** In Termius run `whoami`. Use `root` for the commands in this table. If the answer is `deploy`, type `exit` once and check again.

| What happened? | What to do |
|---|---|
| I lost the connection during setup | Reconnect. During server setup, check what finished before repeating anything. For a registered project, use `vps-project resume`. |
| The project already exists | Use `vps-project resume` for an unfinished first install. Use `vps-project update` for a running website. Keep its folder. |
| GitHub rejected the key or version | Repeat the GitHub test as deploy and verify the reviewed main commit on your computer. Only restart a new install if both the project folder and its registration are absent. |
| The database user already exists | Stop and verify who owns that database. Never delete the user, storage or key to retry. |
| The website shows 502 | Check the two apps with `pm2 list` as deploy. Read the logs below. Run `ss -lnt` to see the local ports. Keep those ports private. |
| HTTPS failed | Check both DNS records, ports 80 and 443, then run `nginx -t && certbot certificates`. |
| MongoDB stopped | Run `docker ps -a --filter name=mongo-rs`. If stopped, run `docker start mongo-rs`, then check the primary status with the MongoDB commands below. |
| A build failed | Run `free -h && df -h && docker stats --no-stream`. Check both installed code versions before rebuilding a failed update. |
| Large uploads fail | Check the 500 MiB file limit, account quota, disk space and Nginx upload location. |
| A change of provider failed | Correct the settings and run `vps-project providers` again. |
| Email is missing | Check Brevo's delivery logs or run `postqueue -p` for VPS mail. |

### Read logs or correct a typing mistake

**Termius · root** — Switch to the app account.

```bash
sudo -iu deploy
```

**Termius · deploy** — Enter your project name. Check the printed folder before continuing.

```bash
read -rp 'Project name: ' APP
cd "$HOME/projects/${APP:?}" && pwd
```

| Task | Command |
|---|---|
| Check backend logs | `pm2 logs "$APP-backend" --lines 30 --nostream` |
| Check frontend logs | `pm2 logs "$APP-frontend" --lines 30 --nostream` |
| Correct an unfinished template | `nano backend/.env` or `nano frontend/.env` |
| Correct a mistyped database password in the private URI | `nano "$HOME/.config/vps-project/$APP.json"` |
| Return to root | `exit` |

Keep logs private. Changes to tracked settings on the VPS block automatic updates. Use the reviewed source workflow for those files. Avoid running Prisma manually against a development database address. After correcting a form, return to root and run `vps-project resume` for an unfinished installation or `vps-project rebuild` for an installed site.

## Useful MongoDB Commands

Run as `root`. These commands show the container status, check whether MongoDB accepts writes and display the latest logs.

```bash
docker ps -a --filter name=mongo-rs
docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'
docker logs --tail 30 mongo-rs
```

Expect a running container and `true`. If the check fails, keep the logs private. Do not recreate the volumes, key or replica set.

---

# PART 11 — CHECK BACKUPS AND MOVE EXISTING DATA

## Run Both Backups Now

Run as `root` after at least one private upload.

```bash
/etc/cron.daily/mongo-backup &&
/etc/cron.daily/vps-uploads &&
ls -lh /var/backups/mongo /var/backups/vps-uploads
```

Check for a recent `.gz` database archive and a `.tar.gz` upload archive. Both should be larger than zero. A `.partial` file is incomplete.

## Check the Latest Archives

```bash
(
set -e
db=$(find /var/backups/mongo -name 'rs0-*.gz' -type f | sort | tail -1)
files=$(find /var/backups/vps-uploads -name 'uploads-*.tar.gz' -type f | sort | tail -1)
test -n "$db" && test -n "$files" || { echo 'Missing backup'; exit 1; }
gzip -t "$db"
tar -tzf "$files" >/dev/null
echo 'Both archives passed the format check'
)
```

This checks the archive formats. Verify the actual data by restoring on a separate test server. Keep encrypted copies off the VPS. Save private settings separately and include any photos stored with Cloudinary.

## Move an Existing Database and Uploaded Files

The new-project command expects an empty database. Changing a database address does not copy your users or files.

1. Back up the original database, uploads and settings. Test a restore on a separate database before changing anything live.
2. Pause writes and background jobs. Export only this project's collections and indexes with compatible MongoDB tools. Leave unrelated databases and system users alone.
3. Restore the data and uploads. Keep filenames, project folders and public links. Check record counts, indexes, credentials and private file access.
4. Test sign-in, reads, writes and downloads before switching traffic. Keep the old service available. Check for new changes on both sides before switching back.

---

# PART 12 — DEPLOY ANOTHER PROJECT

You can reuse the same VPS, MongoDB, PM2, GitHub key and deployment command. Check that the key can read the new repositories.

Example for a second website

| Question | Answer |
|---|---|
| Project name | `food` |
| Website hostname | `food.example.com` |
| API hostname | `api.food.example.com` |
| Photo storage | `vps` |
| Outgoing mail | `brevo` |
| Database created automatically | `app_food` |

1. Save a new 40-character database password containing only letters and digits.
2. Create two DNS A records for `food` and `api.food` pointing to the VPS.
3. Confirm both addresses resolve to the VPS IP in Termius.

```bash
(
for label in Website API; do
  read -rp "$label hostname: " name
  getent ahostsv4 "$name" | awk '{print $1}' | sort -u
done
)
```

## Get the New Project Version

Switch to **your own computer**. Open the project folder in your editor and open a terminal there. Use Bash or the Mac terminal. You need Git, Node.js and `shasum`.

The next box prints a line that identifies the exact code you reviewed. The VPS checks this line against GitHub before it runs the app.

- **One repository** — Run the box once in the folder that contains both `backend` and `frontend`.
- **Two repositories** — Run it in the backend repository, then in the frontend repository. Label the two results so you can paste the backend one first.

Use a clean, trusted copy of the published `main` branch. Check the GitHub owner, branch, changes and workflow results. For other projects, review the code and dependencies too. The helper verifies the starter's local scanner. A matching version alone cannot tell you whether the code is safe.

```bash
(
set -eu
test "$(git branch --show-current)" = main
test -z "$(git status --porcelain)"
url=$(git remote get-url origin)
case "$url" in
  git@github.com:*) slug=${url#git@github.com:} ;;
  https://github.com/*) slug=${url#https://github.com/} ;;
  *) echo 'Unexpected GitHub URL'; exit 1 ;;
esac
slug=${slug%.git}
printf '%s\n' "$slug" | grep -Eq '^[A-Za-z0-9_-]+/[A-Za-z0-9_.-]+$'
guard=.github/scripts/github-malware-guard.mjs
if test -f "$guard" || test -f backend/src/shared/prisma.ts || test -f .github/workflows/repository-malware-scan.yml; then
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/guard.mjs"; rmdir "$tmp"' EXIT
  git show "HEAD:$guard" > "$tmp/guard.mjs"
  pin=$(shasum -a 256 "$tmp/guard.mjs" | cut -d' ' -f1)
  git show HEAD:.github/workflows/repository-malware-scan.yml | grep -F "$pin " | grep -Fq '"$scanner"'
  node "$tmp/guard.mjs" scan HEAD
  node "$tmp/guard.mjs" worktree
fi
printf '%s@%s\n' "$slug" "$(git rev-parse HEAD)"
)
```

**Copy only the last line.** It looks like `owner/shop@` followed by 40 characters. Use your own result. If no such line appears, stop. Check the branch, unpublished edits and scanner results without deleting any work.

In Termius as `root`, run the same command once.

```bash
vps-project
```

Enter the new project name, both hostnames and the two service choices. Paste the reviewed version line for the whole project or backend first. Supply the frontend line only if requested.

If Nano opens, fill in the new project's settings. Save with **Ctrl + O**, **Enter**, **Ctrl + X**. Use the existing `siteAdmin` password, then enter the new project password twice.

Wait for `Installation complete`. Check both HTTPS addresses, sign in, send a test email and upload a private file. Confirm that the first website still works.

---

# QUICK REFERENCE

| I want to… | Run this |
|---|---|
| Add another website | `vps-project` |
| Publish a reviewed update | `vps-project update` |
| Rebuild the installed code | `vps-project rebuild` |
| Change photo or email services | `vps-project providers` |
| Continue a first install that stopped | `vps-project resume` |
| Back up all databases now | `/etc/cron.daily/mongo-backup` |
| Back up local files now | `/etc/cron.daily/vps-uploads` |

---

# END OF GUIDE
