After you deploy the app, you will need to setup a reverse proxy.

Please Check Below For Examples

## Nginx

```
server {
    listen 80;
    server_name communitycad.app;

    # Redirect all HTTP traffic to HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name communitycad.app;

    ssl_certificate /etc/nginx/ssl/communitycad.app/fullchain.cer;
    ssl_certificate_key /etc/nginx/ssl/communitycad.app/private.key;

    # SSL settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_ecdh_curve secp384r1;
    ssl_stapling on;
    ssl_stapling_verify on;

    # Security headers
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    location / {
        proxy_pass https://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Apache

```
Coming Soon
```

## Cloudflare Tunnels

# Setting up Cloudflare Tunnels for Community CAD

This guide demonstrates the process of configuring Cloudflare Tunnels for your Community CAD instance. By leveraging Cloudflare Tunnels, you can associate a domain name with SSL certification to your Community CAD deployment.

## Prerequisites

- A domain name managed through Cloudflare DNS
- Community CAD Deploymemnt
- [A Cloudflare account](https://dash.cloudflare.com/sign-up)

## Getting Started

### 1. Access Cloudflare Dashboard

1. Navigate to the [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com) and log in using your Cloudflare account credentials.
2. Within your dashboard, navigate to your account, select Zero Trust (one.dash.cloudflare.com), proceed to Networks, and then Tunnels.

### 2. Establish a Cloudflare Tunnel for Community CAD

1. Click on the "Create a Tunnel" option.
2. Provide a name for your tunnel (e.g., "Community CAD Tunnel").
3. Follow the on-screen instructions to install Cloudflared on your server (Install Connector).
4. Upon successful connection, proceed by clicking "Next".

### 3. Configure Domain Name for Community CAD

1. Specify the settings for your domain:

   - **Subdomain:** Choose a subdomain for your Community CAD instance. For instance, if you prefer `cad.example.com`, input `cad`.
   - **Domain:** Enter your Cloudflare-connected domain. For example, if your domain is `cad.example.com`, enter `example.com`.
   - **Path:** Leave this field empty.

   - **Service Type:** Select `HTTPS`.
   - **URL:** Set to `localhost:8000`.
   - Click on `Additional application settings` -> `TLS`
       - **No TLS Verify:** Enabled.

2. Save your tunnel settings.
3. Return to the Tunnels dashboard.

Following these configurations, your Community CAD instance will be accessible through the designated domain name, offering SSL encryption for secure access.
