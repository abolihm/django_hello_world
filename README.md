# django-hello-world

A minimal Django application with a single `GET /` endpoint that returns:

```json
{"message": "hello world!"}
```

Deployed with **Gunicorn** (WSGI server) behind **Nginx** (reverse proxy) on an **AWS EC2** Ubuntu instance.

---

## Repository structure

```
django-hello-world/
├── myapp/
│   ├── __init__.py
│   ├── settings.py        # Django settings (reads env vars)
│   ├── urls.py            # URL routing
│   ├── views.py           # hello_world view
│   └── wsgi.py            # WSGI entry-point for Gunicorn
├── nginx/
│   ├── django_hello_world.conf   # Nginx server block
│   └── gunicorn.service          # systemd unit for Gunicorn
├── scripts/
│   └── deploy.sh          # One-shot server setup script
├── .env.example           # Environment variable template
├── .gitignore
├── docker-compose.yml     # Optional: local dev with Docker
├── Dockerfile             # Optional: containerised build
├── manage.py
├── requirements.txt
└── README.md
```

---

## Local development (no Docker)

```bash
git clone https://github.com/<YOUR_USERNAME>/django-hello-world.git
cd django-hello-world

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env — set DJANGO_DEBUG=True for local dev

export $(cat .env | xargs)
python manage.py runserver
# → http://127.0.0.1:8000/
```

## Local development (Docker Compose)

```bash
cp .env.example .env   # edit if needed
docker compose up --build
# → http://localhost/
```

---

## AWS EC2 deployment

### 1. Launch an EC2 instance

| Setting | Value |
|---|---|
| AMI | Ubuntu Server 22.04 LTS (HVM) |
| Instance type | t2.micro (free-tier eligible) |
| Key pair | Create or select an existing .pem key |
| Security group inbound rules | SSH (22) from your IP · HTTP (80) from 0.0.0.0/0 |

### 2. Connect via SSH

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

### 3. Edit the deploy script (once, before running)

Open `scripts/deploy.sh` and replace the placeholder on this line:

```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/django-hello-world.git "$APP_DIR"
```

### 4. Run the automated deploy script

```bash
# On the EC2 instance
git clone https://github.com/<YOUR_GITHUB_USERNAME>/django-hello-world.git
cd django-hello-world

chmod +x scripts/deploy.sh
./scripts/deploy.sh
```

The script will:
1. Install system packages (`python3`, `nginx`, `git`)
2. Clone/pull the repository
3. Create a Python virtual environment and install dependencies
4. Detect a missing `.env` and copy the template — **you must fill it in, then re-run**
5. Install and start the Gunicorn **systemd** service
6. Configure and reload **Nginx** as a reverse proxy

### 5. Fill in `.env` (first run only)

```bash
nano /home/ubuntu/django-hello-world/.env
```

```dotenv
DJANGO_SECRET_KEY=<50-char random string>
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=<EC2_PUBLIC_IP> <your-domain.com>
```

Then re-run the script:

```bash
./scripts/deploy.sh
```

### 6. Verify

```bash
curl http://<EC2_PUBLIC_IP>/
# → {"message": "hello world!"}
```

---

## Manual deployment steps (step-by-step alternative)

If you prefer to run each command individually instead of using `deploy.sh`:

```bash
# ── System packages ───────────────────────────────────────────────
sudo apt-get update -y
sudo apt-get install -y python3 python3-pip python3-venv nginx git

# ── Clone repo ────────────────────────────────────────────────────
git clone https://github.com/<YOUR_USERNAME>/django-hello-world.git \
          /home/ubuntu/django-hello-world
cd /home/ubuntu/django-hello-world

# ── Python env ────────────────────────────────────────────────────
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# ── Environment ───────────────────────────────────────────────────
cp .env.example .env
nano .env   # fill in SECRET_KEY and ALLOWED_HOSTS

# ── Gunicorn systemd service ──────────────────────────────────────
sudo mkdir -p /var/log/gunicorn
sudo chown ubuntu:www-data /var/log/gunicorn

sudo cp nginx/gunicorn.service /etc/systemd/system/gunicorn.service
sudo systemctl daemon-reload
sudo systemctl enable gunicorn
sudo systemctl start gunicorn
sudo systemctl status gunicorn   # should show "active (running)"

# ── Nginx ─────────────────────────────────────────────────────────
sudo cp nginx/django_hello_world.conf \
        /etc/nginx/sites-available/django_hello_world
sudo ln -s /etc/nginx/sites-available/django_hello_world \
           /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t                    # must print "syntax is ok"
sudo systemctl restart nginx

# ── Test ──────────────────────────────────────────────────────────
curl http://localhost/
```

---

## Architecture

```
Internet
   │
   │ :80
   ▼
┌─────────────────────────────────┐
│  Nginx (reverse proxy)          │
│  /etc/nginx/sites-enabled/...   │
└──────────────┬──────────────────┘
               │ proxy_pass http://127.0.0.1:8000
               ▼
┌─────────────────────────────────┐
│  Gunicorn (WSGI server)         │
│  3 worker processes             │
│  bound to 127.0.0.1:8000        │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  Django application             │
│  myapp.wsgi:application         │
│  GET / → {"message":"hello…"}   │
└─────────────────────────────────┘
```

---

## Useful commands

```bash
# Check service status
sudo systemctl status gunicorn
sudo systemctl status nginx

# View logs
sudo journalctl -u gunicorn -f          # live Gunicorn logs
sudo tail -f /var/log/gunicorn/error.log
sudo tail -f /var/log/nginx/error.log

# Restart after a code change
cd /home/ubuntu/django-hello-world && git pull
sudo systemctl restart gunicorn

# Reload Nginx config without downtime
sudo nginx -t && sudo systemctl reload nginx
```

---

## Environment variables reference

| Variable | Default | Description |
|---|---|---|
| `DJANGO_SECRET_KEY` | `change-me-in-production` | Django secret key — **must** be overridden in production |
| `DJANGO_DEBUG` | `False` | Set to `True` for local development only |
| `DJANGO_ALLOWED_HOSTS` | `localhost 127.0.0.1` | Space-separated list of allowed hostnames/IPs |
