# Deploy a full-stack project from Termius

**First VPS** — Complete Part 1, set up [backups](#backups), then install the [project command](#install) once.

**Another project** — Go straight to [Part 3](#deploy).

**Already live** — Use [updates and recovery](#operate).

The command for each new project is `vps-project`. It asks for the project name, two hostnames and a reviewed GitHub revision. Supply the full project or the backend first. It asks for a second repository only when the first one contains just the backend. No layout selection, port selection, second clone of the same repo or manual PM2 and Nginx setup.

| One repository | Two repositories |
|---|---|
| `~/projects/shop/.git/` | `~/projects/shop/backend/.git/` |
| `~/projects/shop/package.json` | `~/projects/shop/frontend/.git/` |
| `~/projects/shop/backend/` | `~/projects/shop/backend/` |
| `~/projects/shop/frontend/` | `~/projects/shop/frontend/` |

Here `~` means `/home/deploy`. Each project gets two PM2 processes, two hostnames, one certificate and its own database and database user on the shared MongoDB replica set `rs0`. Only MongoDB runs in Docker. Do not also start the repository's Docker Compose stack.

## Before you connect

- Use an Ubuntu 24.04 or 26.04 LTS x86-64 VPS with AVX, root SSH access, Bash, a password manager and a DNS provider. Keep a second SSH session open during firewall setup. Run each code box separately. Stop at the first unexpected error.
- Use this for **new, empty project databases**. Existing services, live data and migrations have a [separate checklist](#migration). A single-node replica set provides no failover.
- Both layouts need the same app contract. Each app has its own npm lockfile and build script. The backend uses Express, Prisma 6 with MongoDB, `npm start`, environment-first dotenv loading, a public HTTP 200 response on `/` and a loopback listener. The frontend uses Next.js server output or standalone output. Use the same env names and API paths as this starter. Root workspaces, nested apps, static exports and different frameworks need adaptations.
- Use the reviewed version of this starter that includes `VPS_MODE` in `backend/src/config/index.ts`, `src/server.ts` and `src/shared/prisma.ts` under the backend. **Publish the reviewed backend changes before deploying.** The switch binds Express to 127.0.0.1 and skips the fixed development admin seed. It creates no production administrator. Provision an owner through your approved account process. Check separate backends for equivalent behavior and remove default credentials before deployment.
- This guide has local fixture tests. Run it first with staging domains and a disposable database. A successful HTTP response alone cannot verify login, email, WebSockets or third-party credentials.

# PART 1 — INITIAL VPS SETUP

Complete this part only once on a fresh VPS.

If your VPS already has Node.js, PM2, Nginx and the deploy user configured, you can start from Step 15A.

If MongoDB is already configured, verify [backups](#backups) and go to Part 2.

---

## STEP 1 — Update VPS

Connect to your VPS as root using Termius.

```bash
apt update
```

```bash
apt upgrade
```

Type `Y` and press Enter if requested.

If a reboot is required, reboot and reconnect as root before continuing.

---

## STEP 2 — Install Required Software

```bash
apt install -y python3 ca-certificates git openssh-client curl nano sudo build-essential iproute2 nginx cron certbot python3-certbot-nginx ufw
```

Enable required services.

```bash
systemctl enable --now nginx cron certbot.timer
```

---

## STEP 3 — Configure Firewall

In your VPS provider's firewall, allow the following ports.

| Port | Purpose |
|---|---|
| 22 | SSH, if using the default port |
| 80 | HTTP |
| 443 | HTTPS |

Keep the following ports private.

| Port | Purpose |
|---|---|
| 27017 | MongoDB |
| 3000–3999 | Frontend applications |
| 5000–5999 | Backend applications |

If you use a custom SSH port, replace 22 with your actual SSH port before enabling the firewall.

```bash
ufw allow 22/tcp
```

```bash
ufw allow 80/tcp
```

```bash
ufw allow 443/tcp
```

```bash
ufw enable
```

Type `y` and press Enter if requested.

Keep your current Termius connection open.

Open another Termius connection and confirm you can still log in before closing the original connection.

**Never open MongoDB port 27017 publicly.**

---

## STEP 4 — Create One Deploy User

Skip this command if the deploy user already exists.

```bash
adduser --disabled-password --gecos "" deploy
```

This creates the following directory.

```text
/home/deploy
```

---

## STEP 5 — Configure Automatic PM2 Recovery

This allows saved applications to start automatically after a VPS reboot.

Skip this command if deploy already has PM2 startup configured.

```bash
echo '@reboot deploy /bin/bash -c "source /home/deploy/.nvm/nvm.sh && pm2 resurrect"' > /etc/cron.d/deploy-pm2
```

---

## STEP 6 — Switch to Deploy User

```bash
sudo -iu deploy
```

Your terminal should now show something similar to:

```text
deploy@your-server:~$
```

---

## STEP 7 — Install NVM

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

## STEP 8 — Install Node.js

```bash
nvm install 22
```

```bash
nvm alias default 22
```

---

## STEP 9 — Install PM2

```bash
npm install -g pm2@6
```

---

## STEP 10 — Create Required Folders

```bash
install -d -m 700 ~/.ssh ~/projects
```

---

## STEP 11 — Generate GitHub SSH Key

You only need one GitHub SSH key for all repositories accessible to your GitHub account.

This key is separate from your Termius login key.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C production-vps
```

Enter a passphrase.

Enter the same passphrase again.

Remember this passphrase because GitHub operations may ask for it later.

If asked to overwrite an existing SSH key, answer `no`.

---

## STEP 12 — Copy Public SSH Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire output starting with:

```text
ssh-ed25519
```

---

## STEP 13 — Add SSH Key to GitHub

1. Open GitHub.
2. Click your profile picture.
3. Open Settings.
4. Open SSH and GPG keys.
5. Click New SSH key.

Direct link:

https://github.com/settings/keys

Enter the following information.

| Field | Value |
|---|---|
| Title | Production VPS |
| Key type | Authentication Key |
| Key | Paste your public SSH key |

Click Add SSH key.

If your organization requires SSO, authorize the SSH key for that organization.

Prefer a GitHub account with read-only repository access.

Never share your private SSH key.

---

## STEP 14 — Test GitHub Connection

```bash
ssh -T git@github.com
```

On the first connection, compare the displayed fingerprint with GitHub's official fingerprints.

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

If it matches, type:

```text
yes
```

Enter your SSH key passphrase if requested.

Expected result:

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

This means the connection is successful.

The no-shell message and exit code 1 are normal.

---

## STEP 15 — Return to Root

```bash
exit
```

---

# INSTALL SELF-HOSTED MONGODB

Complete Steps 15A–15E only once per VPS.

You can reuse the same MongoDB installation for every future project.

---

## STEP 15A — Install Docker

You must be connected as root.

### Check CPU Compatibility

```bash
grep -qm1 -w avx /proc/cpuinfo && echo Ready || echo 'STOP: AVX unavailable'
```

Expected result:

```text
Ready
```

If AVX is unavailable, stop. Your VPS CPU configuration is incompatible with this MongoDB installation.

### Install Docker

Skip the installation command if Docker is already installed.

```bash
apt update
```

```bash
apt install -y docker.io cron iproute2
```

```bash
systemctl enable --now docker cron
```

### Check Docker

```bash
docker version
```

Confirm the Docker Server version is 28 or newer before proceeding. For older versions, use the [Docker Ubuntu installer](https://docs.docker.com/engine/install/ubuntu/) and verify again. See [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/) for the localhost caveat on older releases.

Do not add the deploy user to the Docker group.

### Check MongoDB Port

```bash
ss -Hlt 'sport = :27017'
```

If nothing appears, continue.

If another MongoDB server is already listening, stop and inspect the existing installation.

### Check Existing Containers

```bash
docker ps -a
```

### Check Existing Storage Volumes

```bash
docker volume ls
```

If any of the following already exist, stop before creating another installation.

```text
mongo-rs
mongo-data
mongo-config
```

Do not delete existing database volumes.

---

## STEP 15B — Install MongoDB Community Edition

### Download MongoDB

```bash
docker pull mongo:8.0
```

Wait until the download finishes.

### Create MongoDB Data Storage

```bash
docker volume create mongo-data
```

### Create MongoDB Configuration Storage

```bash
docker volume create mongo-config
```

These volumes keep your database and replica set key persistent across container restarts.

### Generate Private Replica Set Key

Copy the entire command box.

```bash
docker run --rm -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint bash mongo:8.0 -ec 'test ! -e /data/configdb/rs.key; test ! -e /data/db/WiredTiger; openssl rand -base64 512 > /data/configdb/rs.key; chmod 400 /data/configdb/rs.key; chown mongodb:mongodb /data/db /data/configdb /data/configdb/rs.key'
```

This generates the internal authentication key required by the replica set.

Run this command only once.

---

## STEP 15C — Start MongoDB

### Create a Dedicated Docker Network

```bash
docker network create mongo-private
```

Do not attach other application containers to this network.

### Start MongoDB With Authentication

Copy the entire following command.

```bash
docker run -d --restart unless-stopped --name mongo-rs --network mongo-private -p 127.0.0.1:27017:27017 --user mongodb -e HOME=/tmp -v mongo-data:/data/db -v mongo-config:/data/configdb --entrypoint mongod mongo:8.0 --bind_ip_all --replSet rs0 --auth --keyFile /data/configdb/rs.key
```

Wait approximately 15 seconds.

### Confirm MongoDB Is Running Locally

```bash
docker port mongo-rs 27017
```

Expected result:

```text
127.0.0.1:27017
```

The `--bind_ip_all` setting applies inside the dedicated Docker network.

The VPS publishes MongoDB only on its localhost address.

**Do not change the port mapping to 0.0.0.0 or remove the 127.0.0.1 prefix.**

---

## STEP 15D — Initialize MongoDB Replica Set

Run this command only once.

```bash
docker exec mongo-rs mongosh --quiet --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

Expected result:

```text
{ ok: 1 }
```

Wait approximately 10 seconds.

### Confirm Replica Set Is Ready

```bash
docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'
```

Expected result:

```text
true
```

If it returns false, wait a few seconds and repeat the last command.

Do not continue until it returns true.

---

## STEP 15E — Create MongoDB Administrator

Create the administrator immediately after initializing the replica set.

This account will manage your databases and database users.

### Administrator Information

| Setting | Value |
|---|---|
| Username | siteAdmin |
| Authentication database | admin |
| Permission | root |
| Password | Your own secure password |

Generate a strong, unique password using your password manager.

Save it securely.

### Create Administrator

```bash
docker exec -it mongo-rs mongosh admin --quiet --eval 'db.createUser({user:"siteAdmin",pwd:passwordPrompt(),roles:["root"]})'
```

Enter your administrator password when prompted.

Your password will remain hidden while typing.

Expected result includes:

```text
ok: 1
```

### Test Administrator Login

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print(db.hello().setName,db.hello().isWritablePrimary)'
```

Enter your MongoDB administrator password.

Expected result:

```text
rs0 true
```

### Important

- Save the administrator password in your password manager.
- Never use this administrator account inside application .env files.
- Never share this password with another project.
- Never commit this password to GitHub.
- Configure the backup section backups before accepting production data.

---

# ✅ INITIAL VPS AND MONGODB SETUP COMPLETE

Your VPS now has:

- Node.js
- npm
- PM2
- Nginx
- Certbot
- GitHub SSH access
- Docker
- MongoDB Community Edition
- MongoDB authentication
- MongoDB replica set
- Persistent database storage
- Automatic MongoDB restart

Next complete [backups](#backups), then return to Part 2. You do not need to repeat Part 1 for another project.

<a id="install"></a>
# Part 2 — Install the project command once

Use a root Termius session. If you used an earlier version of the guide, confirm the prerequisites in Part 1, including Docker 28+, Node 22, SSH access for deploy, and the daily backup. Install Python and set up a certificate renewal hook.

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

Paste the following **single box once**. It installs a root-owned command. Application code, SSH, npm, Prisma and PM2 run as deploy. Root handles only system tasks. If the destination already exists, inspect it before replacing anything.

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
    fe = dict(os.environ, **settings['frontend'])
    fe.update(PORT=str(c['fp']), HOSTNAME='127.0.0.1', NODE_ENV='production')
    run('node','-e', """
const env = require('node:util').parseEnv(require('fs').readFileSync('.env','utf8'));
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

def deploy_project():
    mode = sys.argv[1:] or ['new']
    check(mode in (['new'],['resume'],['rebuild'],['update']), 'Use new, resume, update or rebuild')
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
        as_deploy(c,'prepare')
        save('env')
    else:
        check(file.exists(), 'Unknown project')
        c = json.loads(file.read_text())
    print('Backend port',c['bp'],'Frontend port',c['fp'])
    if mode in (['rebuild'],['update']):
        check(c['step']=='done', 'Use resume first')
        run('/etc/cron.daily/mongo-backup')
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

<a id="deploy"></a>
# Part 3 — Deploy a new project

### 1. Point DNS to the VPS

Set two DNS-only A records, for example `shop.example.com` and `api.shop.example.com`, to the VPS IPv4 address. This configuration listens on IPv4. Remove stale AAAA records for those names. Confirm both resolve to the correct server and ports 80 and 443 are reachable. Choose fresh hostnames without existing Nginx routes, wildcard conflicts or certificates.

### 2. Get the reviewed revision on your computer

Run this in the **local, trusted project folder** after review and publication. For split projects run it once per repo. The output looks like `owner/shop@<40 hex digits>`. Keep the entire line. Never copy an unreviewed hash from the live branch. The installer checks GitHub main against this value before checking out files.

For this starter follow [Git security](../RULEBOOK.md#git-security-mandatory-always-apply) and the [command checklist](../GUIDELINE.md#git-security-how-to) on the trusted workstation first. Verify the intended owner, main branch, changes and GitHub checks, including both sides and incoming history for updates. This helper also checks the local guard against its workflow pin. On independent repos without the starter guard, complete your own code and dependency review before using the helper. A matching hash identifies the reviewed code. It cannot determine whether the code is safe.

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

If there is no final revision line, stop. Resolve local edits, a missing scanner, an unexpected branch or a failed review on your workstation. Never use the incoming scanner as a workaround.

### 3. Run one command as root

Generate and save a unique 40-character project database password using only letters and numbers. Keep your siteAdmin password handy.

```bash
vps-project
```

| Prompt | Enter |
|---|---|
| Project name | `shop` or another unused lowercase name up to 32 characters. Start with a letter or digit. Hyphens and underscores are allowed. |
| Website hostname | `shop.example.com` without a protocol or slash |
| API hostname | `api.shop.example.com` |
| Full project or backend | Paste the reviewed revision line. Unlock the deploy SSH key if asked. |
| Frontend | Only for split repositories. Paste the frontend revision line. |
| Nano | Only when an app has no .env. Follow the next section. |
| MongoDB login | Enter the siteAdmin password, then the new project password, then repeat the project password for the application. |
| Certbot | On first use, provide a working email and review the terms. |

The script rejects partial layouts. It checks both applications before putting the project directory in place. It reserves available backend and frontend ports starting at 5000 and 3000, creates `app_shop` with a dedicated `user_shop`, installs dependencies, generates Prisma Client, applies the initial schema, builds both apps and saves PM2. It tests loopback, requests HTTPS for both names and checks both public URLs. A refusal or failed check means stop and read [recovery](#operate).

### How the environment works

Each app is checked independently with `git ls-files -- .env` inside its own directory. Both are tracked in this starter. The command keeps them in place and sets mode 600. It preserves an existing untracked file on retry. If a tracked file is missing it stops. If no file is tracked or present, Nano opens a new file with the exact key names from this starter. Fill the values privately. Save with **Ctrl+O**, **Enter**, **Ctrl+X**. Never paste credentials into chat or shell commands.

- For backend setup, enter project-specific signing secrets, expiry settings, bcrypt cost and credentials for the providers used by your app. Use fresh production credentials. Keep unused keys present. Never put secrets in the frontend. Keep all five frontend keys present. The installer supplies their values during build and launch.
- Leave the following backend fields blank in a new template if desired. The installer supplies `DATABASE_URL`, `NODE_ENV`, `PORT`, `FRONTEND_BASE_URL`, `RESET_PASS_LINK`, `GOOGLE_CALLBACK_URL` and `FACEBOOK_CALLBACK_URL`. It also passes `VPS_MODE=true` at runtime. Tracked files remain byte-for-byte unchanged. The VPS values take precedence so a committed development URL cannot redirect Prisma to a different database.
- Private overrides live in `/home/deploy/.config/vps-project/shop.json`. Keep this file, PM2 dumps, logs and repository access private. Anyone with repository read access can read tracked credentials. Projects under the same Linux account share its access. Use separate hosts for mutually untrusted projects.
- Browser requests use `https://shop.example.com/api/v1` for both public API URL keys and `wss://shop.example.com/ws` for sockets. Nginx forwards both to Express. This avoids a cross-origin browser request with the starter's localhost-only CORS list. The API hostname remains available to non-browser clients. Register `https://shop.example.com/api/v1/auth/google/callback` and the corresponding Facebook callback with your providers if enabled.
- The [Next.js standalone server](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) needs static assets and public files copied beside it. The command handles that and also supports ordinary Next.js server builds. The [Nginx WebSocket proxy](https://nginx.org/en/docs/http/websocket.html) forwards upgrade headers.

### 4. Verify before accepting users

Open both HTTPS URLs. Expect the website and a successful API response on the API homepage. In browser developer tools check that login calls the website's `/api/v1/` path, no request targets localhost, and the socket gets HTTP 101. Test a new account, login, a database write, password recovery and the providers you use. Check backups. Verify certificate renewal as root.

```bash
certbot renew --dry-run
```

<a id="operate"></a>
# Part 4 — Updates and recovery

Run these commands as root, one at a time as needed. The project name is prompted each time.

| Situation | Command |
|---|---|
| Interrupted deployment after the project was registered | `vps-project resume` |
| New reviewed main commit | `vps-project update` |
| Rebuild installed revisions after an env edit or a failed update | `vps-project rebuild` |
| PM2 status | `sudo -iu deploy bash -c '. ~/.nvm/nvm.sh && pm2 list'` |
| MongoDB container | `docker ps -a --filter name=mongo-rs` |
| MongoDB primary | `docker exec mongo-rs mongosh --quiet --eval 'db.hello().isWritablePrimary'` |
| HTTPS or proxy problem | `nginx -t && certbot certificates` |
| Resource problems | `free -h && df -h && docker stats --no-stream` |

**Updates** run a backup first. Use a maintenance window. This is an in-place rebuild of both apps, with possible downtime. Record the old revisions and take a VPS snapshot first. Get the new revision line from Part 3. One repo gets one prompt. Split repositories get two, and Enter keeps the current revision. The updater fetches only main, checks ancestry, rejects incoming environment and Prisma schema differences, then checks out reviewed commits in detached mode. It never publishes from the VPS. If a checkout or build fails, inspect both installed revisions before rebuilding. Restore the pre-update snapshot in isolation if you need to roll back. Preserve any new database writes.

**Environment or database changes** require separate review. Never run Prisma manually against the tracked development URL. Back up first, compare environment keys without printing values, and plan schema changes against the intended project database in staging. Avoid automatic resets and data-loss flags. For a private local correction, use the deploy account, open the relevant file in Nano and run a rebuild. Keep tracked changes in the reviewed source workflow. An edited tracked file will block automatic updates.

```bash
sudo -iu deploy
```

```bash
read -rp 'Project name: ' APP
cd "$HOME/projects/${APP:?}" && pwd
```

Confirm the directory before using any of these commands. Run just the one you need. Inspect logs privately.

| Task | Command |
|---|---|
| Check backend logs | `pm2 logs "$APP-backend" --lines 30 --nostream` |
| Check frontend logs | `pm2 logs "$APP-frontend" --lines 30 --nostream` |
| Correct an unfinished template | `nano backend/.env` or `nano frontend/.env` |
| Correct a mistyped database password in the private URI | `nano "$HOME/.config/vps-project/$APP.json"` |
| Return to root | `exit` |

**If something stops**

- Before registration, check SSH, permissions, the two lockfiles, branch and revision. Retry `vps-project` only if no folder or registration exists. Never delete a project to clear an error.
- After registration, correct the problem and use `vps-project resume`. The root checkpoint is `/var/lib/vps-project/shop.json`. A disconnect between creating a database account and saving the checkpoint needs manual verification. Do not recreate or drop an existing user or database.
- A 502 means check PM2, application logs and loopback ports with `ss -lnt`. For TLS errors check DNS, ports, certificate names and existing server blocks. Keep the database and application ports closed externally. Do not expose a wildcard listener to fix a failed loopback check.
- To restart a stopped database use `docker start mongo-rs`. Inspect `docker logs --tail 50 mongo-rs` privately. Confirm it is primary before restarting applications. Do not recreate the key, replica set or volumes.

<a id="migration"></a>
# Part 5 — Existing database migration

Changing a URI or running Prisma does not transfer records. Keep existing deployments outside this new-project installer. Take and verify a backup, rehearse a restore on an isolated replica set, pause writes and workers, then transfer the intended application's collections and indexes with compatible MongoDB tools. Exclude system users and unrelated databases. Verify counts, indexes and access, explicitly review the target URI and application secrets, then test reads and writes before switching traffic. Keep the original available for rollback and reconcile writes before switching back.

<a id="backups"></a>

# Part 6 — AUTOMATIC MONGODB BACKUPS

Complete this part once per VPS before accepting production data.

This configuration creates daily compressed backups of all databases.

Backups are stored in:

```text
/var/backups/mongo/
```

The backup system keeps approximately seven days of completed local backups.

IMPORTANT:

Local backups protect against some accidental changes.

They cannot protect you if the entire VPS is destroyed or becomes inaccessible.

Keep encrypted copies outside your VPS as well.

---

## STEP 1 — Create Backup Database User

Open a fresh Termius connection as root.

Generate another unique 40-character password using letters and numbers in your password manager.

Save it as your MongoDB backup password.

Run:

```bash
docker exec -it mongo-rs mongosh admin -u siteAdmin --quiet --eval 'print("Enter backup password"); db.createUser({user:"dailyBackup",pwd:passwordPrompt(),roles:["backup"]})'
```

Enter:

1. Your MongoDB administrator password.
2. Your new backup password.

Run this command only once.

---

## STEP 2 — Securely Save Backup Credentials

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

Enter the same 40-character backup password from the previous step.

The password is saved in a root-only configuration file.

---

## STEP 3 — Create Backup Directory

```bash
install -d -m 700 /var/backups/mongo
```

---

## STEP 4 — Create Automatic Daily Backup Script

Copy the entire command box, including the final EOF.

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

---

## STEP 5 — Enable Backup Script

```bash
chmod 700 /etc/cron.daily/mongo-backup
```

---

## STEP 6 — Run Your First Backup

```bash
/etc/cron.daily/mongo-backup
```

Wait for the backup to finish successfully.

---

## STEP 7 — Confirm Backup Was Created

```bash
ls -lh /var/backups/mongo
```

Expected example:

```text
rs0-2026-12-22-020000.gz
```

Only completed `.gz` files count as successful backups.

A `.partial` file indicates an unfinished or failed backup.

---

## STEP 8 — Protect Your Backups

Arrange encrypted daily backup copies to an independent storage location.

Possible options include:

- Separate backup VPS
- Amazon S3
- Backblaze B2
- Cloud storage with appropriate encryption
- Managed off-server backup service

Your database backup may contain sensitive application records and database authentication information.

Keep backup files private.

Regularly test restoring backups on a separate, isolated MongoDB installation.

Monitor backup failures and available disk space.

---

## Manual Backup Before Important Changes

Whenever you need to create an additional backup, run as root:

```bash
/etc/cron.daily/mongo-backup
```

Verify the backup:

```bash
ls -lh /var/backups/mongo
```
