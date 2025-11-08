# Modules 09-14: Quick Reference Guide 🚀

This document provides comprehensive coverage of the remaining Nginx modules with examples, exercises, and best practices.

---

# Module 09: Caching 💾

## What is Caching?

Caching stores responses to reduce backend load and improve performance.

### Benefits
- ✅ Faster response times
- ✅ Reduced backend load
- ✅ Lower bandwidth usage
- ✅ Better scalability

## Proxy Caching

### Basic Proxy Cache Setup

```nginx
# Define cache path
http {
    proxy_cache_path /var/cache/nginx levels=1:2 
                     keys_zone=my_cache:10m 
                     max_size=1g 
                     inactive=60m 
                     use_temp_path=off;
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_cache my_cache;
        proxy_pass http://backend;
        
        # Cache for 5 minutes
        proxy_cache_valid 200 5m;
        proxy_cache_valid 404 1m;
        
        # Add cache status header
        add_header X-Cache-Status $upstream_cache_status;
        
        # Cache key
        proxy_cache_key "$scheme$request_method$host$request_uri";
    }
}
```

### Cache Parameters Explained

```nginx
proxy_cache_path /var/cache/nginx   # Cache directory
    levels=1:2                       # Directory hierarchy
    keys_zone=my_cache:10m           # Shared memory zone (10MB)
    max_size=1g                      # Maximum cache size (1GB)
    inactive=60m                     # Remove if not accessed in 60 min
    use_temp_path=off;               # Write directly to cache
```

### Selective Caching

```nginx
server {
    location / {
        proxy_cache my_cache;
        proxy_pass http://backend;
        
        # Only cache GET and HEAD
        proxy_cache_methods GET HEAD;
        
        # Don't cache for logged-in users
        proxy_cache_bypass $cookie_session;
        proxy_no_cache $cookie_session;
        
        # Cache different content types differently
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        proxy_cache_valid any 1m;
    }
}
```

### Cache Bypass Conditions

```nginx
# Set cache bypass conditions
map $request_uri $skip_cache {
    default 0;
    ~*\.(jpg|jpeg|png|gif|ico|css|js)$ 0;
    ~*/admin/ 1;
    ~*/api/ 1;
}

server {
    location / {
        proxy_cache my_cache;
        proxy_cache_bypass $skip_cache;
        proxy_no_cache $skip_cache;
        proxy_pass http://backend;
    }
}
```

### Cache Purging

```nginx
# Cache purge location (limit access)
location ~ /purge(/.*) {
    allow 127.0.0.1;
    deny all;
    
    proxy_cache_purge my_cache "$scheme$request_method$host$1";
}

# Test purging:
# curl http://localhost/purge/api/users
```

## FastCGI Caching (PHP)

```nginx
# Define cache
http {
    fastcgi_cache_path /var/cache/nginx/fastcgi 
                       levels=1:2 
                       keys_zone=php_cache:10m 
                       max_size=1g 
                       inactive=60m;
}

server {
    location ~ \.php$ {
        fastcgi_cache php_cache;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $skip_cache;
        fastcgi_no_cache $skip_cache;
        
        fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        
        add_header X-FastCGI-Cache $upstream_cache_status;
    }
}
```

## Micro-caching (1 second)

```nginx
# Perfect for high-traffic dynamic sites
location / {
    proxy_cache my_cache;
    proxy_cache_valid 200 1s;  # Cache for only 1 second
    proxy_cache_use_stale updating;
    proxy_cache_background_update on;
    proxy_cache_lock on;
    
    proxy_pass http://backend;
}
```

---

# Module 10: Security 🔒

## Rate Limiting

### Basic Rate Limiting

```nginx
http {
    # Define rate limit zone (10MB = ~160k IPs)
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    
    server {
        location / {
            limit_req zone=general burst=20 nodelay;
            proxy_pass http://backend;
        }
    }
}
```

### Multiple Rate Limits

```nginx
http {
    # General traffic
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    
    # API endpoints (stricter)
    limit_req_zone $binary_remote_addr zone=api:10m rate=5r/s;
    
    # Login attempts (very strict)
    limit_req_zone $binary_remote_addr zone=login:10m rate=1r/m;
    
    server {
        location / {
            limit_req zone=general burst=20;
            proxy_pass http://backend;
        }
        
        location /api/ {
            limit_req zone=api burst=10 nodelay;
            proxy_pass http://backend;
        }
        
        location /login {
            limit_req zone=login burst=5;
            proxy_pass http://backend;
        }
    }
}
```

## Connection Limiting

```nginx
http {
    # Limit concurrent connections per IP
    limit_conn_zone $binary_remote_addr zone=addr:10m;
    
    server {
        # Max 10 concurrent connections per IP
        limit_conn addr 10;
        
        location /downloads/ {
            # Only 1 download at a time per IP
            limit_conn addr 1;
            
            # Limit bandwidth to 500 KB/s
            limit_rate 500k;
        }
    }
}
```

## Basic Authentication

```nginx
# Create password file
# sudo htpasswd -c /etc/nginx/.htpasswd admin

server {
    location /admin/ {
        auth_basic "Restricted Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        proxy_pass http://backend;
    }
}
```

## IP Whitelisting/Blacklisting

```nginx
server {
    # Allow specific IPs
    location /admin/ {
        allow 192.168.1.0/24;
        allow 10.0.0.0/8;
        deny all;
        
        proxy_pass http://backend;
    }
    
    # Block specific IPs
    location / {
        deny 123.45.67.89;
        deny 98.76.54.0/24;
        allow all;
    }
}
```

## Security Headers

```nginx
server {
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    
    # Prevent clickjacking
    add_header X-Frame-Options "SAMEORIGIN" always;
    
    # Prevent MIME sniffing
    add_header X-Content-Type-Options "nosniff" always;
    
    # XSS Protection
    add_header X-XSS-Protection "1; mode=block" always;
    
    # Referrer Policy
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    
    # Content Security Policy
    add_header Content-Security-Policy "default-src 'self' https:; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';" always;
    
    # Permissions Policy
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
}
```

## Block User Agents

```nginx
# Block bad bots
map $http_user_agent $bad_bot {
    default 0;
    ~*malicious 1;
    ~*bot 1;
    ~*crawl 1;
    ~*spider 1;
}

server {
    if ($bad_bot) {
        return 403;
    }
}
```

## Prevent Hotlinking

```nginx
location ~* \.(jpg|jpeg|png|gif)$ {
    valid_referers none blocked example.com *.example.com;
    
    if ($invalid_referer) {
        return 403;
    }
}
```

---

# Module 11: Performance Tuning ⚡

## Worker Configuration

```nginx
# Main context
user nginx;
worker_processes auto;  # Use all CPU cores
worker_rlimit_nofile 65535;  # Max open files

events {
    worker_connections 4096;  # Per worker
    use epoll;  # Linux
    multi_accept on;
}
```

## Buffer Tuning

```nginx
http {
    # Client buffers
    client_body_buffer_size 128k;
    client_max_body_size 50m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    
    # Proxy buffers
    proxy_buffer_size 4k;
    proxy_buffers 8 4k;
    proxy_busy_buffers_size 8k;
}
```

## Keepalive Connections

```nginx
http {
    # Client keepalive
    keepalive_timeout 65;
    keepalive_requests 100;
    
    # Upstream keepalive
    upstream backend {
        server backend1.example.com;
        server backend2.example.com;
        keepalive 32;  # Connection pool
    }
    
    server {
        location / {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }
    }
}
```

## Gzip Compression

```nginx
http {
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 1000;
    gzip_disable "msie6";
    
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;
}
```

## Static File Optimization

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
    
    # Serve pre-compressed files
    gzip_static on;
    
    # Open file cache
    open_file_cache max=1000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
}
```

## TCP Optimizations

```nginx
http {
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
}
```

---

# Module 12: Logging & Monitoring 📊

## Custom Log Formats

```nginx
http {
    # Detailed log format
    log_format detailed '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '"$http_referer" "$http_user_agent" '
                        'rt=$request_time uct="$upstream_connect_time" '
                        'uht="$upstream_header_time" urt="$upstream_response_time"';
    
    # JSON format
    log_format json escape=json '{'
        '"time": "$time_local",'
        '"remote_addr": "$remote_addr",'
        '"request": "$request",'
        '"status": $status,'
        '"body_bytes_sent": $body_bytes_sent,'
        '"request_time": $request_time,'
        '"upstream_response_time": "$upstream_response_time"'
    '}';
    
    # Use custom format
    access_log /var/log/nginx/access.log detailed;
}
```

## Conditional Logging

```nginx
# Don't log health checks
map $request_uri $loggable {
    default 1;
    /health 0;
    /ping 0;
}

server {
    access_log /var/log/nginx/access.log combined if=$loggable;
}
```

## Error Log Levels

```nginx
# Levels: debug, info, notice, warn, error, crit, alert, emerg
error_log /var/log/nginx/error.log warn;

# Debug for specific location
location /debug/ {
    error_log /var/log/nginx/debug.log debug;
}
```

## Log Rotation

```bash
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily
    rotate 14
    missingok
    compress
    delaycompress
    notifempty
    create 0640 nginx adm
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}
```

## Status Module

```nginx
# Compile with --with-http_stub_status_module

server {
    listen 8080;
    
    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}

# Access: curl http://localhost:8080/nginx_status
```

## Real-time Log Analysis

```bash
# Watch access log
tail -f /var/log/nginx/access.log

# Count status codes
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Top 10 IPs
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# Top 10 URLs
awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# Average response time
awk '{sum+=$NF; count++} END {print sum/count}' /var/log/nginx/access.log

# 404 errors
grep ' 404 ' /var/log/nginx/access.log

# Requests per minute
awk '{print $4}' /var/log/nginx/access.log | cut -d: -f1-2 | sort | uniq -c
```

---

# Module 13: Advanced Topics 🎓

## Rewrite Rules

```nginx
# Rewrite syntax: rewrite regex replacement [flag];
# Flags: last, break, redirect, permanent

server {
    # Redirect old to new
    rewrite ^/old-page$ /new-page permanent;
    
    # Rewrite with capture groups
    rewrite ^/user/(\w+)$ /profile.php?user=$1 last;
    
    # Multiple rewrites
    rewrite ^/product/(\d+)$ /products.php?id=$1 last;
    rewrite ^/category/(\w+)$ /categories.php?name=$1 last;
    
    # Conditional rewrite
    if ($scheme = http) {
        rewrite ^ https://$server_name$request_uri permanent;
    }
}
```

## Maps

```nginx
# Map for efficient conditionals
http {
    # Map device type
    map $http_user_agent $device {
        default desktop;
        ~*mobile mobile;
        ~*tablet tablet;
    }
    
    # Map backend based on URI
    map $request_uri $backend {
        default backend1;
        ~^/api/ backend2;
        ~^/admin/ backend3;
    }
    
    server {
        location / {
            proxy_pass http://$backend;
        }
    }
}
```

## Variables

```nginx
# Set custom variables
server {
    set $my_var "value";
    set $cache_key "$scheme$request_method$host$request_uri";
    
    # Use in configuration
    proxy_cache_key $cache_key;
    
    # Return variable value
    location /debug {
        return 200 "Device: $device, Backend: $backend\n";
        add_header Content-Type text/plain;
    }
}
```

## GeoIP (Legacy)

```nginx
http {
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    geoip_city /usr/share/GeoIP/GeoLiteCity.dat;
    
    map $geoip_country_code $allowed_country {
        default no;
        US yes;
        CA yes;
        GB yes;
    }
    
    server {
        if ($allowed_country = no) {
            return 403;
        }
    }
}
```

## Stream Module (TCP/UDP)

```nginx
stream {
    # MySQL load balancing
    upstream mysql_backend {
        server db1.example.com:3306;
        server db2.example.com:3306;
    }
    
    server {
        listen 3306;
        proxy_pass mysql_backend;
    }
    
    # SSH proxy
    server {
        listen 2222;
        proxy_pass ssh.example.com:22;
    }
}
```

## Embedded Lua (OpenResty)

```nginx
# Requires OpenResty or lua-nginx-module
location /lua {
    default_type text/html;
    content_by_lua_block {
        ngx.say("<h1>Hello from Lua!</h1>")
        ngx.say("<p>URI: ", ngx.var.uri, "</p>")
    }
}
```

---

# Module 14: Real-World Projects 🚀

## Project 1: WordPress Site

```nginx
server {
    listen 80;
    server_name wordpress.example.com;
    root /var/www/wordpress;
    index index.php;
    
    # WordPress permalinks
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    
    # PHP processing
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
    
    # Cache static files
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Security
    location ~ /\. {
        deny all;
    }
    
    location ~* /(?:uploads|files)/.*\.php$ {
        deny all;
    }
}
```

## Project 2: Node.js + React SPA

```nginx
# Backend API
upstream nodejs_api {
    server localhost:3000;
}

server {
    listen 80;
    server_name app.example.com;
    
    # React app (built files)
    root /var/www/react-app/build;
    index index.html;
    
    # API requests
    location /api/ {
        proxy_pass http://nodejs_api;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
    
    # React Router (SPA)
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Static assets
    location /static/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## Project 3: Microservices Gateway

```nginx
# Service upstreams
upstream user_service {
    server user-svc:3001;
}

upstream order_service {
    server order-svc:3002;
}

upstream payment_service {
    server payment-svc:3003;
}

# Rate limiting
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/s;

server {
    listen 80;
    server_name api.example.com;
    
    # CORS
    add_header Access-Control-Allow-Origin * always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
    
    if ($request_method = OPTIONS) {
        return 204;
    }
    
    # Apply rate limiting
    limit_req zone=api_limit burst=200 nodelay;
    
    # User service
    location /api/users/ {
        proxy_pass http://user_service/;
        include proxy_params;
    }
    
    # Order service
    location /api/orders/ {
        proxy_pass http://order_service/;
        include proxy_params;
    }
    
    # Payment service
    location /api/payments/ {
        proxy_pass http://payment_service/;
        include proxy_params;
    }
    
    # Health check
    location /health {
        access_log off;
        return 200 "OK\n";
        add_header Content-Type text/plain;
    }
}
```

## Project 4: High-Availability Setup

```nginx
# Multiple backend servers
upstream ha_backend {
    least_conn;
    
    # Primary servers
    server app1.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server app2.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server app3.example.com:8080 weight=2 max_fails=3 fail_timeout=30s;
    
    # Backup server
    server backup.example.com:8080 backup;
    
    keepalive 32;
}

server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    location / {
        proxy_pass http://ha_backend;
        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Project 5: CDN Configuration

```nginx
# Cache configuration
proxy_cache_path /var/cache/nginx/cdn 
                 levels=1:2 
                 keys_zone=cdn_cache:100m 
                 max_size=10g 
                 inactive=30d 
                 use_temp_path=off;

server {
    listen 80;
    server_name cdn.example.com;
    
    location / {
        proxy_cache cdn_cache;
        proxy_cache_valid 200 30d;
        proxy_cache_valid 404 10m;
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        proxy_cache_background_update on;
        proxy_cache_lock on;
        
        # Add cache headers
        add_header X-Cache-Status $upstream_cache_status;
        add_header Cache-Control "public, max-age=31536000";
        
        # Origin server
        proxy_pass http://origin.example.com;
        proxy_set_header Host $host;
    }
    
    # Cache purge (restricted)
    location ~ /purge(/.*) {
        allow 10.0.0.0/8;
        deny all;
        proxy_cache_purge cdn_cache "$scheme$request_method$host$1";
    }
}
```

---

# Complete Nginx Cheat Sheet 📋

## Essential Commands

```bash
# Test configuration
sudo nginx -t

# Reload (graceful)
sudo nginx -s reload
sudo systemctl reload nginx

# Restart
sudo systemctl restart nginx

# Stop
sudo nginx -s stop
sudo systemctl stop nginx

# View version
nginx -v
nginx -V  # With modules

# View config
sudo nginx -T

# Check logs
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

## Common Patterns

### Static Site
```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/html;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Reverse Proxy
```nginx
server {
    listen 80;
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Load Balancer
```nginx
upstream backend {
    server srv1:8080;
    server srv2:8080;
}
server {
    location / {
        proxy_pass http://backend;
    }
}
```

---

# Troubleshooting Guide 🔧

## Common Issues

### Issue: 502 Bad Gateway
```bash
# Check backend is running
curl http://localhost:3000

# Check logs
sudo tail -f /var/log/nginx/error.log

# Verify proxy_pass URL
# Check firewall/SELinux
```

### Issue: 413 Request Entity Too Large
```nginx
# Increase upload size
client_max_body_size 50M;
```

### Issue: Connection Refused
```bash
# Check Nginx is running
sudo systemctl status nginx

# Check port binding
sudo netstat -tlnp | grep nginx

# Check firewall
sudo ufw status
```

---

# Best Practices Summary ✅

1. **Always test config** before reloading
2. **Use include** for modular configuration
3. **Enable logging** for troubleshooting
4. **Set proper timeouts** for your use case
5. **Use caching** to reduce backend load
6. **Enable HTTPS** for all production sites
7. **Implement rate limiting** to prevent abuse
8. **Monitor performance** regularly
9. **Keep Nginx updated** for security
10. **Document your configuration** for team

---

# Performance Checklist 🚀

- [ ] Worker processes = CPU cores
- [ ] Worker connections ≥ 1024
- [ ] Keepalive enabled
- [ ] Gzip compression on
- [ ] Static file caching configured
- [ ] Proxy caching (if applicable)
- [ ] Buffers tuned
- [ ] Access logs optimized
- [ ] TCP optimizations enabled
- [ ] HTTP/2 enabled (if HTTPS)

---

# Security Checklist 🔒

- [ ] HTTPS enabled with valid certificate
- [ ] HTTP to HTTPS redirect
- [ ] HSTS enabled
- [ ] Security headers configured
- [ ] Rate limiting implemented
- [ ] Hidden files blocked
- [ ] Server tokens off
- [ ] File upload limits set
- [ ] Auth for admin areas
- [ ] Logs monitored regularly

---

**Congratulations!** 🎉 You now have comprehensive knowledge of Nginx from basics to advanced topics. Practice these concepts, experiment with configurations, and build real projects. Keep learning and stay curious!

For detailed examples and exercises, refer to the individual module README files in each directory.

Happy Nginx-ing! 💪