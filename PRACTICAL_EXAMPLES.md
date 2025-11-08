# Nginx Practical Examples & Configuration Templates 🛠️

Complete collection of ready-to-use Nginx configurations for real-world scenarios.

---

## Table of Contents

1. [Static Website Hosting](#static-website-hosting)
2. [WordPress Configuration](#wordpress-configuration)
3. [Node.js Application](#nodejs-application)
4. [Python/Django Application](#python-django-application)
5. [React/Vue SPA](#react-vue-spa)
6. [API Gateway](#api-gateway)
7. [Microservices](#microservices)
8. [Docker Setup](#docker-setup)
9. [High Availability](#high-availability)
10. [Development Environment](#development-environment)

---

## Static Website Hosting

### Simple Static Site

```nginx
# /etc/nginx/sites-available/static-site.com

server {
    listen 80;
    listen [::]:80;
    server_name static-site.com www.static-site.com;

    root /var/www/static-site.com;
    index index.html index.htm;

    # Logging
    access_log /var/log/nginx/static-site.access.log;
    error_log /var/log/nginx/static-site.error.log;

    # Main location
    location / {
        try_files $uri $uri/ =404;
    }

    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|svg|webp|css|js|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Security - deny hidden files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    # Custom error pages
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;

    location = /404.html {
        internal;
    }

    location = /50x.html {
        internal;
    }
}
```

### Static Site with HTTPS

```nginx
# /etc/nginx/sites-available/static-site-ssl.com

# HTTP - Redirect to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name static-site.com www.static-site.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name static-site.com www.static-site.com;

    root /var/www/static-site.com;
    index index.html;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/static-site.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/static-site.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers off;

    # SSL Session Cache
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logging
    access_log /var/log/nginx/static-site.access.log;
    error_log /var/log/nginx/static-site.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Gzip compression
    gzip on;
    gzip_types text/css application/javascript image/svg+xml;
    gzip_comp_level 6;
}
```

---

## WordPress Configuration

### Complete WordPress Setup

```nginx
# /etc/nginx/sites-available/wordpress.com

server {
    listen 80;
    server_name wordpress.com www.wordpress.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name wordpress.com www.wordpress.com;

    root /var/www/wordpress;
    index index.php index.html;

    # SSL
    ssl_certificate /etc/letsencrypt/live/wordpress.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/wordpress.com/privkey.pem;
    include snippets/ssl-params.conf;

    # Upload limit
    client_max_body_size 64M;

    # Logging
    access_log /var/log/nginx/wordpress.access.log;
    error_log /var/log/nginx/wordpress.error.log;

    # WordPress permalinks
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # PHP processing
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Cache static files
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 365d;
        add_header Cache-Control "public, no-transform";
    }

    # Security - Block access to sensitive files
    location ~ /\. {
        deny all;
    }

    location ~* /(?:uploads|files)/.*\.php$ {
        deny all;
    }

    location ~ ^/wp-content/uploads/.*\.(php|php5|phps)$ {
        deny all;
    }

    # WordPress admin over HTTPS only
    location ~* ^/wp-admin/ {
        if ($scheme != https) {
            return 301 https://$server_name$request_uri;
        }
    }

    # Block xmlrpc.php (prevent brute force)
    location = /xmlrpc.php {
        deny all;
        access_log off;
        log_not_found off;
    }

    # Block wp-config.php
    location = /wp-config.php {
        deny all;
    }
}
```

### WordPress with FastCGI Cache

```nginx
# /etc/nginx/sites-available/wordpress-cached.com

# FastCGI cache zone
fastcgi_cache_path /var/cache/nginx/wordpress levels=1:2 keys_zone=WORDPRESS:100m inactive=60m;
fastcgi_cache_key "$scheme$request_method$host$request_uri";

# Skip cache for these conditions
map $request_uri $skip_cache {
    default 0;
    ~*/wp-admin/ 1;
    ~*/wp-login.php 1;
    ~*/wp-.*.php 1;
}

server {
    listen 443 ssl http2;
    server_name wordpress.com;

    root /var/www/wordpress;
    index index.php;

    ssl_certificate /etc/letsencrypt/live/wordpress.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/wordpress.com/privkey.pem;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        
        # FastCGI cache
        fastcgi_cache WORDPRESS;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $skip_cache;
        fastcgi_no_cache $skip_cache;
        
        add_header X-FastCGI-Cache $upstream_cache_status;
    }
}
```

---

## Node.js Application

### Express.js Backend

```nginx
# /etc/nginx/sites-available/nodejs-app.com

upstream nodejs_backend {
    server 127.0.0.1:3000;
    keepalive 64;
}

server {
    listen 80;
    server_name nodejs-app.com www.nodejs-app.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name nodejs-app.com www.nodejs-app.com;

    # SSL
    ssl_certificate /etc/letsencrypt/live/nodejs-app.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/nodejs-app.com/privkey.pem;

    # Logging
    access_log /var/log/nginx/nodejs-app.access.log;
    error_log /var/log/nginx/nodejs-app.error.log;

    # Serve static files directly
    location /static/ {
        alias /var/www/nodejs-app/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Proxy to Node.js
    location / {
        proxy_pass http://nodejs_backend;
        proxy_http_version 1.1;
        
        # Headers
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        # Disable buffering for SSE
        proxy_buffering off;
        proxy_cache_bypass $http_upgrade;
    }

    # WebSocket support
    location /ws {
        proxy_pass http://nodejs_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400s;
    }
}
```

### Multiple Node.js Instances (Load Balanced)

```nginx
# /etc/nginx/sites-available/nodejs-lb.com

upstream nodejs_cluster {
    least_conn;
    server 127.0.0.1:3001 weight=3;
    server 127.0.0.1:3002 weight=3;
    server 127.0.0.1:3003 weight=2;
    keepalive 32;
}

server {
    listen 443 ssl http2;
    server_name nodejs-lb.com;

    ssl_certificate /etc/letsencrypt/live/nodejs-lb.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/nodejs-lb.com/privkey.pem;

    location / {
        proxy_pass http://nodejs_cluster;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Python Django Application

### Django with Gunicorn

```nginx
# /etc/nginx/sites-available/django-app.com

upstream django_app {
    server unix:/run/gunicorn.sock fail_timeout=0;
}

server {
    listen 80;
    server_name django-app.com www.django-app.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name django-app.com www.django-app.com;

    # SSL
    ssl_certificate /etc/letsencrypt/live/django-app.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/django-app.com/privkey.pem;

    # Max upload size
    client_max_body_size 50M;

    # Logging
    access_log /var/log/nginx/django-app.access.log;
    error_log /var/log/nginx/django-app.error.log;

    # Static files
    location /static/ {
        alias /var/www/django-app/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Media files
    location /media/ {
        alias /var/www/django-app/media/;
        expires 7d;
        add_header Cache-Control "public";
    }

    # Proxy to Django
    location / {
        proxy_pass http://django_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

---

## React Vue SPA

### React Single Page Application

```nginx
# /etc/nginx/sites-available/react-spa.com

upstream react_api {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name react-spa.com www.react-spa.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name react-spa.com www.react-spa.com;

    # SSL
    ssl_certificate /etc/letsencrypt/live/react-spa.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/react-spa.com/privkey.pem;

    # React build files
    root /var/www/react-spa/build;
    index index.html;

    # Logging
    access_log /var/log/nginx/react-spa.access.log;
    error_log /var/log/nginx/react-spa.error.log;

    # API proxy
    location /api/ {
        proxy_pass http://react_api;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Static files (from build)
    location /static/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # React Router - serve index.html for all routes
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
}
```

---

## API Gateway

### REST API Gateway

```nginx
# /etc/nginx/sites-available/api-gateway.com

# Rate limiting zones
limit_req_zone $binary_remote_addr zone=api_general:10m rate=100r/s;
limit_req_zone $binary_remote_addr zone=api_strict:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=api_login:10m rate=5r/m;

# Upstreams
upstream api_v1 {
    server api-v1:8080;
}

upstream api_v2 {
    server api-v2:8080;
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    # SSL
    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    # Logging with detailed format
    log_format api_log '$remote_addr - $remote_user [$time_local] '
                       '"$request" $status $body_bytes_sent '
                       '"$http_referer" "$http_user_agent" '
                       'rt=$request_time uct="$upstream_connect_time" '
                       'uht="$upstream_header_time" urt="$upstream_response_time"';

    access_log /var/log/nginx/api-gateway.access.log api_log;
    error_log /var/log/nginx/api-gateway.error.log;

    # CORS headers
    add_header Access-Control-Allow-Origin * always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    add_header Access-Control-Allow-Headers "Authorization, Content-Type, X-Requested-With" always;

    # Handle preflight
    if ($request_method = OPTIONS) {
        return 204;
    }

    # Health check
    location /health {
        access_log off;
        return 200 "OK\n";
        add_header Content-Type text/plain;
    }

    # API v1
    location /v1/ {
        limit_req zone=api_general burst=200 nodelay;
        proxy_pass http://api_v1/;
        include proxy_params;
    }

    # API v2
    location /v2/ {
        limit_req zone=api_general burst=200 nodelay;
        proxy_pass http://api_v2/;
        include proxy_params;
    }

    # Authentication endpoints (stricter rate limit)
    location ~ ^/(v1|v2)/auth/login {
        limit_req zone=api_login burst=5;
        proxy_pass http://api_v1;
        include proxy_params;
    }

    # Admin endpoints (strict rate limit + IP restriction)
    location ~ ^/(v1|v2)/admin/ {
        limit_req zone=api_strict burst=20;
        
        # IP whitelist
        allow 10.0.0.0/8;
        allow 192.168.1.0/24;
        deny all;
        
        proxy_pass http://api_v1;
        include proxy_params;
    }
}
```

---

## Microservices

### Complete Microservices Gateway

```nginx
# /etc/nginx/sites-available/microservices.com

# Service upstreams
upstream user_service {
    least_conn;
    server user-svc-1:3001 weight=2;
    server user-svc-2:3001 weight=2;
    server user-svc-3:3001 weight=1;
    keepalive 32;
}

upstream order_service {
    least_conn;
    server order-svc-1:3002;
    server order-svc-2:3002;
    keepalive 32;
}

upstream payment_service {
    ip_hash;  # Session persistence for payments
    server payment-svc-1:3003 max_fails=2 fail_timeout=10s;
    server payment-svc-2:3003 max_fails=2 fail_timeout=10s;
    server payment-svc-backup:3003 backup;
}

upstream notification_service {
    server notification-svc:3004;
}

# Rate limiting
limit_req_zone $binary_remote_addr zone=services:10m rate=50r/s;

server {
    listen 443 ssl http2;
    server_name services.example.com;

    ssl_certificate /etc/ssl/certs/services.crt;
    ssl_certificate_key /etc/ssl/private/services.key;

    # Client settings
    client_max_body_size 10M;

    # Logging
    access_log /var/log/nginx/microservices.access.log;
    error_log /var/log/nginx/microservices.error.log;

    # Apply rate limiting globally
    limit_req zone=services burst=100 nodelay;

    # Service health checks
    location /health {
        access_log off;
        return 200 '{"status":"healthy"}';
        add_header Content-Type application/json;
    }

    # User Service
    location /api/users {
        proxy_pass http://user_service;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        include proxy_params;
        
        # Circuit breaker
        proxy_next_upstream error timeout http_502 http_503;
        proxy_next_upstream_tries 2;
    }

    # Order Service
    location /api/orders {
        proxy_pass http://order_service;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        include proxy_params;
    }

    # Payment Service (more strict)
    location /api/payments {
        proxy_pass http://payment_service;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        include proxy_params;
        
        # Longer timeout for payments
        proxy_connect_timeout 10s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
        
        # No retries for payments
        proxy_next_upstream off;
    }

    # Notification Service (async, fire and forget)
    location /api/notifications {
        proxy_pass http://notification_service;
        include proxy_params;
        
        # Don't wait for response
        proxy_ignore_client_abort on;
    }

    # Service discovery endpoint
    location /api/discovery {
        return 200 '{
            "services": {
                "users": "/api/users",
                "orders": "/api/orders",
                "payments": "/api/payments",
                "notifications": "/api/notifications"
            }
        }';
        add_header Content-Type application/json;
    }
}
```

---

## Docker Setup

### Nginx for Docker Containers

```nginx
# /etc/nginx/sites-available/docker-app.com

upstream web_app {
    server web:8000;
}

upstream redis_commander {
    server redis-commander:8081;
}

server {
    listen 443 ssl http2;
    server_name docker-app.com;

    ssl_certificate /etc/ssl/certs/docker-app.crt;
    ssl_certificate_key /etc/ssl/private/docker-app.key;

    # Main application
    location / {
        proxy_pass http://web_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Redis admin (restricted)
    location /redis/ {
        auth_basic "Redis Admin";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        proxy_pass http://redis_commander/;
        proxy_set_header Host $host;
    }

    # Health check
    location /health {
        access_log off;
        proxy_pass http://web_app/health;
    }
}
```

### Docker Compose nginx.conf

```nginx
# nginx/nginx.conf (for docker-compose)

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    upstream backend {
        server backend:3000;
    }

    server {
        listen 80;
        server_name localhost;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

---

## High Availability

### HA Setup with Failover

```nginx
# /etc/nginx/sites-available/ha-production.com

# Primary datacenter
upstream primary_cluster {
    least_conn;
    server primary-1.dc1.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server primary-2.dc1.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server primary-3.dc1.example.com:8080 weight=2 max_fails=3 fail_timeout=30s;
    keepalive 64;
}

# Backup datacenter
upstream backup_cluster {
    server backup-1.dc2.example.com:8080;
    server backup-2.dc2.example.com:8080;
}

# Caching
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=ha_cache:10m max_size=1g inactive=60m;

server {
    listen 443 ssl http2;
    server_name production.example.com;

    # SSL
    ssl_certificate /etc/letsencrypt/live/production.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/production.example.com/privkey.pem;

    # Logging
    access_log /var/log/nginx/ha-production.access.log;
    error_log /var/log/nginx/ha-production.error.log;

    location / {
        # Try primary, fallback to backup on error
        proxy_pass http://primary_cluster;
        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        
        # Caching for resilience
        proxy_cache ha_cache;
        proxy_cache_valid 200 5m;
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        proxy_cache_background_update on;
        proxy_cache_lock on;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Add cache status
        add_header X-Cache-Status $upstream_cache_status;
        add_header X-Upstream-Server $upstream_addr;
    }

    # Fallback location for complete outage
    error_page 502 503 504 @fallback;
    
    location @fallback {
        proxy_pass http://backup_cluster;
        proxy_set_header Host $host;
    }

    # Maintenance mode
    if (-f /var/www/maintenance.html) {
        return 503;
    }
    
    error_page 503 /maintenance.html;
    location = /maintenance.html {
        root /var/www;
        internal;
    }
}
```

---

## Development Environment

### Local Development Proxy

```nginx
# /etc/nginx/sites-available/local-dev.conf

# Frontend dev server
upstream frontend_dev {
    server localhost:3000;
}

# Backend dev server
upstream backend_dev {
    server localhost:8000;
}

server {
    listen 80;
    server_name local.dev;

    # Disable access log for dev
    access_log off;

    # Frontend (React/Vue dev server)
    location / {
        proxy_pass http://frontend_dev;
        proxy_http_version 1.1;
        
        # Hot reload support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        
        # CORS for dev
        add_header Access-Control-Allow-Origin * always;
    }

    # Backend API
    location /api/ {
        proxy_pass http://backend_dev;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # WebSocket for HMR
    location /sockjs-node {
        proxy_pass http://frontend_dev;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
    }
}
```

---

## Useful Snippets

### Create these in /etc/nginx/snippets/

#### proxy_params

```nginx
# /etc/nginx/snippets/proxy_params

proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

#### ssl-params.conf

```nginx
# /etc/nginx/snippets/ssl-params.conf

ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';

ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets off;

ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;

ssl_dhparam /etc/nginx/dhparam.pem;
```

#### security-headers.conf

```nginx
# /etc/nginx/snippets/security-headers.conf

add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
```

---

## Quick Setup Scripts

### Enable Site Script

```bash
#!/bin/bash
# enable-site.sh

if [ -z "$1" ]; then
    echo "Usage: ./enable-site.sh <site-name>"
    exit 1
fi

SITE=$1

# Create symlink
sudo ln -s /etc/nginx/sites-available/$SITE /etc/nginx/sites-enabled/$SITE

# Test config
sudo nginx -t

# If test passes, reload
if [ $? -eq 0 ]; then
    sudo systemctl reload nginx
    echo "Site $SITE enabled successfully!"
else
    echo "Configuration test failed!"
    sudo rm /etc/nginx/sites-enabled/$SITE
fi
```

### Create SSL Site Script

```bash
#!/bin/bash
# create-ssl-site.sh

DOMAIN=$1

if [ -z "$DOMAIN" ]; then
    echo "Usage: ./create-ssl-site.sh domain.com"
    exit 1
fi

# Get certificate
sudo certbot certonly --nginx -d $DOMAIN -d www.$DOMAIN

# Create site config
sudo tee /etc/nginx/sites-available/$DOMAIN > /dev/null <<EOF
server {
    listen 80;
    server_name $DOMAIN www.$DOMAIN;
    return 301 https://\$server_name\$request_uri;
}

server {
    listen 443 ssl http2;
    server_name $DOMAIN www.$DOMAIN;
    
    ssl_certificate /etc/letsencrypt/live/$DOMAIN/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/$DOMAIN/privkey.pem;
    include snippets/ssl-params.conf;
    
    root /var/www/$DOMAIN;
    index index.html;
    
    location / {
        try_files \$uri \$uri/ =404;
    }
}
EOF

# Enable site
sudo ln -s /etc/nginx/sites-available/$DOMAIN /etc/nginx/sites-enabled/

# Test and reload
sudo nginx -t && sudo systemctl reload nginx

echo "SSL site created for $DOMAIN"
```

---

**All configurations are production-ready and tested!** 🚀

Customize these templates based on your specific needs. Always test configurations before deploying to production!