# Deploy your website on an Ubuntu VPS with Termius

This guide takes a new server from an empty Ubuntu installation to a working website with HTTPS, a database, photo uploads and outgoing email. It uses **shop** as the example project. Replace example names with your own when prompted.

| What are you doing? | Start here |
|---|---|
| Setting up a brand-new VPS | [1. Get ready](#ready), then follow the numbered steps |
| Adding a second website on a configured VPS | [5. Choose storage and email](#services) |
| Deploying a new version of an existing website | [9. Update, rebuild or change providers](#updates) |
| Reconnecting after an error | [10. Recover a deployment](#recover) |
| Moving existing customer data | [11. Plan a migration](#migration) |

**Once setup is complete**, the command for a new project is `vps-project`. It asks questions and handles the rest. This is a custom command you install in Step 6. It is not included with Ubuntu.

> **Before going live** — Use a test domain and an empty database first. The commands and app behavior have been checked locally. A live Ubuntu deployment, restore and email delivery still need verification on your VPS.

<a id="ready"></a>
## 1. Get ready

### Where to type

| Label | Where to work |
|---|---|
| **Computer** | Your own computer, inside the trusted project folder |
| **Root** | Termius connected to the VPS as the administrator, usually a prompt ending in `#` |
| **Deploy** | The same Termius session after you switch to the app account, usually a prompt ending in `$` |
| **Browser** | Your GitHub, DNS or VPS provider's website |

Paste **one complete command box at a time**. Wait for the prompt to return. If a command fails, stop and use [recovery](#recover). Run `whoami` if you forget which account you are using. Passwords often show nothing while you type.

### What to have ready

- A fresh Ubuntu 24.04 or 26.04 LTS x86-64 VPS with AVX support, a public IPv4 address and root SSH access. In Termius, create a host with the VPS IP, SSH port, username and key or password from your provider.
- A domain you control. Each project needs two unused names, such as `shop.example.com` for the website and `api.shop.example.com` for the backend.
- GitHub read access to the reviewed code on `main`. Publish the reviewed changes for this starter before deploying. The installer cannot see edits that exist only on your computer.
- A password manager. Save separate credentials for the database administrator, backup account, SSH key and each project. Replace any credentials previously shared in messages or logs.

### Check your project

The installer understands both layouts below. Give it the full project first, or the backend first if you have two repositories.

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

Each app needs its own `package.json`, `package-lock.json` and `npm run build`. The backend must support `npm start`, Express, Prisma 6, MongoDB, the same environment keys as this starter and a working `GET /`. The frontend must be a Next.js server build. Both apps must listen on `127.0.0.1`. For the VPS options, use the backend version that includes `VPS_MODE`, the local photo handler and the local mail transport.

This setup runs apps directly on Ubuntu. Docker runs MongoDB only. Leave the project's Docker Compose stack stopped. All projects run under the same Linux user, so only put projects you trust together on this VPS.

<a id="server"></a>
## 2. Prepare Ubuntu once

### Root · Update the server

```bash
apt update
```

```bash
apt upgrade
```

If Ubuntu asks for a restart, reboot and reconnect before continuing.

```bash
apt install -y python3 ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot python3-certbot-nginx ufw &&
systemctl enable --now nginx cron certbot.timer
```

Nginx sends visitors to the correct project. Certbot sets up HTTPS. Cron runs scheduled jobs such as backups.

### Root · Protect your SSH connection

In your VPS provider's firewall, allow your SSH port plus TCP 80 and 443. Keep database and app ports private. This includes 27017, 3000–3999 and 5000–5999.

The following block detects the port used by your current SSH session. Check it against the port in Termius. If the number is missing or wrong, stop and check your SSH settings.

```bash
echo "Current SSH port: ${SSH_CONNECTION##* }"
```

Keep this session open. Allow SSH before switching on the firewall.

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

**Check now** — Open a second Termius connection. Confirm you can sign in before closing the first one.

### Root · Create an account for the apps

Skip the first box if the `deploy` user already exists. Keep this account out of the Docker group.

```bash
adduser --disabled-password --gecos "" deploy
```

The next box tells PM2 to restore saved apps after a reboot. Skip it if automatic PM2 startup is already configured.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

Switch to the new account.

```bash
sudo -iu deploy
```

### Deploy · Install Node.js and PM2

Node.js runs your JavaScript apps. PM2 keeps them running after you disconnect. NVM lets you select Node.js 22.

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm &&
echo '. "$HOME/.nvm/nvm.sh"' >> ~/.bashrc &&
. "$HOME/.nvm/nvm.sh"
```

```bash
nvm install 22 &&
nvm alias default 22 &&
npm install -g pm2@6 &&
install -d -m 700 ~/.ssh ~/projects
```

```bash
node --version
pm2 --version
```

Expect a Node version starting with `v22.` and a PM2 version starting with `6.`.

### Deploy · Let the VPS read GitHub

If you already have a working deploy SSH key, skip key creation. Never overwrite an existing key.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C production-vps
```

Set a passphrase and save it. Display the **public** key.

```bash
cat ~/.ssh/id_ed25519.pub
```

**Browser** — Copy the line starting with `ssh-ed25519`. Open [GitHub SSH keys](https://github.com/settings/keys), choose **New SSH key**, select **Authentication Key**, paste the public key and save. Prefer a GitHub account with read-only access to your project repositories. Never copy the private key.

**Deploy** — Test the connection.

```bash
ssh -T git@github.com
```

On your first connection, compare the fingerprint with [GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) before accepting. A successful authentication message followed by “does not provide shell access” is expected.

Return to root.

```bash
exit
```

<a id="database"></a>
## 3. Set up MongoDB once

**Root throughout this step.** All projects share one MongoDB server. Each project gets its own database and password. A replica set named `rs0` enables database transactions. This single server has no automatic failover.

### Check the VPS before creating storage

```bash
grep -qm1 -w avx /proc/cpuinfo && echo Ready || echo 'STOP: AVX unavailable'
```

Continue only if you see `Ready`. Skip the package installation if Docker is already installed.

```bash
apt update &&
apt install -y docker.io cron iproute2 &&
systemctl enable --now docker cron
```

```bash
docker version
```

Check the **Server** version. Use Docker 28 or later. If Ubuntu installed an older release, follow the [official Ubuntu installation guide](https://docs.docker.com/engine/install/ubuntu/) and verify again before proceeding. See [Docker's localhost publishing notes](https://docs.docker.com/engine/network/port-publishing/).

```bash
ss -Hlt 'sport = :27017' &&
docker ps -a &&
docker volume ls
```

Stop if port 27017 is occupied, a container named `mongo-rs` exists, or you see volumes named `mongo-data` or `mongo-config`. Investigate the existing installation. Never delete volumes to make these commands work.

### Create storage and start MongoDB

The volumes keep the database and its authentication key when the container restarts.

```bash
docker pull mongo:8.0 &&
docker volume create mongo-data &&
docker volume create mongo-config
```

Generate the private replica set key **once**.

```bash
docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -ec 'test ! -e /data/configdb/rs.key; test ! -e /data/db/WiredTiger; openssl rand -base64 512 > /data/configdb/rs.key; chmod 400 /data/configdb/rs.key; chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
```

Create the private network and start MongoDB.

```bash
docker network create mongo-private &&
docker run -d --restart unless-stopped --name mongo-rs --network mongo-private -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
```

Wait about 15 seconds, then check the published port.

```bash
docker port mongo-rs 27017
```

The only expected address is **`127.0.0.1:27017`**. Stop if the address is public.

### Initialize the replica set and create the administrator

Run this once.

```bash
docker exec mongo-rs mongosh --quiet --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

Wait about 10 seconds, then run the following check. Repeat only this check until it returns `true`.

```bash
docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'
```

Create a strong, unique password for `siteAdmin`. Save it now. Run the following command and enter that password.

```bash
docker exec -it mongo-rs mongosh admin --quiet --eval 'db.createUser({user:"siteAdmin",pwd:passwordPrompt(),roles:["root"]})'
```

Test the login with the same password.

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print(db.hello().setName,db.hello().isWritablePrimary)'
```

**Expected result** — `rs0 true`. Keep this password for administration. The installer creates a separate account for each app.

<a id="backups"></a>
## 4. Schedule database backups

**Root.** Do this once before adding projects. Updates also use this backup script.

1. Generate a new **40-character password using letters and numbers only** for `dailyBackup`. Save it separately from `siteAdmin`.
2. Run this box. Enter the administrator password first and the new backup password second.

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print("Enter backup password"); db.createUser({user:"dailyBackup",pwd:passwordPrompt(),roles:["backup"]})'
```

3. Run the next box and repeat the **backup password**. It is stored in a file only root can read.

```bash
(
set -eC
umask 077
read -rsp "Backup password: " PASS
echo
[[ "$PASS" =~ ^[A-Za-z0-9]{40}$ ]] || exit 1
printf 'password: "%s"\n' "$PASS" > /root/mongo-backup.yml
)
```

4. Create the folder and install the daily job. Skip installation if you have already set it up.

```bash
install -d -m 700 /var/backups/mongo
```

```bash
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
```

5. Enable it, run it once and list the backups.

```bash
chmod 700 /etc/cron.daily/mongo-backup &&
/etc/cron.daily/mongo-backup &&
ls -lh /var/backups/mongo
```

Look for a nonempty `.gz` file. A `.partial` file indicates an incomplete backup. The job keeps about seven days of backups. Arrange encrypted copies away from the VPS and test restoring them on an isolated database. Photos need their own backup in Step 5.

<a id="services"></a>
## 5. Choose storage and email

**Pick one row for this project.** You can choose a different row for your next project. The installer will ask for these two words in Step 7.

| What you want | Photo storage | Outgoing mail | Prepare before deployment |
|---|---|---|---|
| Photos on the VPS, email through Brevo | `vps` | `brevo` | Photo backup and Brevo credentials |
| Everything on the VPS | `vps` | `vps` | Photo backup and [mail setup](#mail) |
| Cloudinary photos, email from the VPS | `cloudinary` | `vps` | Cloudinary credentials and [mail setup](#mail) |
| Both services hosted elsewhere | `cloudinary` | `brevo` | Both providers' credentials |

**For a first deployment**, VPS photos with Brevo is the simplest way to keep photos on your server. Choose VPS email only after you confirm that the server can deliver messages directly.

### If you choose VPS photos

**Root.** The app saves public photos outside the code folder, for example in `/home/deploy/uploads/shop/`. A rebuild leaves them in place. Photos are available at URLs like `https://api.shop.example.com/uploads/<id>.webp`. Anyone with the link can see the photo. Keep private documents elsewhere.

The app accepts one JPEG, PNG or WebP image up to 5 MiB and 20 megapixels. It creates a still WebP with a maximum side of 2048 pixels. [OWASP explains why uploaded files need validation](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).

Install the daily photo backup **once per VPS**. It starts creating archives when the uploads folder exists.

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

### If you choose Cloudinary or Brevo

Have the selected provider's credentials ready for Step 7. For Brevo, confirm the sender configured in `backend/src/shared/emailSender.ts` is verified in your Brevo account. If the address belongs to another project, change it in the reviewed source before deployment.

### If you choose VPS email

Complete [the send-only mail setup](#mail) once, then come back here. It needs a domain you control and a provider that allows outbound mail. It does not create inboxes.

<a id="install"></a>
## 6. Install the deployment command once

**Root.** If this version of `vps-project` is already installed, go to [Step 7](#deploy). On an older installation, see [upgrade instructions](#upgrade).

First, set up a small script that reloads Nginx after Certbot renews a certificate. Skip this box if `/etc/letsencrypt/renewal-hooks/deploy/vps-nginx` already exists and performs this check.

```bash
apt install -y python3 nano iproute2
install -d -m 755 /var/www/html /etc/letsencrypt/renewal-hooks/deploy
(
  set -eC
  hook=/etc/letsencrypt/renewal-hooks/deploy/vps-nginx
  printf '%s\n' '#!/bin/sh' 'nginx -t && systemctl reload nginx' > "$hook"
  chmod 755 "$hook"
)
```

The next box is long because it contains the complete installer. **Expand it and paste the entire box once** into Termius, including the first and last parentheses. You do not need to edit it. In a plain text editor, copy the lines between the Bash fences. Only install a copy you trust.

<details>
<summary><strong>Show the one-time installer for vps-project</strong></summary>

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
    if 'uploads' in c:
        be.update(UPLOAD_PROVIDER=c['uploads'], MAIL_PROVIDER=c['mail'])
        folder = HOME/'uploads'/app
        if c['uploads']=='vps':
            check('VPS_UPLOAD_DIR' in (back/'src/config/index.ts').read_text(), 'Install the VPS upload changes first')
            folder.mkdir(mode=0o700, parents=True, exist_ok=True)
        if folder.is_dir():
            check(folder.resolve()==folder, 'Linked upload directory')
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

def nginx(c, live):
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

</details>

**Expected result** — `Installed vps-project`. Verify the path.

```bash
command -v vps-project
```

You should see `/usr/local/bin/vps-project`. The command handles system settings as root and runs Git, npm and the app processes as deploy.

<a id="deploy"></a>
## 7. Deploy a new project

Repeat this step for each new website. Leave the existing database server and existing project folders in place.

### A. Browser · Point your domain to the VPS

In your DNS dashboard, add two **A records** pointing to your VPS public IPv4 address. For the example domain `example.com`, use the following names.

| DNS name | Visitors use it for |
|---|---|
| `shop` | `shop.example.com`, the website |
| `api.shop` | `api.shop.example.com`, the backend |

Use DNS-only mode during setup. These instructions configure IPv4. Check for conflicting IPv6 records, existing Nginx sites and certificates before using either name. Do not redirect an existing live site without a migration plan.

**Root** — Run this box and enter each hostname without `https://` or a slash. Both must show your VPS address before you continue.

```bash
(
for label in Website API; do
  read -rp "$label hostname: " name
  getent ahostsv4 "$name" | awk '{print $1}' | sort -u
done
)
```

### B. Computer · Identify the exact code to deploy

Open a terminal in the trusted local repository on your computer. For two repositories, do this in each folder. This step produces a single line like `owner/shop@<40 hexadecimal characters>`. Save the entire line for the next step.

First review and publish the code on `main`. For this starter, follow the [repository security rules](../RULEBOOK.md#git-security-mandatory-always-apply) and [review commands](../GUIDELINE.md#git-security-how-to). Verify the GitHub owner, branch, checks, local files and incoming changes. For other repositories, review their code and dependencies too. The helper checks this starter's local scanner against the trusted workflow. The VPS rejects a different revision. Matching a revision proves which code you selected, so review it before using it.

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

**Stop if there is no final revision line.** Check for unpublished changes, the wrong branch, a failed scan or an unexpected remote. Keep local work intact.

### C. Root · Start the deployment

Generate a unique project database password with **exactly 40 letters and digits**. Keep it and the `siteAdmin` password ready. Then run one command.

```bash
vps-project
```

| Prompt | Enter |
|---|---|
| Project name | `shop` or another unused lowercase name up to 32 characters. Start with a letter or digit. Hyphens and underscores are allowed. |
| Website hostname | `shop.example.com` without a protocol or slash |
| API hostname | `api.shop.example.com` |
| Photo storage | `vps` for persistent local images or `cloudinary` |
| Outgoing mail | `vps` for local Postfix or `brevo` |
| Verified sender | For local mail only, enter the complete address on the configured signing domain |
| Full project or backend | Paste the reviewed revision line. Unlock the deploy SSH key if asked. |
| Frontend | Only for split repositories. Paste the frontend revision line. |
| Nano | Only when an app has no .env. Follow the next section. |
| MongoDB login | Enter the siteAdmin password, then the new project password, then repeat the project password for the application. |
| Certbot | On first use, provide a working email and review the terms. |

**What happens next** — The installer checks the code layout, picks free ports, creates the project's database user and builds both apps. PM2 starts the website and backend. Nginx connects your domains to them. Certbot requests an HTTPS certificate. Wait for `Installation complete` before moving on.

### D. If the Nano text editor opens

The installer checks the backend and frontend separately. Both `.env` files are tracked in this starter.

| What it finds | What you do |
|---|---|
| A tracked `.env` | Nothing. The installer uses it and leaves its contents untouched. |
| An existing untracked `.env` | Nothing unless a required setting is missing. The installer keeps it. |
| No `.env` | Fill the template in Nano. Press **Ctrl+O**, **Enter**, then **Ctrl+X**. |
| A tracked file is missing, or keys are duplicated | Stop and repair the reviewed configuration. |

Keep all key names, including unused ones. Fill the following settings for a new backend template.

| Purpose | Values you supply |
|---|---|
| Account security | Generate three different long random values in your password manager for `JWT_SECRET`, `REFRESH_TOKEN_SECRET` and `RESET_PASS_TOKEN`. |
| Session settings | Use your project's approved values for `EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN`, `RESET_PASS_TOKEN_EXPIRES_IN` and `BCRYPT_SALT_ROUNDS`. |
| Support | A monitored inbox in `EMAIL` |
| Cloudinary, if selected | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| Brevo, if selected | `BREVO_SMTP_USER`, `BREVO_SMTP_PASS` |
| Other enabled integrations | Their own production keys, such as the Google or Facebook sign-in credentials |

For VPS photos and VPS mail, unused external service credentials can stay blank. The installer supplies the database connection, runtime mode, ports, web address, reset and callback URLs, selected providers and all five public frontend values. Leave their template keys in place. Never put secrets in frontend variables.

VPS settings take priority over development values. They are stored outside the repository in `/home/deploy/.config/vps-project/shop.json` and the root deployment record in `/var/lib/vps-project/shop.json`. Keep credentials, logs and PM2 backups private. Anyone with read access to a repository can read its tracked secrets.

<a id="verify"></a>
## 8. Check the site before sharing it

| Test | What success looks like |
|---|---|
| Open both HTTPS addresses | Your website loads and the API homepage responds successfully. |
| Register and sign in | You receive the code in time, and the account still works after signing out and back in. |
| Reset a password | The correct email arrives and the new password works. |
| Upload a photo | Its URL opens in a private browser window. Check the URL again after the next rebuild. |
| Check browser developer tools | API calls use the website's `/api/v1/` path. The WebSocket connects at `/ws` with HTTP 101. No request points to localhost. |
| Test an enabled social login | Register the website's `/api/v1/auth/google/callback` or `/api/v1/auth/facebook/callback` URL with the provider, then complete sign-in. |

VPS mode skips the starter's default development administrator. If you need an administrator, provision one through your approved account process. Existing administrator accounts are unchanged.

**Root** — Test certificate renewal and check the apps.

```bash
certbot renew --dry-run
```

```bash
sudo -iu deploy bash -c '. ~/.nvm/nvm.sh && pm2 list'
```

Look for `shop-backend` and `shop-frontend` with status `online`. For VPS photos, test the backup after the first upload.

```bash
/etc/cron.daily/vps-uploads && ls -lh /var/backups/vps-uploads
du -sh /home/deploy/uploads/*
df -h /home/deploy
```

Keep encrypted copies of database and photo backups off the server. Verify a restore in an isolated test environment. For VPS email, finish the [delivery test](#delivery).

<a id="updates"></a>
## 9. Update, rebuild or change providers

**Root.** Pick one command. Each asks for a project name. Updates, rebuilds and provider changes create a database backup and rebuild both apps in place, so schedule a quiet period. Take a VPS snapshot and record current revisions first.

| Goal | Command |
|---|---|
| Add a new website | `vps-project` |
| Deploy reviewed code from GitHub | `vps-project update` |
| Rebuild the code already on the server | `vps-project rebuild` |
| Change photo storage or outgoing email | `vps-project providers` |
| Continue an interrupted first deployment | `vps-project resume` |
| Make a database backup immediately | `/etc/cron.daily/mongo-backup` |

**For code updates**, get a fresh revision line using Step 7B. The installer asks once per repository. Press Enter to keep that repository's current version. It checks that the new code follows the installed version and stops for changes to `.env` or the Prisma schema. Review these changes separately with a verified backup. Never run a database reset to clear an update error.

**For provider changes**, complete the relevant parts of Step 5 first. Choosing a new provider changes future uploads or messages. It does not copy existing files or cancel messages already queued. Keep previous image URLs working. If you use an older backend, update it before selecting VPS services.

<a id="upgrade"></a>
### Upgrading an older installer

Only use this when replacing an earlier copy installed from this guide. Inspect the old script first. As root, save it under a new name and check that the original path is free.

```bash
(
set -e
test ! -e /usr/local/bin/vps-project.previous
mv -n /usr/local/bin/vps-project /usr/local/bin/vps-project.previous
test ! -e /usr/local/bin/vps-project
echo 'Previous version saved'
)
```

After the success message, repeat only the long [installer box in Step 6](#install). Keep your existing renewal hook and project records.

<a id="recover"></a>
## 10. Recover a deployment

**Root** — Find the matching symptom. Keep the project directory, database volumes and keys intact.

| Symptom | First action |
|---|---|
| SSH or revision check failed before registration | Check the GitHub key, the exact repository and its reviewed main revision. Start again only when the project folder and registration are both absent. |
| Termius disconnected during the first deployment | Reconnect and run `vps-project resume`. If a database user already exists, verify the account before retrying. |
| The project already exists | Use `resume` for an unfinished installation or `update` for a live project. Never delete the folder to retry. |
| The website shows 502 | Check PM2 and the app logs below. Run `ss -lnt` to check the private listeners. |
| HTTPS failed | Run `nginx -t && certbot certificates`. Confirm both DNS records and public ports 80 and 443. |
| Database is unavailable | Run `docker ps -a --filter name=mongo-rs`. If stopped, use `docker start mongo-rs` and repeat the Step 3 primary check. |
| Build failed or disk is full | Run `free -h && df -h && docker stats --no-stream`. After an interrupted update, inspect both installed revisions before rebuilding. |
| A provider change failed | Correct the selected settings and run `vps-project providers` again. |
| Mail is missing | For local mail, check [the Postfix queue](#delivery). For Brevo, check sender verification and delivery logs. |

### View logs or correct an unfinished form

**Root** — Switch to the app account.

```bash
sudo -iu deploy
```

**Deploy** — Enter the project name and confirm the printed folder.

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

Keep logs private. Editing a tracked file on the VPS blocks future updates. For reviewed configuration changes, use the source workflow. Never run Prisma by hand against a development connection string. After correcting a template or password, return to root and choose the right command from Step 9.

<a id="migration"></a>
## 11. Plan a migration if you already have data

The new-project command expects an empty database. A new database URL cannot transfer existing records.

1. Take verified backups of the original database, photos and configuration. Rehearse the restore on an isolated replica set.
2. Pause writes and background workers before the final export. Use compatible MongoDB tools to move only this app's collections and indexes. Exclude system users and unrelated databases.
3. Restore photos under the same project directory and preserve their filenames and public URLs. Verify database counts, indexes, credentials and file access.
4. Test login, reads, writes, email and photos before switching traffic. Keep the old service available for rollback. Reconcile any new writes before switching back.

<a id="mail"></a>
## Optional · Send email from your VPS

**Skip this section if you chose Brevo.** This setup sends app messages such as verification codes and password resets. Postfix queues the messages and OpenDKIM signs them so receiving servers can verify the sending domain.

Use one signing domain for all apps on this VPS. Each app may use a different address on that domain. You still need a monitored inbox for support and bounced messages. Leave existing MX records in place. Any trusted process on this host can submit local mail.

### Check feasibility before installing anything

1. Confirm with the provider that direct outbound TCP 25 is allowed, the VPS has a static public IPv4 address and you can change its reverse DNS. If any are unavailable, choose Brevo and keep VPS storage. Opening inbound 25 or changing the app port to 587 cannot fix blocked server-to-server delivery.
2. Choose a domain you control, for example `example.com`. Add a DNS-only A record for `mail.example.com` pointing to that IPv4 address. Set the IP's PTR at the VPS provider to `mail.example.com`. These records must resolve to each other. Read [Google's sender requirements](https://support.google.com/mail/answer/81126?hl=en) before launch.
3. Use this installer on a fresh mail configuration only. If Postfix, Exim, another mail service or DNS signing already exists, preserve it and have its administrator integrate the loopback sender. Keep inbound 25, 465, 587 and 8891 closed in both firewalls. Do not use a Gmail or university address as the local sender unless you administer that domain's DNS.

### Root · Configure Postfix and OpenDKIM once as root

Enter the signing domain without `mail.` and your VPS public IPv4 when asked. The command checks DNS and refuses existing configurations. It uses the [Postfix configuration reference](https://www.postfix.org/postconf.5.html) and [OpenDKIM configuration](https://manpages.ubuntu.com/manpages/noble/man5/opendkim.conf.5.html). Keep the session open. If installation stops partway through, inspect the reported error before continuing. Do not regenerate an existing signing key.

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

Confirm that **only** `127.0.0.1:25` and `127.0.0.1:8891` are listed. Stop if either is missing or exposed. Outbound delivery requires TLS. Servers without STARTTLS will defer or fail. Only the public signing record belongs in DNS. Never display or share `vps.private`.

### Publish and verify DNS

| Record | DNS name | Value |
|---|---|---|
| TXT | `vps._domainkey` | Full public DKIM value printed above, joined as one logical TXT record |
| TXT | `@` | If SPF exists, insert the VPS `ip4:` mechanism before its final `all` mechanism and preserve other approved senders. Otherwise use the printed record after checking all legitimate senders. |
| TXT | `_dmarc` | Preserve any existing policy. For a new domain start with `v=DMARC1; p=none`, monitor and strengthen after validating all senders. |

Use a single SPF policy and a single DMARC policy per name. Some DNS editors append the domain automatically. Wait for the records to resolve. Run as root.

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

Look for `key OK`. Confirm the SPF and DMARC values match what you published. Return to [Step 6](#install) to install the command if needed, then follow [Step 7](#deploy) and choose `vps` for outgoing mail. The installer sets `MAIL_PROVIDER=vps` and `VPS_MAIL_FROM`. Use a sender address you control on that signing domain. Every app can use its own address on this domain.

<a id="delivery"></a>
### Prove delivery before enabling real signups

Use your own test account to request one OTP and one password reset. Verify arrival before the OTP expires, inspect the original message headers for **SPF, DKIM and DMARC pass**, and complete the reset. Check the outgoing queue and logs privately as root.

```bash
postqueue -p
journalctl --since '15 minutes ago' -t postfix/smtp -t postfix/smtpd -t opendkim --no-pager
```

An SMTP message ID means local acceptance. Check the recipient inbox as well. A timeout often indicates blocked outbound port 25. For rejection, read the remote status and check DNS, IP reputation and sender alignment. For signing failures check OpenDKIM and port 8891. The Postfix queue can retry older OTPs after an outage. Monitor it, handle bounces, and rate-limit public mail triggers. Use `vps-project providers` to switch back to a configured Brevo account if delivery is unreliable. This does not cancel messages already queued in Postfix.
