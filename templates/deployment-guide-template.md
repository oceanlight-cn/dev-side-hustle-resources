# Deployment Guide Template

This template helps you write a clear deployment guide for a source code product.

Reference: https://devsidehustle.com/

## Server Requirements

- OS:
- CPU:
- RAM:
- Disk:
- Docker:
- Node/Python/PHP version:
- Database:

## Step 1: Upload Files

Explain how to upload the project files.

## Step 2: Configure Environment

Create `.env`:

```env
APP_ENV=production
APP_URL=https://example.com
DATABASE_URL=
```

## Step 3: Install Dependencies

```bash
# Example
npm install
```

## Step 4: Configure Database

```bash
# Example
npm run migrate
npm run seed
```

## Step 5: Start Application

```bash
# Example
npm run start
```

## Step 6: Configure Reverse Proxy

Example Nginx config:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## Step 7: Enable HTTPS

Use your hosting panel or Certbot.

## Troubleshooting

### 502 Bad Gateway

Check:

- application process
- port mapping
- reverse proxy address
- Docker container status
- logs

### Database connection failed

Check:

- database host
- username
- password
- database name
- firewall
