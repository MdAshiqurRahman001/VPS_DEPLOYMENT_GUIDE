# Deploy an Express API to Ubuntu 24.04 LTS

**First deployment** · GitHub → Node.js 22 + TypeScript + Prisma → MongoDB → PM2 → Nginx → HTTPS

Follow **01 through 17 once**, in order. Stop at **Deployment complete**. Everything after that is for a future update or a specific failure. A Git push alone will not deploy this app.

> [!IMPORTANT]
> Run one box at a time. Check the result before copying the next box. If any command fails, stop even if a later line prints success. Never paste the entire README into a terminal. Keep your last working SSH session open until a new one succeeds.

## 01 · Prepare a private copy of this README

Confirm these requirements before changing the server.

- [ ] A **fresh, dedicated Ubuntu Server 24.04 LTS** VPS, public IPv4, SSH port 22, root or ubuntu login, sudo and a working provider recovery console. Start with 2 vCPU and 4 GB RAM for a small combined build and database host. Existing servers and databases need a separate migration plan.
- [ ] A hostname you control, permission to edit DNS, GitHub repository settings access and a password manager.
- [ ] A trusted, tested single Express project at the repository root. It uses Node 22, TypeScript, one committed lockfile, a build script, a MongoDB-compatible Prisma version and prisma/schema.prisma. The production entry runs directly with Node. Verify these in package.json and CI. For a Next.js-only app see the separate adaptation at the end before starting.
- [ ] A **new empty** application database. Choose local MongoDB 8.0 or Atlas. Confirm whether your app uses Redis and whether it also has a separate BullMQ worker. Do not guess these from the examples.
- [ ] A public health endpoint that returns HTTP 200, plus a way to create and read a harmless test record. Verify the application listens on 127.0.0.1 and reads PORT. An example follows the settings table.

### Replace the settings once

Save this file privately. In your editor use **Replace All** with case sensitivity on and regular expressions off. Replace each token below throughout the file, including in code blocks. Enter the replacement without surrounding quotes or backticks. Keep all passwords, keys and connection strings out of the README.

| Find | Example replacement | Meaning |
|---|---|---|
| `VPS_IPV4` | `203.0.113.10` | Your real public IPv4 |
| `API_HOSTNAME` | `api.example.com` | Full DNS name without scheme or slash |
| `REPO_SLUG` | `owner/my-api` | Owner and repository without .git |
| `DEPLOY_BRANCH` | `main` | Approved branch |
| `ENTRY_FILE` | `dist/server.js` | Relative compiled JavaScript path |
| `HEALTH_ROUTE` | `health` | Public route without its first slash |
| `CERT_EMAIL` | `ops@example.com` | Monitored certificate email address |

Use simple literal values with no spaces, quotes, shell operators or query strings. The examples are illustrative. Keep the app port `5000`, Linux user `deploy`, PM2 name `my-api`, database `my_database` and directory `~/app` as written. If your app needs a different port, replace every occurrence of `5000` with the same free unprivileged port. If you use a worker, replace `dist/workers/reminder.worker.js` with its actual compiled path.

### Know where to type

| Label | Where you work |
|---|---|
| **LOCAL** | A terminal on your own computer using Bash on Linux, macOS or Windows WSL |
| **CONSOLE** | The provider's browser-based recovery console |
| **ROOT · A** | First SSH window, signed in as root |
| **VPS · B** | Second SSH window, signed in as deploy. Use this for all later server commands. |
| **MONGOSH** | MongoDB prompt inside B, until you type exit |
| **FILE** | Text to enter in nano, never directly into Bash |

Copy a multiline command through its final line, including a closing EOF. At password prompts type only the requested password. Hidden typing is normal. In nano press Ctrl+O, Enter, then Ctrl+X. Leave collapsed sections closed unless their title applies. If reading raw Markdown, skip from an inapplicable summary to its closing details tag.

<details>
<summary>Only if the Express listener or health route needs changing</summary>

For Express, make sure the actual server listens on loopback. If needed, adapt this example in the source project, test it and push the change to the deployment branch. Place the route before authentication or catch-all handlers. Replace the existing listener. Do not start two listeners.

```typescript
app.set('trust proxy', 'loopback')
app.get('/HEALTH_ROUTE', (_req, res) => res.status(200).json({ ok: true }))
app.listen(Number(process.env.PORT || 5000), '127.0.0.1')
```

This route tests HTTP availability. Test a database-backed operation separately. Configure the production CORS origin and secure cookies in your app if it serves a separate frontend. Never return credentials or stack traces from health checks.

</details>

**Pass** — Search the file for each original token from the table. None should remain. You should know your branch, entry file, database choice and worker requirements.

## 02 · Create a key and point DNS

**LOCAL** — Open window A. Check for an existing dedicated key. If the file exists, reuse it or choose a different filename everywhere. Decline any overwrite prompt.

```bash
ls -l ~/.ssh/vps_prod*
```

A “No such file or directory” message here is expected on first use. If no files match, generate the pair. Enter a strong passphrase twice.

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/vps_prod -C "production-vps"
```

```bash
cat ~/.ssh/vps_prod.pub
```

**Provider dashboard** — Add the entire single public line starting with ssh-ed25519 when provisioning the VPS. Keep the file without .pub on your computer. Allow inbound TCP 22 from your administrative IP, and TCP 80 and 443 from the internet. Leave 5000, 27017 and 6379 closed. Keep outbound DNS, HTTPS, package downloads, time sync, GitHub SSH and any Atlas connections available.

**DNS dashboard** — Add an A record for `API_HOSTNAME` pointing to `VPS_IPV4`. Many providers want just the host portion, such as api. Choose automatic TTL and DNS-only mode. Resolve conflicting records first. Publish AAAA only after configuring and testing IPv6 end to end. Leave the record DNS-only throughout this walkthrough.

**Checkpoint** — Wait for provisioning to finish. Open the provider's web console and confirm you can sign in independently of SSH. **CONSOLE** — In that console obtain the host fingerprint.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

## 03 · Establish a second login

**LOCAL, window A** — Connect and compare the ED25519 fingerprint with the console before accepting. If your provider supplies an ubuntu user, change `root@` to `ubuntu@` in this command and run `sudo -i` before the root steps.

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes root@VPS_IPV4
```

**ROOT · A** — Verify Ubuntu 24.04, check capacity and bring packages up to date. Review proposed package changes. For a small combined build and database host, start with 2 vCPU and 4 GB RAM and measure actual usage.

```bash
cat /etc/os-release
free -h
df -h /
```

Confirm Ubuntu 24.04 and sufficient free space. Then review the proposed upgrades and answer y if appropriate.

```bash
apt update && apt upgrade
```

If the upgrade succeeds, continue in A.

```bash
apt install -y sudo git curl ca-certificates gnupg openssl build-essential python3 ufw dnsutils nano unattended-upgrades
ss -ltnp
```

Verify SSH listens on 22. If an update requests a reboot, run `reboot`, wait for the server and reconnect as in window A before continuing.

```bash
adduser deploy
```

Set a strong password for sudo, save it and press Enter for optional profile fields. Confirm the details. Then run the following in A.

```bash
usermod -aG sudo deploy
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
touch /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
nano /home/deploy/.ssh/authorized_keys
```

In nano paste only the public line from step 02, save and exit. Check that the key is on a single line.

**LOCAL, window B** — Keep A open. Use this same command every time the guide says reconnect.

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

**VPS, window B**

```bash
whoami
sudo whoami
```

**Checkpoint** — Expect deploy then root. The password requested by sudo is the deploy password. Fix access before touching the firewall.

## 04 · Secure access without a lockout

**VPS · B** — Check for unexpected existing rules. On a fresh host, add all three allowances before enabling UFW. Answer y when prompted.

```bash
sudo ufw show added
```

Stop if there are unexpected rules. Otherwise run the following.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Answer y. After UFW finishes, check the live rules.

```bash
sudo ufw status verbose
```

**LOCAL · C** — Open a new terminal and run this command.

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

**VPS · C** — Check sudo, then close just C with `exit`. Keep A and B connected.

```bash
sudo whoami
```

Expect root. Return to B.

**VPS · B** — Ubuntu reads early SSH settings first. Check the effective values even if the file looks correct.

```bash
sudo tee /etc/ssh/sshd_config.d/00-production.conf >/dev/null <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF
sudo sshd -t && sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

Expect yes for public keys and no for the other three. If different, inspect `sudo grep -nE 'Include|Match|Authentication|PermitRootLogin' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf` for overrides. Reload only after validation.

```bash
sudo sshd -t && sudo systemctl reload ssh
```

**LOCAL · C** — Open a new terminal and run this command.

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

**VPS · C** — Check sudo, then close just C with `exit`. Keep A and B connected.

```bash
sudo whoami
```

Expect root. If this fails, use **SSH recovery** in the appendix from A. After success, close A with `exit`. Keep B open. Use a separate local window for later LOCAL commands.

## 05 · Give the server read-only GitHub access

**VPS · B** — Use a separate key per repository. For unattended pulls, leave this key's passphrase empty and limit it to read-only access. Do not overwrite an existing key.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_api -C "production-read-only"
cat ~/.ssh/github_api.pub
```

**GitHub** — Open the repository → Settings → Deploy keys → Add deploy key. Paste the new public line, give it a title and leave write access unchecked. If organization policy blocks deploy keys, obtain an approved read-only credential.

**VPS · B** — On a first connection compare the displayed host key with [GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) before accepting.

```bash
cat >> ~/.ssh/config <<'EOF'
Host github-api
  HostName github.com
  User git
  IdentityFile ~/.ssh/github_api
  IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config
git ls-remote --exit-code github-api:REPO_SLUG.git refs/heads/DEPLOY_BRANCH
```

**Checkpoint** — Expect a commit hash and the branch name.

## 06 · Inspect the project before installing anything

**VPS · B** — Use a clean directory for each release. Keep secrets and persistent uploads outside those directories.

```bash
install -d -m 700 ~/app ~/app/releases ~/app/shared
git clone --branch DEPLOY_BRANCH --single-branch github-api:REPO_SLUG.git ~/app/source
cd ~/app/source && git log -1 --oneline
ls -la
cat package.json
git ls-files '.env' '.env.production' '.env.local'
```

**Checkpoint** — Confirm the expected commit, package manager, Node engines, scripts, lockfile and schema. The last command should print nothing. If secrets were committed, rotate them and clean the repository before deployment. Read the example environment file and review install, postinstall, build and start scripts for implicit database changes. Only run trusted code.

## 07 · Install a compatible Node runtime

**VPS · B** — This example uses NVM and Node 22. Confirm the project supports this major. Check .nvmrc, package.json and CI. If these disagree, resolve that first. Avoid running npm or PM2 with sudo.

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
cat >> ~/.bashrc <<'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
EOF
export NVM_DIR="$HOME/.nvm"
. "$NVM_DIR/nvm.sh"
nvm install 22
nvm alias default "$(node -v)"
node -v
npm -v
npm install -g pm2
pm2 -v
command -v node
```

**Checkpoint** — Node resolves under /home/deploy/.nvm. Open a fresh LOCAL window to verify login persistence.

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

In that new SSH session run the following.

```bash
node -v && pm2 -v
```

Expect Node v22 and a PM2 version. Close only this test connection with `exit` and return to B. After changing Node versions, reinstall global tools, rebuild native dependencies, regenerate PM2 startup and repeat the reboot test.

## 08 · Set up one MongoDB database

Open **exactly one** section. Complete it before continuing to 09. For a local database use B.

<details>
<summary>08A · Atlas users only — configure the managed cluster</summary>

In Atlas create or select a cluster that supports transactions. Under Network Access add only the VPS's actual outbound public IP as a /32. Confirm the egress address with your provider if NAT is involved. Allow outbound traffic to the cluster.

1. Under Database Access create a password-authenticated database user with readWrite on my_database only. Generate a long random password in your password manager.
2. Choose Connect → Drivers → Node.js. Copy the supplied SRV connection string into the password manager. Insert the database name between the final slash and the query string. Preserve the supplied cluster hostname, authentication source and options. Percent-encode special characters in username and password once. A random 64-character hexadecimal password avoids encoding issues.
3. Enable backups on a supported tier, set retention and schedule a test restore to a separate cluster. If backups are unavailable, arrange a verified external backup before accepting real data.

**Checkpoint** — Wait for the cluster and IP rule to become active. Use this URI in step 10. Step 11 tests Prisma connectivity. Continue to 09.

</details>

<details>
<summary>08B · Local MongoDB users only — install and secure MongoDB 8.0</summary>

A single-member replica set supports Prisma transactions but cannot survive host loss. On x86, verify AVX support. For ARM, confirm CPU compatibility in the [MongoDB production notes](https://www.mongodb.com/docs/manual/administration/production-notes/). Use a supported platform or Atlas if unsure.

```bash
dpkg --print-architecture
lscpu | grep -E 'Architecture|avx'
curl -fsSL https://pgp.mongodb.com/server-8.0.asc -o ~/mongo-8.asc
gpg --show-keys --fingerprint ~/mongo-8.asc
```

Compare with the official key. Expected fingerprint at preparation time is `4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05`. Investigate a mismatch before proceeding.

```bash
gpg --dearmor < ~/mongo-8.asc | sudo tee /usr/share/keyrings/mongodb-server-8.0.gpg >/dev/null
sudo chmod 644 /usr/share/keyrings/mongodb-server-8.0.gpg
echo 'deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse' | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update && sudo apt install -y mongodb-org
sudo systemctl stop mongod
sudo cp -an /etc/mongod.conf /etc/mongod.conf.original
sudo sh -c 'set -Ce; umask 077; openssl rand -base64 756 > /etc/mongodb-keyfile'
sudo chown mongodb:mongodb /etc/mongodb-keyfile
sudo chmod 400 /etc/mongodb-keyfile
sudo nano /etc/mongod.conf
```

**FILE · /etc/mongod.conf** — Keep existing storage and logging settings. Edit existing sections in place, including commented headings. Each top-level key must occur once. Use spaces only. Never regenerate an existing replica keyfile.

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
security:
  authorization: enabled
  keyFile: /etc/mongodb-keyfile
replication:
  replSetName: rs0
```

**VPS · B**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mongod
sudo systemctl is-active mongod
sudo ss -ltnp | grep 27017
```

Expect active and 127.0.0.1 only. Now open the database shell.

```bash
mongosh --host 127.0.0.1
```

**MONGOSH**, initialize once on a new installation with no users. MongoDB's localhost exception permits the first administrator setup.

```javascript
rs.initiate({_id:"rs0", members:[{_id:0,host:"localhost:27017"}]})
```

Wait a few seconds. Repeat only this check until true.

```javascript
db.hello().isWritablePrimary
```

Generate three independent random passwords in your password manager for siteAdmin, appUser and backupUser. Use 64 random hexadecimal characters for appUser. Paste each password only when prompted. Run the following blocks one at a time.

```javascript
use admin
db.createUser({user:"siteAdmin",pwd:passwordPrompt(),roles:[{role:"root",db:"admin"}]})
```

```javascript
db.auth("siteAdmin",passwordPrompt())
```

After authentication succeeds, create a separate read-only dump user and the application user.

```javascript
use my_database
db.createUser({user:"backupUser",pwd:passwordPrompt(),roles:[{role:"read",db:"my_database"}]})
```

```javascript
db.createUser({user:"appUser",pwd:passwordPrompt(),roles:[{role:"readWrite",db:"my_database"}]})
```

```javascript
exit
```

**VPS · B** — Enter the application password when prompted. Expect a list of collections, possibly empty.

```bash
mongosh 'mongodb://127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0' -u appUser --eval 'db.getCollectionNames()' -p
```

If the server fails, check `sudo tail -60 /var/log/mongodb/mongod.log`. Never delete the data directory to fix startup.

</details>

## 09 · Check whether Redis is required

If the app does not use Redis, continue to 10. Otherwise complete the section below.

<details>
<summary>Redis or BullMQ users only — install Redis</summary>

**VPS · B** — Skip if the project uses neither Redis nor BullMQ. This setup assumes a dedicated host with trusted local users. For a shared host use Redis ACLs and configure credentials in every client.

```bash
sudo apt install -y redis-server
sudo cp -an /etc/redis/redis.conf /etc/redis/redis.conf.original
sudo nano /etc/redis/redis.conf
```

Edit the existing directives. For durable BullMQ jobs use the following settings. Monitor memory and disk, since noeviction rejects writes when the memory limit is reached.

```text
bind 127.0.0.1
protected-mode yes
appendonly yes
appendfsync everysec
maxmemory-policy noeviction
```

```bash
sudo systemctl enable redis-server
sudo systemctl restart redis-server
redis-cli ping
redis-cli CONFIG GET maxmemory-policy
sudo ss -ltnp | grep 6379
```

**Checkpoint** — Expect PONG, noeviction and loopback only. AOF can lose recent writes. Back up queue data separately if jobs cannot be reconstructed. Avoid mixing evictable cache data with persistent jobs on this instance.

</details>

## 10 · Create the shared environment file

**VPS · B** — Keep credentials out of shell history, source control and PM2 configuration.

```bash
umask 077
touch ~/app/shared/.env
chmod 600 ~/app/shared/.env
nano ~/app/shared/.env
```

**FILE · ~/app/shared/.env** — Match the repository's exact variable names. In nano only, replace both CHANGE_ME values. For local MongoDB use the appUser password from 08B, never siteAdmin. For Atlas replace the whole DATABASE_URL value with the URI from 08A. Generate a separate signing secret of at least 32 random bytes in the password manager. Omit unused variables and supply any required mail, storage, callback and frontend settings.

```dotenv
NODE_ENV=production
HOST=127.0.0.1
PORT=5000
DATABASE_URL="mongodb://appUser:CHANGE_ME@127.0.0.1:27017/my_database?authSource=my_database&replicaSet=rs0"
JWT_SECRET="CHANGE_ME"
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

Save the file and exit nano. Use simple KEY=value lines compatible with Node's --env-file and Prisma. Avoid shell expansion or interpolated values. Never source this file as a shell script. Keep a separate encrypted copy for recovery.

```bash
stat -c '%a %U' ~/app/shared/.env
node --env-file="$HOME/app/shared/.env" -e 'if(!process.env.DATABASE_URL || require("fs").readFileSync(process.env.HOME+"/app/shared/.env","utf8").includes("CHANGE_ME")) throw Error("Finish .env"); console.log("Basic check passed")'
```

**Checkpoint** — Expect 600 deploy and Basic check passed. This checks presence only. Validate the actual required variables against the application.

## 11 · Build a release in isolation

**VPS · B** — Create the preparation script once. The following helper fetches the selected branch and records a candidate only after preparing a clean checkout. Keep this shell open for the remaining build steps.

```bash
cat > ~/app/prepare <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$HOME/app/source"
git fetch origin DEPLOY_BRANCH
sha=$(git rev-parse FETCH_HEAD)
dir="$HOME/app/releases/$(date -u +%Y%m%dT%H%M%SZ)-${sha:0:10}"
git worktree add --detach "$dir" "$sha"
cd "$dir"
test ! -e .env && test ! -L .env || { echo "Unexpected .env"; exit 1; }
ln -s "$HOME/app/shared/.env" .env
printf '%s\n' "$dir" > "$HOME/app/candidate"
git log -1 --oneline
EOF
chmod 700 ~/app/prepare
```

### 11.1 · Prepare the first checkout

Run this part on every release. **Stop on error** so an older candidate cannot be deployed by mistake. Verify the displayed commit against the approved GitHub commit before running install scripts.

```bash
~/app/prepare && cd "$(cat ~/app/candidate)" && pwd
```

### 11.2 · Install dependencies

Use the repository's lockfile. This helper selects one package manager, installs development dependencies for the build and uses the project’s own Prisma CLI. For pnpm and Yarn, confirm package.json pins the packageManager version. Use a node_modules installation. Stop if multiple lockfiles exist.

```bash
cat > ~/app/build <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(cat "$HOME/app/candidate")"
[[ "$PWD" == "$HOME/app/releases/"* ]]
test -r .env
shopt -s nullglob
files=()
for f in package-lock.json pnpm-lock.yaml yarn.lock; do
  if [[ -f "$f" ]]; then files+=("$f"); fi
done
[[ ${#files[@]} == 1 ]] || { echo "Expected exactly one lockfile"; exit 1; }
case "${files[0]}" in
  package-lock.json) npm ci --include=dev; build=(npm run build) ;;
  *)
    node -e 'if (!require("./package.json").packageManager) process.exit(1)'
    corepack enable
    if [[ -f pnpm-lock.yaml ]]; then
      pnpm install --frozen-lockfile
      build=(pnpm run build)
    else
      case "$(yarn --version)" in
        1.*) yarn install --frozen-lockfile ;;
        *) yarn install --immutable ;;
      esac
      build=(yarn build)
    fi ;;
esac
test -x ./node_modules/.bin/prisma
./node_modules/.bin/prisma validate
./node_modules/.bin/prisma generate
"${build[@]}"
test -s ENTRY_FILE
node --check ENTRY_FILE
echo "Build ready"
EOF
chmod 700 ~/app/build
~/app/build
```

**Checkpoint** — Expect Build ready. If output differs, inspect `find dist -name '*.js' | head -30` and the production script. Fix the entry path throughout. Run tests against a separate test database.

### 11.3 · Initialize the empty database once

**VPS · B** — Confirm the database name and host match the new database you chose. Verify prisma/schema.prisma reads DATABASE_URL and that no other database override is configured. This check masks credentials.

```bash
cd "$(cat ~/app/candidate)" && node --env-file=.env -e 'const u=new URL(process.env.DATABASE_URL); console.log(u.hostname,u.pathname)'
```

**Stop** if the target is unfamiliar, includes existing data or points at another environment. Expect your chosen host and /my_database. Prisma Migrate does not support MongoDB. Review the schema, then create the initial collections and indexes. Decline any reset or data-loss prompt.

```bash
./node_modules/.bin/prisma db push
```

**Pass** — Prisma reports the database is in sync. If it fails, do not start PM2.

## 12 · Start the API with PM2

**VPS · B** — Create this helper once. It starts the selected absolute release path. The directory must contain a verified build. A replacement briefly interrupts service. Use a maintenance window. No secrets go in the command line.

```bash
cat > ~/app/activate <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
dir=$(realpath -e "${1:?Pass a release path}")
[[ "$dir" == "$HOME/app/releases/"* ]]
cd "$dir"
test -s ENTRY_FILE
test -r .env
node --check ENTRY_FILE
if pm2 describe my-api >/dev/null 2>&1; then
  pm2 delete my-api
fi
pm2 start "$dir/ENTRY_FILE" --name my-api --cwd "$dir" \
  --node-args="--env-file=$HOME/app/shared/.env" --time --restart-delay 3000
EOF
chmod 700 ~/app/activate
~/app/activate "$(cat ~/app/candidate)"
```

**VPS · B** — Wait for startup. Run these checks twice, about 15 seconds apart.

```bash
pm2 status
pm2 logs my-api --lines 30 --nostream
sudo ss -ltnp | grep ':5000 '
curl -sS -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
```

**Checkpoint** — Expect online, stable restart count, 127.0.0.1:5000 and HTTP 200 with your expected body. If you see 0.0.0.0 or [::], fix the listener in source and rebuild. If it fails, stop here and use step 20. On first success record the running path.

```bash
cp ~/app/candidate ~/app/live
pm2 startup systemd
```

PM2 prints a sudo command containing the exact Node path. Confirm the generated line includes `-u deploy --hp /home/deploy`. Copy the entire printed sudo command into B and execute it once. Then save the process list as deploy.

```bash
pm2 save && sudo systemctl is-enabled pm2-deploy
```

Expect enabled. Install PM2 log rotation and verify the module comes online.

```bash
pm2 install pm2-logrotate &&
pm2 set pm2-logrotate:max_size 10M &&
pm2 set pm2-logrotate:retain 7 &&
pm2 save && pm2 status
```

**Checkpoint** — Expect the API and rotation module online. Protect ~/.pm2 and redact logs before sharing. PM2 dumps and logs may contain sensitive data.

## 13 · Route the domain through Nginx

**VPS · B** — Check DNS before requesting a certificate. Both resolvers should return the VPS address. AAAA should be empty for this IPv4 setup.

```bash
dig +short A API_HOSTNAME @1.1.1.1
dig +short A API_HOSTNAME @8.8.8.8
dig +short AAAA API_HOSTNAME
```

If DNS matches, install the web server and certificate client.

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
sudo systemctl enable --now nginx
```

Create the site once. The quoted EOF keeps Nginx variables intact. Only the health route is exposed during certificate setup. The proxy settings include WebSocket upgrades for later. The single public proxy overwrites incoming forwarding headers. Adjust the request size and timeout only if needed.

```bash
sudo tee /etc/nginx/sites-available/my-api >/dev/null <<'EOF'
map $http_upgrade $api_connection {
    default upgrade;
    '' close;
}
server {
    listen 80;
    server_name API_HOSTNAME;
    client_max_body_size 10m;

    location / { return 404; }
    location = /HEALTH_ROUTE {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $api_connection;
        proxy_read_timeout 90s;
    }
}
EOF
sudo ln -s /etc/nginx/sites-available/my-api /etc/nginx/sites-enabled/my-api
sudo nginx -t && sudo systemctl reload nginx
curl -i -H 'Host: API_HOSTNAME' http://127.0.0.1/HEALTH_ROUTE
```

**LOCAL** — Test public routing from outside the VPS. Send no credentials over plain HTTP.

```bash
curl -i --max-time 15 http://API_HOSTNAME/HEALTH_ROUTE
```

**Checkpoint** — Expect the same HTTP 200 body both times. If the default welcome page appears, check server_name and the enabled symlink. Keep the API restricted to this health route until TLS works.

## 14 · Enable HTTPS and verify renewal

**VPS · B** — Back up the working HTTP configuration. Review the Let's Encrypt terms when prompted. Request only the hostname already tested.

```bash
sudo cp -an /etc/nginx/sites-available/my-api /root/my-api.before-tls
sudo certbot --nginx -d API_HOSTNAME --email CERT_EMAIL --redirect
```

```bash
sudo nginx -t
sudo certbot certificates
sudo systemctl enable --now certbot.timer
systemctl list-timers certbot.timer
sudo certbot renew --dry-run
```

**LOCAL**

```bash
curl -sS -D - -o /dev/null http://API_HOSTNAME/HEALTH_ROUTE
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

**Checkpoint** — Expect a permanent redirect to HTTPS, valid TLS, HTTP 200 and successful simulated renewal.

### 14.1 · Open the rest of the API over HTTPS

**VPS · B** — Confirm production credentials, authorization rules and any required CORS restrictions are in place. Save the working HTTPS config and open the file.

```bash
sudo cp -an /etc/nginx/sites-available/my-api /root/my-api.health-only
sudo nano /etc/nginx/sites-available/my-api
```

**FILE** — Find the two adjacent lines below in the server block containing the TLS certificate.

```nginx
    location / { return 404; }
    location = /HEALTH_ROUTE {
```

Replace both lines with this single line. Keep the proxy settings, braces and Certbot changes intact.

```nginx
    location / {
```

**VPS · B** — Save and exit. Test before reloading.

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**LOCAL** — Verify the redirect and HTTPS response again.

```bash
curl -sS -D - -o /dev/null http://API_HOSTNAME/HEALTH_ROUTE
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

**Pass** — HTTP redirects and HTTPS returns 200. Test a separate application route using the intended client. Confirm a protected endpoint denies unauthenticated access. Keep port 80 open for redirects and HTTP validation. Set an independent expiry alert.

## 15 · Check background jobs and create test data

If the API has no separate worker, leave the next section closed. Everyone must complete the test below it.

<details>
<summary>BullMQ only — start and verify the worker</summary>

**VPS · B** — Complete step 09 first. Check the compiled file in your project and replace the example worker path. The worker must use the same Redis endpoint, queue name and prefix as the producer. Implement graceful job shutdown and idempotent retries. Test only with a harmless job.

```bash
dir=$(cat ~/app/live)
worker=dist/workers/reminder.worker.js
test -s "$dir/$worker" && pm2 start "$dir/$worker" --name my-api-worker \
  --cwd "$dir" --node-args="--env-file=$HOME/app/shared/.env" --time
pm2 logs my-api-worker --lines 30 --nostream
pm2 status
```

After confirming the job completed once, run `pm2 save`.

</details>

**Application** — Sign in with a test account over HTTPS. Use the normal application interface or your documented API client to create one harmless record. Read it back, note its collection and identifier and leave it in place through the backup and reboot tests. Do not enter real customer data.

**Pass** — The same record loads in a fresh session. If you cannot read it, stop and check the application and database logs.

## 16 · Back up and rehearse recovery

Complete the section matching your choice in 08.

<details>
<summary>08A · Atlas backup and restore</summary>

**Atlas** — In your cluster's Backup view verify the latest successful snapshot, retention and restore permissions. Restore to a separate test cluster, point an isolated app instance at it and verify known records. Record recovery time. Confirm the record from 15 exists in the restored cluster.

</details>

<details>
<summary>08B · Local MongoDB backup, daily timer and restore drill</summary>

**Local MongoDB** — This example backs up only my_database. A collection dump during writes may be inconsistent. Pause all writers, including workers, for a coordinated backup before schema changes. For continuous writes use an appropriate consistent snapshot or replica-set backup strategy. The nightly example assumes a quiet window. It excludes users, Redis, uploads and configuration.

**VPS · B** — Create a protected database tools config. Use the backupUser password from 08B. Keep the quotes and use a hexadecimal password.

```bash
umask 077
mkdir -p ~/backups
chmod 700 ~/backups
touch ~/app/shared/dump.yml
chmod 600 ~/app/shared/dump.yml
nano ~/app/shared/dump.yml
```

**FILE · ~/app/shared/dump.yml**

```yaml
password: "CHANGE_ME"
```

**VPS · B** — Use a systemd timer independent of NVM. The helper publishes a completed archive only after a successful dump and gzip check.

```bash
cat > ~/app/backup <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
umask 077
out="$HOME/backups/my_database-$(date -u +%Y%m%dT%H%M%SZ).gz"
mongodump --config="$HOME/app/shared/dump.yml" --host=127.0.0.1 \
  --username=backupUser --authenticationDatabase=my_database \
  --db=my_database --gzip --archive="$out.partial"
gzip -t "$out.partial"
mv "$out.partial" "$out"
echo "$out"
EOF
chmod 700 ~/app/backup
~/app/backup
```

Expect a completed path. Verify there are real collections in the dump. Schedule daily at 02:15 UTC.

```bash
sudo tee /etc/systemd/system/api-backup.service >/dev/null <<'EOF'
[Unit]
Description=Dump application MongoDB database
After=mongod.service
[Service]
Type=oneshot
User=deploy
ExecStart=/home/deploy/app/backup
EOF
sudo tee /etc/systemd/system/api-backup.timer >/dev/null <<'EOF'
[Unit]
Description=Daily application backup
[Timer]
OnCalendar=*-*-* 02:15:00 UTC
Persistent=true
[Install]
WantedBy=timers.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now api-backup.timer
sudo systemctl start api-backup.service
sudo journalctl -u api-backup.service -n 15 --no-pager
systemctl list-timers api-backup.timer
```

**LOCAL** — For an immediate off-server copy, use an encrypted computer with adequate space. This copies all completed archives. A manual copy alone does not automate off-site protection.

```bash
umask 077
mkdir -p ~/vps-backups
scp -i ~/.ssh/vps_prod 'deploy@VPS_IPV4:/home/deploy/backups/*.gz' ~/vps-backups/
ls -lh ~/vps-backups
```

**VPS · B — Restore drill** — Prefer an isolated test host with compatible MongoDB Database Tools. For a small local rehearsal the following VPS commands create a new database on the same server. Check free space first. Use the siteAdmin password. Never use --drop on production. Record the printed database name. Verify a known document, collection counts and indexes against the source at dump time.

```bash
cd "$HOME"
archive=$(ls -1t "$HOME"/backups/my_database-*.gz | head -1)
drill="restore_$(date -u +%Y%m%dT%H%M%SZ)"
echo "$archive -> $drill"
test -s "$archive" && mongorestore --host 127.0.0.1 --username siteAdmin \
  --authenticationDatabase admin --gzip --archive="$archive" \
  --nsInclude='my_database.*' --nsFrom='my_database.*' --nsTo="$drill.*" \
  --stopOnError
```

```bash
mongosh "mongodb://127.0.0.1:27017/$drill?authSource=admin" -u siteAdmin \
  --eval 'for (const c of db.getCollectionNames()) print(c, db.getCollection(c).countDocuments(), db.getCollection(c).getIndexes().length)' -p
```

**VPS · B** — In the same shell, open the restored database with the admin password.

```bash
mongosh "mongodb://127.0.0.1:27017/$drill?authSource=admin" -u siteAdmin -p
```

**MONGOSH** — In the next line replace COLLECTION_NAME with the actual collection and TEST_ID with the recorded ID. This example assumes an ObjectId. Use a quoted string instead of ObjectId(...) for a string key.

```javascript
db.getCollection("COLLECTION_NAME").findOne({_id:ObjectId("TEST_ID")},{_id:1})
```

Expect the same ID, then return to Bash.

```javascript
exit
```

**Checkpoint** — Require zero restore failures and expected records. Restrict and remove rehearsal data after verifying its exact name. Schedule encrypted off-site backups through your provider or backup service, including uploads and protected configuration. Confirm a fresh remote copy and rehearse recovery from that copy on another host. Choose retention to meet recovery goals, for example 7 daily and 4 weekly copies. This timer has **no automatic pruning or remote transfer**. Monitor disk space, failed runs and the age of the last remote copy. Prune local archives only after verifying remote recovery.

</details>

**Pass** — You have a successful restore, a scheduled backup and a verified copy outside the VPS. Store your environment settings and any uploads securely off the server too. Do not launch if you have only a local backup.

## 17 · Reboot and prove the app comes back

**VPS · B** — Save the running process list. Check the provider console still works. Reboot before inviting users. Your SSH session will disconnect.

```bash
pm2 save && sudo reboot
```

**LOCAL** — Wait for the provider to show the VPS is running. Reconnect from your computer. If the connection is refused while the server boots, wait and try again.

```bash
ssh -i ~/.ssh/vps_prod -o IdentitiesOnly=yes -o PasswordAuthentication=no deploy@VPS_IPV4
```

**VPS · B** — Check system services before running PM2 commands. If pm2-deploy is inactive, inspect the startup logs before manually starting anything.

```bash
systemctl is-active nginx pm2-deploy
systemctl --failed
```

Expect two active results and no unexpected failures. Then check the application.

```bash
pm2 status
sudo ufw status verbose
sudo ss -ltnp
curl -i --max-time 10 http://127.0.0.1:5000/HEALTH_ROUTE
cat ~/app/live
```

<details>
<summary>Local MongoDB only — check database and backup timer</summary>

```bash
systemctl is-active mongod api-backup.timer
systemctl list-timers api-backup.timer
```

Expect both active and a future backup time.

</details>

<details>
<summary>Redis only — check Redis</summary>

```bash
systemctl is-active redis-server
redis-cli ping
```

Expect active and PONG.

</details>

**LOCAL** — Use a separate terminal on your own computer for the final public test.

```bash
curl -sS -D - -o /dev/null http://API_HOSTNAME/HEALTH_ROUTE
curl -i --max-time 15 https://API_HOSTNAME/HEALTH_ROUTE
```

### Final checklist

- [ ] A fresh deploy login and sudo work. Root and password SSH are disabled.
- [ ] Only intended public ports are allowed. Node, local MongoDB and Redis listen on loopback.
- [ ] PM2 shows the intended processes online without increasing restart counts. The local check returns 200.
- [ ] HTTP redirects to HTTPS. HTTPS returns 200 and the correct body without certificate warnings.
- [ ] Sign in again, read the test record from 15 and delete it through the application. Test uploads, cookies, CORS, WebSockets and jobs if used.
- [ ] The backup restore worked. Set external uptime, certificate expiry, disk and backup failure alerts. Record the live release path and UTC time.

## Deployment complete

**Stop here.** Once every applicable check passes, you can accept traffic. This is a single server with brief downtime on restarts and no automatic failover. The remaining sections are for later use.

---

## 18 · Future releases only

<details>
<summary>Deploy an approved update</summary>

**VPS · B** — One operator at a time. Keep the last known good release. For changed secrets, preserve the previous values in the password manager. Shared .env changes affect all releases on restart. Back up before schema changes and keep old code compatible with new data. Use a maintenance window if writes must stop.

1. Check `cat ~/app/live`, `pm2 describe my-api` and disk space. Confirm the live path matches the script location. Record the approved GitHub commit.
2. Prepare the next release, verify the displayed Git commit against the approved one and build it.

```bash
~/app/prepare && cd "$(cat ~/app/candidate)" && git log -1 --oneline
```

Only after confirming the commit, run the saved build helper. Expect Build ready.

```bash
~/app/build
```

3. Pause affected workers and coordinate any reviewed database work. When the new release is ready, switch the API.

```bash
cp ~/app/live ~/app/previous && ~/app/activate "$(cat ~/app/candidate)"
```

4. Repeat step 12's local checks and step 14's HTTPS check. Verify a database operation. Replace any worker using step 15 and check it. For a worker, drain jobs, run `pm2 delete my-api-worker` and use the worker block in 15 with `dir=$(cat ~/app/candidate)` as its first line. Only after success record the release.

```bash
cp ~/app/candidate ~/app/live && pm2 save
cat ~/app/live
```

</details>

<details>
<summary>Rollback only if a release fails</summary>

If the new release fails, inspect the previous path first. Restore compatible environment values. If the old code cannot read the new schema, keep writes paused and follow the tested database recovery plan. Reverting code cannot undo data changes.

```bash
cat ~/app/previous
~/app/activate "$(cat ~/app/previous)"
```

Repeat the health checks, restore matching workers using `dir=$(cat ~/app/previous)` in step 15 and verify service. Then record the recovered version.

```bash
cp ~/app/previous ~/app/live && pm2 save
```

Use `git -C ~/app/source worktree list` to review disk usage alongside `du -sh ~/app/releases/*`. Retire only verified unused releases with git worktree remove after reviewing generated and untracked files. Preserve all live and rollback paths, including worker paths. Keep user uploads outside worktrees.

</details>

## 19 · Optional Next.js server

For a conventional next start project, use a separate hostname, directory, PM2 name and internal port if Express also runs on this VPS. The following example assumes a deployment of the frontend as the only app here, using the same selected port and hostname. It excludes static exports and Next.js output set to standalone.

1. Follow steps 01–10, skipping Express code and unused database steps. Supply the real Next.js environment variables. Skip the DATABASE_URL check if unused. Never put secrets in NEXT_PUBLIC_ variables. Public variables are embedded at build time.
2. Run the checkout preparation in 11.1. Skip the Express build helper and database initialization for a frontend without Prisma. Install dependencies with `npm ci --include=dev` for npm. Build with `npm run build && test -s .next/BUILD_ID`. Replace the dist file checks inside the activation helper with `test -s .next/BUILD_ID`. Replace the PM2 start command and its continuation line inside that helper with the following.

```bash
pm2 start "$dir/node_modules/next/dist/bin/next" --name my-api --cwd "$dir" \
  --time --restart-delay 3000 -- start -H 127.0.0.1 -p 5000
```

3. Continue with step 12. Use a dedicated /HEALTH_ROUTE route for checks. For an app without a database, back up its persistent content and configuration in 16. Repeat this custom build on updates instead of using ~/app/build. Next.js loads .env from the working directory. Verify the production build, dynamic pages and static assets. Use separate Nginx server blocks for separate hostnames and define the WebSocket map only once.

## 20 · Diagnose from the inside out

<details>
<summary>SSH recovery — only if a fresh login failed after hardening</summary>

**Recovery only** — If the new connection fails, use A or the provider console as root to move the new file aside and reload.

```bash
mv /etc/ssh/sshd_config.d/00-production.conf /root/production.conf.disabled
sshd -t && systemctl reload ssh
ufw allow 22/tcp
```

After recovery, test a fresh deploy login and sudo. Do not recreate the deploy user. Resolve the cause before reapplying SSH changes.

</details>

| Symptom | First check | Next action |
|---|---|---|
| SSH timeout | Provider console, `sudo ufw status`, cloud firewall | Confirm current admin IP and port. Use SSH recovery if necessary. |
| Key denied | `ssh -v -i ~/.ssh/vps_prod deploy@VPS_IPV4` locally | Check deploy ownership and modes 700 for .ssh and 600 for authorized_keys. |
| Clone fails | Step 05's ls-remote | Confirm repository spelling, key and branch. Never disable host verification. |
| npm missing | `source ~/.bashrc`, then `nvm use default` | Sign in as deploy. Check the pinned runtime. |
| Build killed | `free -h`, `df -h`, `sudo journalctl -k -g 'Out of memory'` | Increase capacity or build on a compatible CI runner. |
| MongoDB fails | `sudo journalctl -u mongod -n 60 --no-pager` | Inspect YAML, CPU support, keyfile permissions and disk. |
| Prisma authentication or transaction error | Verify URI database, authSource, encoding and rs0 primary | For Atlas check approved egress IP and SRV DNS. Regenerate client after schema changes. |
| PM2 restarts | `pm2 logs my-api --lines 80 --nostream` | Verify script path, environment, port and database. Stop a crash loop with `pm2 stop my-api` before repair. |
| 502 | `curl -i http://127.0.0.1:5000/HEALTH_ROUTE` | Fix the API first. Then inspect `sudo tail -50 /var/log/nginx/error.log` and proxy_pass. |
| 404 or wrong site | Compare direct, Host-header and public checks | Verify route prefix, hostname, DNS and enabled site. |
| Certificate fails | Step 13's DNS and remote HTTP checks | Inspect AAAA, CAA, port 80 and /var/log/letsencrypt/letsencrypt.log before retrying. |
| Empty after reboot | `sudo journalctl -u pm2-deploy -b --no-pager` | Verify saved process list and Node path. Regenerate startup after runtime upgrades. |

**Routine operations** — Set external HTTPS and certificate alerts. Monitor memory, disk, restart counts, error rates, backup age and queue failures. Review `systemctl list-timers apt-daily-upgrade.timer` and `sudo unattended-upgrade --dry-run --debug`. Plan OS reboots, Node security updates and database upgrades separately. Test restore and rollback after significant changes.

**Security boundary** — This straightforward setup runs trusted application code under a sudo-capable deploy login. For stronger isolation separate the runtime account from deployment credentials, restrict access to backups and use a secrets manager. A single VPS remains a single point of failure.

## 21 · Official references

- [Ubuntu OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) · [Ubuntu firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/) · [GitHub deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
- [Node release support](https://nodejs.org/en/about/previous-releases) · [NVM](https://github.com/nvm-sh/nvm) · [PM2 startup](https://pm2.keymetrics.io/docs/usage/startup/) · [Express proxy settings](https://expressjs.com/en/guide/behind-proxies.html)
- [MongoDB 8 on Ubuntu](https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/) · [Replica set authentication](https://www.mongodb.com/docs/v8.0/tutorial/deploy-replica-set-with-keyfile-access-control/) · [Prisma MongoDB](https://www.prisma.io/docs/orm/overview/databases/mongodb)
- [mongodump](https://www.mongodb.com/docs/database-tools/mongodump/) · [mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/) · [BullMQ production](https://docs.bullmq.io/guide/going-to-production)
- [Nginx WebSockets](https://nginx.org/en/docs/http/websocket.html) · [Certbot](https://certbot.eff.org/) · [Next.js self-hosting](https://nextjs.org/docs/app/guides/self-hosting)
