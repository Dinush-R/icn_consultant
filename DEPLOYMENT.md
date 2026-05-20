# ICN Consult — Step-by-Step Deployment Guide

**Target environment:** Hetzner CX22 (2 vCPU / 4 GB RAM / 40 GB NVMe), Ubuntu 24.04 LTS.
**Cost:** €3.79 / month for the VPS + ~€0.10–€7 / month for AI API usage at expected volume.
**Time to deploy:** about 90 minutes end-to-end, less if you skip the optional sections.

This guide is the canonical install path. Every command is meant to be run literally; placeholders are wrapped in `<angle-brackets>` and must be replaced. Where a command should run on your laptop vs. on the server, the prompt indicates so:

```
laptop$  …    # run on your local machine
server#  …    # run on the server as root
icn$     …    # run on the server as the unprivileged 'icn' user
```

---

## Contents

- [A. Provision the VPS](#a-provision-the-vps)
- [B. Initial server hardening](#b-initial-server-hardening)
- [C. Swap and kernel tuning](#c-swap-and-kernel-tuning)
- [D. Install Python and system packages](#d-install-python-and-system-packages)
- [E. Deploy the application code](#e-deploy-the-application-code)
- [F. Configure environment (`.env`)](#f-configure-environment-env)
- [G. Place and verify the corpus](#g-place-and-verify-the-corpus)
- [H. Initialise database and ingest corpus](#h-initialise-database-and-ingest-corpus)
- [I. Create the first administrator](#i-create-the-first-administrator)
- [J. Run uvicorn under systemd](#j-run-uvicorn-under-systemd)
- [K. Nginx + Let's Encrypt TLS](#k-nginx--lets-encrypt-tls)
- [L. Madrid Code licensing — the ingestion-script pattern](#l-madrid-code-licensing--the-ingestion-script-pattern)
- [M. Backups](#m-backups)
- [N. Day-2 operations](#n-day-2-operations)
- [O. Troubleshooting](#o-troubleshooting)

---

## A. Provision the VPS

1. Sign in at <https://console.hetzner.cloud>.
2. **New project** → name it `nexinovo` (or anything memorable).
3. **Add server** → **Image: Ubuntu 24.04** → **Type: CX22 (shared vCPU)** → **Location: Helsinki (hel1)** or whichever is closest to your users.
4. Under **SSH keys**, paste your public key (`cat ~/.ssh/id_ed25519.pub` from your laptop). Hetzner will refuse password logins by default if you do this, which is what you want.
5. Skip **Volumes**, **Networks**, **Firewalls** (we'll use the in-OS firewall), **Backups** (we'll set up restic instead).
6. **Name** the server `icn-consult-prod`.
7. **Create & buy now**. Two minutes later you have an IPv4 address.

```bash
laptop$ ssh root@<server-ip>
# You should land in a root shell on Ubuntu 24.04.
```

---

## B. Initial server hardening

```bash
server# apt update && apt -y upgrade
server# apt -y install ufw fail2ban unattended-upgrades vim git curl htop ca-certificates rsync sqlite3
```

### Create the unprivileged service user

```bash
server# adduser --disabled-password --gecos "ICN Consult service" icn
server# mkdir -p /home/icn/.ssh
server# cp /root/.ssh/authorized_keys /home/icn/.ssh/
server# chown -R icn:icn /home/icn/.ssh
server# chmod 700 /home/icn/.ssh && chmod 600 /home/icn/.ssh/authorized_keys
server# usermod -aG sudo icn

# Sanity check from your laptop:
laptop$ ssh icn@<server-ip>     # this must succeed
```

### Lock down SSH

```bash
server# sed -i \
  -e 's/^#\?PermitRootLogin.*/PermitRootLogin no/' \
  -e 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' \
  -e 's/^#\?ChallengeResponseAuthentication.*/ChallengeResponseAuthentication no/' \
  /etc/ssh/sshd_config
server# systemctl restart ssh
```

### Firewall

```bash
server# ufw default deny incoming
server# ufw default allow outgoing
server# ufw allow OpenSSH
server# ufw allow 80/tcp
server# ufw allow 443/tcp
server# ufw --force enable
server# ufw status verbose
```

### Automatic security updates

```bash
server# dpkg-reconfigure -plow unattended-upgrades   # answer 'Yes'
# Optional: edit /etc/apt/apt.conf.d/50unattended-upgrades to enable email reports.
```

### fail2ban (default sshd jail is enough)

```bash
server# systemctl enable --now fail2ban
server# fail2ban-client status     # should show 1 jail: sshd
```

---

## C. Swap and kernel tuning

The CX22 ships with **no swap**. On a 4 GB box swap is insurance — not a runtime store — but it stops the OOM killer from murdering uvicorn during ONNX model load or Python GC peaks.

```bash
server# fallocate -l 4G /swapfile
server# chmod 600 /swapfile
server# mkswap /swapfile
server# swapon /swapfile
server# echo '/swapfile none swap sw 0 0' >> /etc/fstab

# Bias the kernel against using swap for anonymous pages.
server# sysctl -w vm.swappiness=10
server# sysctl -w vm.vfs_cache_pressure=50
server# cat > /etc/sysctl.d/99-icn-consult.conf <<'EOF'
vm.swappiness=10
vm.vfs_cache_pressure=50
net.ipv4.tcp_fin_timeout=15
net.core.somaxconn=1024
EOF
server# sysctl --system

server# free -h     # should show 4G mem, 4G swap
```

---

## D. Install Python and system packages

Ubuntu 24.04 ships Python 3.12, which is exactly what we want.

```bash
server# apt -y install python3.12 python3.12-venv python3-pip build-essential libffi-dev
server# python3.12 --version    # should print 3.12.x
```

We will **not** install Nginx or certbot yet — let the app boot under uvicorn first, then add the reverse proxy in section K.

---

## E. Deploy the application code

The application lives under `/opt/icn-consult`. Everything is owned by the `icn` user.

```bash
server# mkdir -p /opt/icn-consult
server# chown icn:icn /opt/icn-consult
server# su - icn

# Now you are 'icn'.
icn$ cd /opt/icn-consult
icn$ git clone https://github.com/Dinush-R/icn_consultant.git .
# (If your repo is private, set up a deploy key first.)

icn$ python3.12 -m venv .venv
icn$ source .venv/bin/activate
icn$ pip install -U pip wheel
icn$ pip install -r requirements.txt
```

If `fastembed` errors out, that's fine — it only matters if you select `EMBEDDER=fastembed` in `.env`. For Gemini-embedding deployments you can `pip uninstall -y fastembed` and reclaim ~80 MB of disk.

---

## F. Configure environment (`.env`)

```bash
icn$ cp .env.example .env

# Generate a strong APP_SECRET — copy the output into .env:
icn$ python3 -c "import secrets; print(secrets.token_urlsafe(64))"

icn$ vim .env
```

**Minimum settings you must change before the first launch:**

| Key | Recommended value |
|---|---|
| `APP_ENV` | `production` |
| `APP_BASE_URL` | `https://nexinovo.com` (your real domain) |
| `APP_SECRET` | the 64-char string you just generated |
| `DEFAULT_LLM_PROVIDER` | `gemini` (or `deepseek`) |
| `GEMINI_API_KEY` | from Google AI Studio → API keys |
| `DEEPSEEK_API_KEY` | from platform.deepseek.com → API keys |
| `EMBEDDER` | `gemini` (cheaper, zero local RAM) or `fastembed` (offline) |

**Lock the file's permissions** — it contains API keys:

```bash
icn$ chmod 600 .env
```

---

## G. Place and verify the corpus

The three source documents are NOT in the repo (see § L for why the Madrid Code is excluded). Copy them up from your laptop:

```bash
laptop$ scp ICN_Madrid_Code_2025_Complete.md   icn@<server-ip>:/opt/icn-consult/data/corpus/
laptop$ scp ICN_Flowcharts_Master.md           icn@<server-ip>:/opt/icn-consult/data/corpus/
laptop$ scp ICN_Input_Checklists_Master.md     icn@<server-ip>:/opt/icn-consult/data/corpus/
```

(Filenames must match the ones in `.env` — adjust either side as needed.)

**Verify the corpus passes the chunker before you spend any API tokens on embedding:**

```bash
icn$ cd /opt/icn-consult && source .venv/bin/activate
icn$ python -c "
from app.rag.chunker import chunk_madrid_code, extract_article_index
from pathlib import Path
text = Path('data/corpus/ICN_Madrid_Code_2025_Complete.md').read_text()
chunks = chunk_madrid_code(text)
arts = extract_article_index(text)
print(f'Chunks:  {len(chunks)}')
print(f'Articles in index: {len(arts)}')
print(f'First five article IDs: {[a[0] for a in arts[:5]]}')
"
```

A healthy result looks like *Chunks: 391, Articles: 123*. If you see fewer than 80 articles, the Markdown's heading format probably doesn't match the chunker's regex — open `app/rag/chunker.py` and adjust `ARTICLE_RE`.

> **Heads-up about OCR quality.** The Madrid Code Markdown extracted via OCR often contains stray spaces inside article identifiers (`Art. F. llA.l` for `Art. F.11A.1`). Top-level articles (`Article 29`, `Article 30`) are robust because their headers are clean; sub-numbering (`29.1`, `F.5.1`) lives inline inside the article body and is only used by the LLM in Stage 2. This is acceptable — the deterministic Article Index works at the top-article level, and the LLM is asked to quote the verbatim text it sees. If your evaluation paper requires sub-article-level deterministic verification, plan to clean the OCR pass first.

---

## H. Initialise database and ingest corpus

```bash
icn$ cd /opt/icn-consult && source .venv/bin/activate

# (1) Create the SQLite DB, run all migrations, and bootstrap sqlite-vec + FTS5.
icn$ python -m scripts.init_db

# Expected: "Using embedding dim = 768" (Gemini) or "= 384" (fastembed), then "init_db: OK"

# (2) Chunk, embed, and populate the indexes. This calls the Gemini Embedding API
#     (≈ 6 seconds, costs well under $0.01) OR loads fastembed locally (~30 s + ~110 MB).
icn$ python -m scripts.ingest_corpus

# Expected output ends with: "Wrote N rows to chunks / chunks_fts / chunks_vec." and
# "article_index: populated 123 articles" (or similar number).

# (3) Sanity check the data:
icn$ sqlite3 data/icn_consult.db <<'EOF'
SELECT COUNT(*) AS chunks FROM chunks;
SELECT COUNT(*) AS articles FROM article_index;
SELECT source, COUNT(*) FROM chunks GROUP BY source;
EOF
```

You should see chunk counts for each source (`madrid_code`, `flowchart`, `checklist`).

---

## I. Create the first administrator

```bash
icn$ python -m scripts.create_admin \
       --email you@nexinovo.com \
       --password 'paste-something-long-here' \
       --display-name "Dinusha R" \
       --institution "your institution"

# Expected: "Created superuser id=1 email=you@nexinovo.com"
```

---

## J. Run uvicorn under systemd

### Smoke-test by hand first

```bash
icn$ cd /opt/icn-consult && source .venv/bin/activate
icn$ uvicorn app.main:app --host 127.0.0.1 --port 8000 &
icn$ curl -s http://127.0.0.1:8000/healthz
# {"ok":true,"env":"production","version":"1.0.0"}
icn$ kill %1
```

### Install the systemd unit

```bash
# Switch back to root for systemd operations.
icn$ exit
server# install -m 0644 /opt/icn-consult/deploy/icn-consult.service /etc/systemd/system/
server# systemctl daemon-reload
server# systemctl enable --now icn-consult
server# systemctl status icn-consult --no-pager
```

The unit pins memory: `MemoryHigh=900M`, `MemoryMax=1300M`. If you ever see the service get reaped under load, raise `MemoryMax` toward 1800M; below that you should never need to touch it. Logs are captured by systemd-journald:

```bash
server# journalctl -u icn-consult -f --since "10 min ago"
```

---

## K. Nginx + Let's Encrypt TLS

### Point DNS

In your DNS provider, create A (and AAAA, if you enabled IPv6) records pointing `nexinovo.com` and `www.nexinovo.com` at your CX22 IP. Wait until `dig +short nexinovo.com` returns the right address.

### Install Nginx and certbot

```bash
server# apt -y install nginx python3-certbot-nginx
server# rm /etc/nginx/sites-enabled/default
server# install -m 0644 /opt/icn-consult/deploy/nginx.conf /etc/nginx/sites-available/icn-consult
server# ln -sf /etc/nginx/sites-available/icn-consult /etc/nginx/sites-enabled/icn-consult
```

The supplied `nginx.conf` includes both the HTTP-only block (for the certbot challenge) and the final HTTPS block. **Before certbot has issued the cert the HTTPS block will fail to load** because it references files that don't exist yet, so we comment it out for the first run:

```bash
server# sed -i '/^server {$/,/^}$/{/listen 443/,/^}$/s/^/# /}' /etc/nginx/sites-available/icn-consult
server# nginx -t && systemctl restart nginx
```

### Request the certificate

```bash
server# mkdir -p /var/www/certbot
server# certbot --nginx -d nexinovo.com -d www.nexinovo.com \
                --agree-tos --redirect --no-eff-email -m you@nexinovo.com
```

Certbot will rewrite the config to enable the HTTPS block. Then restore our hand-tuned headers:

```bash
server# install -m 0644 /opt/icn-consult/deploy/nginx.conf /etc/nginx/sites-available/icn-consult
server# nginx -t && systemctl reload nginx
```

A cron job for renewal is installed by certbot automatically — verify with `systemctl list-timers | grep certbot`.

**Smoke test from your laptop:**

```bash
laptop$ curl -I https://nexinovo.com/healthz
# HTTP/2 200 …
```

Open the site in a browser: <https://nexinovo.com>. The landing page should render in warm cream with the serif headings.

---

## L. Madrid Code licensing — the ingestion-script pattern

> **Read this section before pushing to a public GitHub repository.**

The Madrid Code text is published under **CC BY-NC-ND 4.0**. The *No-Derivatives* clause means you may NOT redistribute a Markdown-reformatted version. If the file lives in a public repo, IAPT can issue a takedown notice.

**The safe pattern:**

1. **Keep `ICN_Madrid_Code_2025_Complete.md` out of the public repo** — `.gitignore` already excludes the entire `data/corpus/` tree.
2. On the server, the file lives only in `/opt/icn-consult/data/corpus/` and is never served as a static asset (Nginx serves only `/static/`, never `/data/`).
3. In your public repo, replace the file with a fetch script that pulls the canonical text from the IAPT site at install time and records a SHA-256 hash for reproducibility. Until that script is ready, document the dependency in `DEPLOYMENT.md` § G and require operators to obtain the file themselves.
4. Every verdict in your application cites the Code formally:

```
Turland, N.J. et al. (eds.) (2025). International Code of Nomenclature
for algae, fungi, and plants (Madrid Code). Regnum Vegetabile 162.
Chicago: University of Chicago Press. DOI: 10.7208/chicago/9780226839479.001.0001.
```

5. **Before the public launch**, write to IAPT to disclose the project:
   - Mauricio Bonifacino (IAPT Secretary-General) — `mbonifacino@iaptglobal.org`
   - Laurence J. Dorr (Regnum Vegetabile Editor-in-Chief)
   - Nicholas J. Turland (Madrid Code Editorial Committee Chair)
   - University of Chicago Press International Rights office

   Per Turland (2025) *Taxon* DOI: 10.1002/tax.13379, joint permission is the formal route. Disclose the non-commercial research nature, the SHA-256 hash of the text you ingest, and that the text is never served publicly — only article numbers and short quoted clauses (<25 words) are ever returned in verdicts.

6. **Never enable commercial use** without an explicit licence amendment.

---

## M. Backups

### Atomic SQLite snapshot + restic to Backblaze B2

1. Sign up at backblaze.com → **B2 Cloud Storage** → create a bucket called `icn-consult-restic`. Save the bucket ID and application key.

2. Install restic:

```bash
server# apt -y install restic
```

3. Configure environment for the backup script:

```bash
server# mkdir -p /etc/icn-consult
server# cat > /etc/icn-consult/restic.env <<'EOF'
RESTIC_REPOSITORY=b2:icn-consult-restic:/
B2_ACCOUNT_ID=<your-key-id>
B2_ACCOUNT_KEY=<your-application-key>
RESTIC_PASSWORD=<choose-a-strong-passphrase-and-save-it-elsewhere>
EOF
server# chmod 600 /etc/icn-consult/restic.env

# Initialise the repository (one time):
server# set -a; source /etc/icn-consult/restic.env; set +a
server# restic init
```

4. Install and schedule the backup script:

```bash
server# install -m 0755 /opt/icn-consult/deploy/backup.sh /usr/local/sbin/icn-consult-backup
server# install -m 0644 /opt/icn-consult/deploy/logrotate.icn-consult /etc/logrotate.d/icn-consult

server# cat > /etc/systemd/system/icn-consult-backup.service <<'EOF'
[Unit]
Description=ICN Consult nightly backup
After=icn-consult.service

[Service]
Type=oneshot
EnvironmentFile=/etc/icn-consult/restic.env
ExecStart=/usr/local/sbin/icn-consult-backup
User=icn
Group=icn
EOF

server# cat > /etc/systemd/system/icn-consult-backup.timer <<'EOF'
[Unit]
Description=Nightly backup of ICN Consult data

[Timer]
OnCalendar=*-*-* 03:17:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

server# systemctl daemon-reload
server# systemctl enable --now icn-consult-backup.timer
server# systemctl list-timers icn-consult-backup.timer
```

5. **Verify the backup once**:

```bash
server# systemctl start icn-consult-backup.service
server# journalctl -u icn-consult-backup.service --no-pager | tail
server# set -a; source /etc/icn-consult/restic.env; set +a
server# restic snapshots
```

You should see one snapshot containing the `.db` file and the `corpus/` directory.

### Restore drill

Practise restoring before you need to:

```bash
server# mkdir -p /tmp/restore
server# restic restore latest --target /tmp/restore
server# ls /tmp/restore/opt/icn-consult/data/
```

---

## N. Day-2 operations

### Deploy a new version

```bash
icn$ cd /opt/icn-consult && source .venv/bin/activate
icn$ git pull
icn$ pip install -r requirements.txt   # only if requirements changed
icn$ exit
server# systemctl restart icn-consult
server# journalctl -u icn-consult -f
```

If the change touches the corpus or chunking logic:

```bash
icn$ python -m scripts.ingest_corpus
```

### Re-embed after corpus update

```bash
icn$ rm -f data/icn_consult.db-wal data/icn_consult.db-shm
icn$ python -m scripts.ingest_corpus
```

The script truncates and rewrites the chunk tables atomically; existing users and cases are unaffected.

### Inspect quotas

```bash
icn$ sqlite3 data/icn_consult.db "SELECT user_id, COUNT(*) AS cases_24h FROM quotas
       WHERE created_at >= datetime('now','-1 day') GROUP BY user_id;"
```

### Check costs

DeepSeek's dashboard shows token usage in near real time. Gemini usage is visible at <https://console.cloud.google.com> under the project tied to your API key. Set a **hard budget alert at $20 / month** in Google Cloud → Billing → Budgets — this is your safety net against runaway costs.

### Switch LLM provider for a single case (research/A-B)

Update `.env` → `DEFAULT_LLM_PROVIDER=deepseek` and restart. New cases run on DeepSeek; existing cases stay on whichever provider they were created with (the value is stored per-case in the `cases.llm_provider` column).

---

## O. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `sqlite-vec failed to load` at startup | Extension binary missing or kernel restricts extension loading | `pip install --force-reinstall sqlite-vec`; ensure the systemd unit does **not** have `RestrictNamespaces=true` |
| 502 from Nginx after `systemctl restart icn-consult` | uvicorn crashed; check logs | `journalctl -u icn-consult -n 80` |
| Login form returns 422 with `"username"` missing | `python-multipart` not installed | `pip install python-multipart` |
| Stage-1 returns "non-JSON output" | Model produced markdown fences despite instruction | Already handled by `_parse_json_strict`; if persistent, lower `temperature` to 0.1 |
| `429` from Gemini in dev | Free-tier quota hit (10 RPM / 250 RPD on 2.5 Flash) | Enable billing in Google Cloud → Tier 1 (300 RPM / no daily cap) |
| `429` from DeepSeek | Dynamic concurrency throttle | The provider already retries with exponential backoff (`tenacity`); if persistent, switch `DEFAULT_LLM_PROVIDER=gemini` |
| OOM kills uvicorn during embedding | fastembed + 2 uvicorn workers loading the model concurrently | Run `EMBEDDER=gemini` (zero local RAM) OR set `--workers 1` in the systemd unit |
| "Quota exceeded" but the user only opened 1 case | Quota row not removed after case cancellation | By design — every *opened* case counts. Verify with `SELECT * FROM quotas WHERE user_id = ?;` |
| Article cited by Stage 1 not in `article_index` | OCR artefact in the Markdown headers | Rerun `ingest_corpus` after cleaning; or accept and let the deterministic check flag it as Disputed |
| Disk fills up | `chunks_vec_*` accumulating old rows; nightly snapshots not pruned | `restic forget --keep-daily 14 --keep-weekly 8 --prune`; check `/opt/icn-consult/data/.snapshots/` size |
| HTTPS warns about expired cert | Certbot timer failed | `certbot renew --dry-run` then `systemctl restart nginx` |

### Sanity checks you can run any time

```bash
# Memory pressure
server# systemctl status icn-consult | grep Memory
server# free -h

# Active connections
server# ss -tlnp | grep -E ':(80|443|8000)'

# Recent errors
server# journalctl -u icn-consult --since "1 hour ago" -p err
```

---

## Appendix — quick command reference

```bash
# Restart the app
server# systemctl restart icn-consult

# Re-ingest the corpus
icn$ cd /opt/icn-consult && source .venv/bin/activate && python -m scripts.ingest_corpus

# Create another admin
icn$ python -m scripts.create_admin --email user@x.org --password '…'

# Backup right now
server# systemctl start icn-consult-backup.service

# Restore a backup
server# restic restore latest --target /tmp/restore

# Tail logs
server# journalctl -u icn-consult -f

# Open a SQLite shell
icn$ sqlite3 /opt/icn-consult/data/icn_consult.db
```

You now have a fully working ICN Consult deployment. Open <https://nexinovo.com> and create your first case.
