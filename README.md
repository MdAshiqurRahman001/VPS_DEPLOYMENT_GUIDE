# 🚀 VPS Deployment Guide Using Termius

Put your website online, step by step. You need no server experience.

Ubuntu 24.04 | Node.js | Express.js | Prisma | MongoDB | Next.js | PM2 | Nginx | HTTPS

---

# Table of Contents

| Part | What you do | When |
|---|---|---|
| Part 1 · Steps 1–6 | Prepare the server | Once per server |
| Part 2 · Steps 7–8 | Install the database and daily backups | Once per server |
| Part 3 · Step 9 | Install the deployment command | Once per server |
| Part 4 · Steps 10–13 | Put your website online | Once per website |
| Part 5 · Steps 14–16 | Check that everything works | Once per website |
| Part 6 | Publish a new version | Every update |
| Part 7 | Add another website | When needed |
| Part 8 | Fix a problem | When needed |
| Part 9 | Restore a backup | When needed |
| Part 10 | Extra options | Only if you want them |

**New website? Follow Parts 1 to 5 in order.** Ignore the rest for now.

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

1. Copy **one whole box** at a time. Use the copy button if you see one.
2. Paste it into Termius and press **Enter**.
3. Wait. Some boxes take a few minutes.
4. Look at the last line. **If it starts with `OK`, go to the next step.**
5. **No `OK`? Stop.** Do not continue. Read the message, then open [Part 8](#part-8--fix-a-problem).

Good to know:

- You are always the `root` user. Your prompt looks like `root@server:~#`.
- Passwords stay invisible while you type. That is normal.
- If you lose the connection, reconnect and paste the same box again. The setup boxes are safe to repeat.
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
for try in {1..10}; do apt-get update && break; sleep 10; done
apt-get -y -o DPkg::Lock::Timeout=600 -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold upgrade
echo 'OK — updated. The server restarts now'
reboot
)
```

Termius disconnects. **Wait one minute, then connect again.**

---

## STEP 3 — Install the Programs

```bash
(
set -e
export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a
for try in {1..10}; do apt-get update && break; sleep 10; done
apt-get -y -o DPkg::Lock::Timeout=600 install python3 ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot ufw docker.io openssl
systemctl enable --now nginx cron docker certbot.timer
[ "$(docker version --format '{{.Server.Version}}' | cut -d. -f1)" -ge 28 ] || { echo 'STOP: Docker is older than version 28'; exit 1; }
if [ -z "$(swapon --show)" ]; then
  fallocate -l 2G /swapfile
  chmod 600 /swapfile
  mkswap /swapfile
  swapon /swapfile
  grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi
echo 'OK — programs installed'
)
```

---

## STEP 4 — Turn On the Firewall

**In your VPS provider's website:** if it has a firewall page, allow TCP ports **22**, **80** and **443**. If you connect on another SSH port, allow that instead of 22.

**In Termius:**

```bash
(
set -e
mkdir -p /run/sshd
ports=$(sshd -T | awk '/^port / {print $2}')
for port in $ports ${SSH_CONNECTION##* } 80 443; do ufw allow "$port/tcp"; done
ufw --force enable
ufw status
echo 'OK — firewall is on'
)
```

**Check:** keep this window open and connect to the server in a **second** Termius tab. If that works, continue. If it does not, type `ufw disable` in the first window.

---

## STEP 5 — Install Node.js

This creates a separate user called `deploy` that runs your websites. You never need to log in as that user.

```bash
(
set -e
id deploy >/dev/null 2>&1 || adduser --disabled-password --gecos "" deploy
cd /home/deploy
sudo -Hu deploy bash -c '
set -e
[ -s ~/.nvm/nvm.sh ] || git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
. ~/.nvm/nvm.sh
nvm install 22
nvm alias default 22
npm install -g pm2@6
install -d -m 700 ~/.ssh ~/projects
'
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
echo 'OK — Node.js is ready'
)
```

---

## STEP 6 — Connect the Server to GitHub

**1. Create a key.** The server asks for a passphrase **twice**. Invent one and save it in your password manager. You will type it each time you publish.

```bash
(
set -e
cd /home/deploy
key=/home/deploy/.ssh/id_ed25519
[ -f "$key" ] || sudo -Hu deploy ssh-keygen -t ed25519 -f "$key" -C production-vps
echo 'github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl' | sudo -Hu deploy tee /home/deploy/.ssh/known_hosts >/dev/null
echo
echo 'Copy the next line:'
cat "$key.pub"
echo 'OK — key created'
)
```

**2. Give the key to GitHub.** Copy the whole line that starts with `ssh-ed25519`.

1. Open [github.com/settings/keys](https://github.com/settings/keys) in your browser.
2. Click **New SSH key**.
3. Enter the title `My VPS`, paste the line and click **Add SSH key**.

**3. Test it.** Type your passphrase when asked.

```bash
(
cd /home/deploy
if sudo -Hu deploy ssh -T git@github.com 2>&1 | tee /dev/stderr | grep -q 'successfully authenticated'; then
  echo 'OK — GitHub accepts this server'
else
  echo 'STOP: GitHub did not accept the key. Repeat part 2 of this step'
fi
)
```

---

# PART 2 — INSTALL THE DATABASE

---

## STEP 7 — Install MongoDB

One box does everything. It creates the database passwords for you and stores them on the server, where only root can read them. You never type them.

```bash
(
set -euo pipefail
umask 077
docker pull mongo:8.0
docker network inspect mongo-private >/dev/null 2>&1 || docker network create mongo-private
if ! docker container inspect mongo-rs >/dev/null 2>&1; then
  docker volume create mongo-data
  docker volume create mongo-config
  docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -ec '
    if [ ! -e /data/configdb/rs.key ]; then
      [ ! -e /data/db/WiredTiger ] || { echo "STOP: found an older database without its key"; exit 1; }
      openssl rand -base64 512 > /data/configdb/rs.key
    fi
    chmod 400 /data/configdb/rs.key
    chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
  docker run -d --restart unless-stopped --name mongo-rs --network mongo-private -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
fi
docker start mongo-rs >/dev/null
[ "$(docker port mongo-rs 27017)" = 127.0.0.1:27017 ] || { echo 'STOP: the database port is not private'; exit 1; }
for name in admin backup; do
  file=/root/mongo-$name.yml
  [ -s "$file" ] || printf 'password: "%s"\n' "$(openssl rand -hex 20)" > "$file"
done
export ADMIN_PW=$(cut -d'"' -f2 /root/mongo-admin.yml) BACKUP_PW=$(cut -d'"' -f2 /root/mongo-backup.yml)
echo 'Waiting for MongoDB...'
for try in {1..45}; do
  docker exec mongo-rs mongosh --quiet --eval 'db.runCommand({ping:1}).ok' 2>/dev/null | grep -qx 1 && break
  sleep 2
done
docker exec -e ADMIN_PW -e BACKUP_PW mongo-rs mongosh admin --quiet --norc --eval '
if (!db.hello().setName) rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]});
for (let i=0; i<60 && !db.hello().isWritablePrimary; i++) sleep(1000);
let known=false;
try { db.auth("siteAdmin",process.env.ADMIN_PW); known=true; } catch (e) {}
if (!known) {
  db.createUser({user:"siteAdmin",pwd:process.env.ADMIN_PW,roles:["root"]});
  db.auth("siteAdmin",process.env.ADMIN_PW);
}
if (!db.getUser("dailyBackup")) db.createUser({user:"dailyBackup",pwd:process.env.BACKUP_PW,roles:["backup"]});
if (!db.hello().isWritablePrimary) throw Error("MongoDB is not ready");
print("Database ready");
'
echo 'OK — MongoDB is running'
)
```

**Never delete** `/root/mongo-admin.yml`, `/root/mongo-backup.yml` or the Docker volumes `mongo-data` and `mongo-config`.

---

## STEP 8 — Turn On Daily Backups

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

# PART 3 — INSTALL THE DEPLOYMENT COMMAND

---

## STEP 9 — Install vps-project

This installs a command named `vps-project`. It downloads, builds and starts your website for you.

The box is long. Copy **all of it**, from the first `(` to the last `)`. Nothing is deployed yet.

```bash
(
set -eu
install -d -m 755 /var/www/html /etc/letsencrypt/renewal-hooks/deploy
printf '%s\n' '#!/bin/sh' 'nginx -t && systemctl reload nginx' > /etc/letsencrypt/renewal-hooks/deploy/vps-nginx
chmod 755 /etc/letsencrypt/renewal-hooks/deploy/vps-nginx
temp=$(mktemp -d)
trap 'rm -rf "$temp"' EXIT
cat > "$temp/project" <<'VPS_PY'
#!/usr/bin/python3 -I
import fcntl, getpass, json, os, re, secrets, shutil, socket, subprocess as sp, sys, tempfile, time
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
    password = secrets.token_hex(20)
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
        special = [p for p in paths if p.endswith('schema.prisma') or
                   (Path(p).name.startswith('.env') and not p.endswith('.example'))]
        if special:
            print('This update changes settings or the database structure:', *special, sep='\n  ')
            check(input('Type yes if you made these changes: ').strip() == 'yes', 'Update cancelled. Nothing changed.')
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
    if action == 'status':
        run('pm2','list')
        return
    if action == 'logs':
        for role in KEYS:
            run('pm2','logs',app+'-'+role,'--lines','40','--nostream')
        return
    if action == 'configure':
        private.parent.mkdir(parents=True, exist_ok=True)
        if not private.exists():
            configure(c, private)
        return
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
    check(private.is_file(), 'Private settings missing: '+str(private))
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
""", cwd=back, env=be)
    for path, env in [(back,be),(front,fe)]:
        run('npm','ci','--include=dev',cwd=path,env=env)
        if path == back:
            run('./node_modules/.bin/prisma','generate',cwd=back,env=be)
            if action in ('build','update'):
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

def mongo(script, **values):
    file = Path('/root/mongo-admin.yml')
    check(file.is_file(), 'Set up MongoDB first. /root/mongo-admin.yml is missing.')
    values['ADMIN_PW'] = re.search('"(.+)"', file.read_text())[1]
    flags = [x for key in values for x in ('-e', key)]
    run('docker','exec',*flags,'mongo-rs','mongosh','--quiet','--norc','--eval',
        "db.getSiblingDB('admin').auth('siteAdmin',process.env.ADMIN_PW);"+script,
        env=dict(os.environ, **values))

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
    check(mode[0] in ('new','resume','update','rebuild','providers','admin','status','logs') and len(mode)==1,
          'Use resume, update, rebuild, providers, admin, status or logs')
    app = ask('Project name',r'[a-z0-9][a-z0-9_-]{0,31}')
    file = STATE/(app+'.json')
    def save(step):
        c['step'] = step
        temp = file.with_suffix('.tmp')
        temp.write_text(json.dumps(c))
        temp.replace(file)
    if mode == ['new']:
        check(not file.exists(), 'This project already exists. Use vps-project resume or vps-project update.')
        check(Path('/root/mongo-admin.yml').is_file(), 'Set up MongoDB first.')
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
    if mode in (['status'],['logs']):
        as_deploy(c,mode[0])
        return
    if mode==['admin']:
        email = ask('Email of the account to make admin',r'[^\s@]+@[^\s@]+')
        mongo("""
const r=db.getSiblingDB('app_'+process.env.PROJECT).users.updateOne(
  {email:process.env.EMAIL,emailVerified:true},{$set:{role:'ADMIN',isApproved:true}});
if(!r.matchedCount) throw Error('No verified account uses that email. Sign up on the website first.');
print('Done. Sign out and sign in again.');
""", PROJECT=app, EMAIL=email)
        return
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
        as_deploy(c,'configure')
        settings = json.loads((HOME/'.config/vps-project'/(app+'.json')).read_text())
        password = re.search(':([A-Za-z0-9]{40})@', settings['backend']['DATABASE_URL'])[1]
        mongo("""
const a=process.env.PROJECT, d=db.getSiblingDB('app_'+a), u='user_'+a, p=process.env.APP_PW;
if (!db.hello().isWritablePrimary || db.hello().setName!=='rs0') throw Error('Check rs0');
if (d.getCollectionNames().length) throw Error('This database already has data. Nothing changed.');
if (d.getUser(u)) d.changeUserPassword(u,p);
else d.createUser({user:u,pwd:p,roles:['readWrite']});
print('Database ready');
""", PROJECT=app, APP_PW=password)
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
        sys.exit('STOP — '+str(e.cmd[0])+' failed. Read the lines above, then see Fix a problem in the guide.')
VPS_PY
python3 -I -c 'import sys; compile(open(sys.argv[1]).read(),sys.argv[1],"exec")' "$temp/project"
install -o root -g root -m 755 "$temp/project" /usr/local/bin/vps-project
echo 'OK — vps-project is installed'
)
```

---

# ✅ SERVER READY

You never need to repeat Parts 1 to 3 on this server.

---

# PART 4 — PUT YOUR WEBSITE ONLINE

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

Then check them. Type each full address without `https://`.

```bash
(
ip=$(curl -4fsS https://checkip.amazonaws.com) || exit 1
echo "This server: $ip"
good=yes
for label in Website API; do
  read -rp "$label address: " name
  found=$(getent ahostsv4 "$name" | awk '{print $1}' | sort -u | xargs)
  six=$(getent ahostsv6 "$name" | awk '$1 !~ /^::ffff:/ {print $1}' | sort -u | xargs)
  echo "$name -> ${found:-nothing yet} $six"
  [ "$found" = "$ip" ] && [ -z "$six" ] || good=no
done
if [ "$good" = yes ]; then echo 'OK — both addresses point here'; else echo 'WAIT: not ready. Check the records, wait 10 minutes and paste this box again'; fi
)
```

DNS changes usually take a few minutes, sometimes a few hours.

---

<a id="services"></a>

## STEP 11 — Choose Photos and Email

The installer will ask two questions. **Not sure? Use the first answer in each row.**

| Question | Answer | What it means |
|---|---|---|
| Photo storage | `vps` | Photos stay on your server. Nothing to set up. |
| | `cloudinary` | Photos go to Cloudinary. Its three keys must be in `backend/.env`. |
| Outgoing mail | `brevo` | Brevo sends your email. Its two SMTP values must be in `backend/.env`. |
| | `vps` | Your server sends email itself. Harder: finish [Send email from your own server](#send-email-from-your-own-server) first. |

**Using Brevo? Check two things now:**

1. The sender address in `backend/src/shared/emailSender.ts` must be **your** address, and it must be listed as verified in Brevo under **Senders**. If you change it, push the change to GitHub first.
2. In Brevo's **Security → Authorized IPs** settings, add your server's IP address or turn off the restriction. Otherwise Brevo can block the emails.

Files that users upload in **My Files** always stay on your server and are private.

---

## STEP 12 — Get Your Version Line

⚠️ **Do this step on your own computer, not in Termius.** Your code must already be pushed to `main`.

1. Open the project in VS Code.
2. Open **Terminal → New Terminal**. On Windows, choose **Git Bash**.
3. Paste this box. It checks the code for malware, checks that GitHub has the same version and prints one line.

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
printf '%s@%s\n' "$slug" "$sha"
)
```

**Copy the last line.** It looks like `owner/project@` followed by 40 letters and numbers.

**Backend and frontend in two separate repositories?** Run the box in each one and keep both lines.

---

## STEP 13 — Deploy

Go back to **Termius** and type:

```bash
vps-project
```

Answer each question and press **Enter**:

| Question | Your answer |
|---|---|
| Project name | `shop` |
| Website hostname | `shop.example.com` |
| API hostname | `api.shop.example.com` |
| Photo storage | `vps` (from Step 11) |
| Outgoing mail | `brevo` (from Step 11) |
| Full project or backend | Paste the line from Step 12 |
| Enter passphrase for key | Your passphrase from Step 6 |
| Frontend (only for two repositories) | The frontend line, then your passphrase |

Wait **5 to 15 minutes** while it builds. Near the end, Certbot sets up HTTPS and may ask for:

| Question | Your answer |
|---|---|
| Enter email address | Your email |
| Agree to the terms | `Y` |
| Share your email with EFF | `N` |

**Check:** the last line says **Installation complete. Visit https://…**

If it stops before that, type `vps-project resume` and enter the same project name. It continues where it stopped.

**A text editor opened?** Your code has no `.env` file on GitHub. Fill in the values after each `=`. Save with **Ctrl + O**, **Enter**, then close with **Ctrl + X**.

---

# PART 5 — CHECK EVERYTHING

---

## STEP 14 — Try the Website

- [ ] Open your website address. The home page appears.
- [ ] Open your API address. It says **The server is running!**
- [ ] Sign up with your own email. The code arrives.
- [ ] Sign out and sign in again.
- [ ] Upload a profile photo.
- [ ] Open **Dashboard → Profile → My Files**. Upload a file and download it again.

No email? See [Part 8](#part-8--fix-a-problem).

---

## STEP 15 — Make Yourself Admin

Sign up on your website first and enter the emailed code. Then run this in Termius and type your project name and email:

```bash
vps-project admin
```

**Check:** it says **Done**. Sign out and sign in again.

---

## STEP 16 — Test a Restart

This proves that everything comes back on its own.

```bash
reboot
```

**Wait two minutes**, connect again and run:

```bash
vps-project status
```

**Check:** the backend and frontend both say **online**, and your website opens.

Last, test HTTPS renewal and the backups:

```bash
(
set -e
certbot renew --dry-run
/etc/cron.daily/mongo-backup
/etc/cron.daily/vps-uploads
ls -lh /var/backups/mongo /var/backups/vps-uploads
echo 'OK — renewal and backups work'
)
```

---

# 🎉 YOUR WEBSITE IS LIVE

You can close Termius. The website keeps running.

---

# PART 6 — PUBLISH A NEW VERSION

1. Push your new code to `main` on GitHub.
2. Repeat **[Step 12](#step-12--get-your-version-line)** on your computer and copy the new line.
3. In Termius, run:

```bash
vps-project update
```

| Question | Your answer |
|---|---|
| Project name | `shop` |
| Reviewed owner/repo@commit | Paste the new line. With two repositories, press **Enter** to skip the one that did not change. |
| Enter passphrase for key | Your passphrase from Step 6 |
| Type yes if you made these changes | Appears only when `.env` or the database structure changed. Type `yes` if that was you. |

The command backs up the database, builds the new version and restarts the website. The site may be slow or offline for a few minutes.

**Check:** the last two lines show your addresses with `200`. Open the website and try what you changed.

**The new version is broken?** Undo the change on your computer with `git revert`, push it and repeat this part.

---

# PART 7 — ADD ANOTHER WEBSITE

Use the same server. Repeat only **Parts 4 and 5** with a new project name and two new addresses, for example `food`, `food.example.com` and `api.food.example.com`.

Each website gets its own database, password, ports and HTTPS certificate automatically. Your GitHub key must be able to open the new project. Each site needs memory, so plan about 1 GB of RAM per website.

---

# PART 8 — FIX A PROBLEM

## Start Here

```bash
vps-project status
```

```bash
vps-project logs
```

`status` shows whether the website is running. `logs` shows the latest error messages. Logs can contain private data, so do not post them publicly.

## Common Problems

| Problem | What to do |
|---|---|
| I lost the connection in Steps 1–9 | Reconnect and paste the same box again. |
| I lost the connection in Step 13, or it stopped | Run `vps-project resume`. |
| `Unknown project` after `resume` | Nothing was saved yet. Run `vps-project` again. |
| `This project already exists` | Use `vps-project resume`, or `vps-project update` if the site is already online. |
| `Origin or reviewed main commit differs` or `Remote main differs from reviewed commit` | GitHub has a newer version than your line. Repeat Step 12. |
| `Permission denied (publickey)` | Repeat Step 6. |
| `Missing BREVO_SMTP_USER` or similar | Fill in that value in `backend/.env` on your computer, commit and push. Then see **Fix settings before the first deploy finishes** below. |
| Certbot failed | Repeat the check in Step 10 and make sure ports 80 and 443 are open at your provider. Then run `vps-project resume`. |
| The website shows **502** | Run `vps-project logs`, then `vps-project rebuild`. |
| The build stopped with **Killed** | The server ran out of memory. Choose a bigger server plan, then run `resume` or `rebuild`. |
| Emails do not arrive | Check spam, then Brevo's **Transactional → Logs**. Check the sender and authorized IPs in Step 11. |
| Uploads fail | One file can be up to 500 MB. Each user gets 2 GB and 100 files. Run `df -h /` to see free disk space. |
| The database is down | Run `docker start mongo-rs`, then `docker logs --tail 30 mongo-rs`. |

**Never delete the database, its Docker volumes or its password files to fix an error.** Take a snapshot at your provider and ask for help instead.

## Fix Settings Before the First Deploy Finishes

If `.env` was wrong during Step 13, pull the corrected version, then continue. Get the new line from Step 12 first.

```bash
(
set -e
read -rp 'Project name: ' app
read -rp 'New version line: ' line
cd "/home/deploy/projects/$app"
if [ ! -d .git ]; then read -rp 'Which one, backend or frontend: ' part; cd "$part"; fi
sudo -Hu deploy git fetch origin main
[ "$(sudo -Hu deploy git rev-parse FETCH_HEAD)" = "${line#*@}" ] || { echo 'STOP: GitHub has a different version. Repeat Step 12'; exit 1; }
sudo -Hu deploy git checkout --detach "${line#*@}"
echo 'OK — now run: vps-project resume'
)
```

## All Commands

| I want to… | Type |
|---|---|
| Add a website | `vps-project` |
| Continue an unfinished install | `vps-project resume` |
| Publish a new version | `vps-project update` |
| Build the same version again | `vps-project rebuild` |
| See if the site is running | `vps-project status` |
| Read error messages | `vps-project logs` |
| Make an account admin | `vps-project admin` |
| Change photo or email service | `vps-project providers` |

---

# PART 9 — RESTORE A BACKUP

⚠️ Restoring **replaces** current data with older data. Use it only when data is lost or damaged.

## Restore the Database

The box shows your backups, then asks which one to use. It saves a fresh copy first.

```bash
(
set -euo pipefail
read -rp 'Project name: ' app
[ -f "/var/lib/vps-project/$app.json" ] || { echo 'STOP: unknown project'; exit 1; }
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
[ -f "/var/lib/vps-project/$app.json" ] || { echo 'STOP: unknown project'; exit 1; }
ls -1 /var/backups/vps-uploads/uploads-*.tar.gz
read -rp 'Paste the backup file to use: ' file
gzip -t "$file"
cd /home/deploy
sudo -Hu deploy tar -C /home/deploy -xzf - "uploads/$app" < "$file"
echo 'OK — files restored'
)
```

---

# PART 10 — EXTRA OPTIONS

Skip this part unless you need it.

## Change the Photo or Email Service

Put the new service's keys in `backend/.env` and publish them with Part 6. Then run:

```bash
vps-project providers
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

Look for **key OK**. Then answer `vps` for outgoing mail, or run `vps-project providers` for an existing website. Enter a sender such as `noreply@example.com`.

If an email does not arrive, run `postqueue -p` to see waiting messages and the reason.

## Move an Existing Website Here

This guide creates an **empty** database. It does not copy old users or files. Keep the old website running, deploy here under a test address, copy the data and test it before you change the live domain. Ask a developer to help with the data copy.

---

# END OF GUIDE
