# Modules 12-14: Logging, Advanced Topics & Real-World Projects 📚

This consolidated README covers the final three modules of the Nginx course.

---

# Module 12: Logging & Monitoring 📊

## 📖 What You'll Learn

- Access and error logs
- Custom log formats
- Conditional logging
- Log rotation
- Real-time log analysis
- Performance monitoring
- Status monitoring
- Log aggregation

---

## 📝 Access Logs

### Basic Access Log

```nginx
http {
    # Default log format
    log_format combined '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '"$http_referer" "$http_user_agent"';
    
    # Enable access log
    access_log /var/log/nginx/access.log combined;
    
    server {
        listen 80;
        server_name example.com;
        
        # Server-specific log
        access_log /var/log/nginx/example.access.log;
    }
}
```

### Custom Log Formats

```nginx
http {
    # Detailed format with timing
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
        '"upstream_response_time": "$upstream_response_time",'
        '"http_referer": "$http_referer",'
        '"http_user_agent": "$http_user_agent"'
    '}';
    
    # Minimal format
    log_format minimal '$remote_addr [$time_local] $status $request_time';
    
    # Use custom format
    access_log /var/log/nginx/detailed.log detailed;
}
```

### Conditional Logging

```nginx
# Don't log health checks
map $request_uri $loggable {
    default 1;
    /health 0;
    /ping 0;
    /status 0;
}

server {
    access_log /var/log/nginx/access.log combined if=$loggable;
}

# Don't log successful requests
map $status $loggable {
    ~^[23] 0;  # Don't log 2xx and 3xx
    default 1;
}

# Don't log static files
location ~* \.(jpg|png|css|js)$ {
    access_log off;
}
```

### Buffered Logging

```nginx
# Buffer logs for performance
access_log /var/log/nginx/access.log combined buffer=32k flush=5s;
```

---

## ⚠️ Error Logs

```nginx
# Global error log
error_log /var/log/nginx/error.log warn;

http {
    # HTTP context error log
    error_log /var/log/nginx/http-error.log error;
    
    server {
        # Server-specific error log
        error_log /var/log/nginx/example-error.log;
        
        location /debug/ {
            # Debug logging for specific location
            error_log /var/log/nginx/debug.log debug;
        }
    }
}
```

**Error Log Levels:**
- `debug` - Debugging information
- `info` - Informational messages
- `notice` - Notable events
- `warn` - Warning messages
- `error` - Error messages (default)
- `crit` - Critical issues
- `alert` - Immediate action required
- `emerg` - System unusable

---

## 🔄 Log Rotation

### Using logrotate

```bash
# /etc/logrotate.d/nginx

/var/log/nginx/*.log {
    daily                    # Rotate daily
    rotate 14                # Keep 14 days
    missingok                # Don't error if log missing
    compress                 # Compress old logs
    delaycompress            # Compress after one rotation
    notifempty               # Don't rotate empty logs
    create 0640 nginx adm    # New log permissions
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 $(cat /var/run/nginx.pid)
    endscript
}
```

### Manual Rotation

```bash
# Rotate logs manually
mv /var/log/nginx/access.log /var/log/nginx/access.log.1
kill -USR1 $(cat /var/run/nginx.pid)
```

---

## 📊 Real-Time Log Analysis

### Monitoring Access Logs

```bash
# Watch access log in real-time
tail -f /var/log/nginx/access.log

# Count requests per status code
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Top 10 IP addresses
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# Top 10 URLs
awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# Requests per minute
awk '{print $4}' /var/log/nginx/access.log | cut -d: -f1-2 | sort | uniq -c

# Average response time
awk '{print $NF}' /var/log/nginx/access.log | awk '{sum+=$1; count++} END {print sum/count}'

# 404 errors
grep ' 404 ' /var/log/nginx/access.log

# 5xx errors
grep ' 50[0-9] ' /var/log/nginx/access.log

# Slow requests (>1s)
awk '$NF > 1.0' /var/log/nginx/access.log

# Traffic by hour
awk '{print $4}' /var/log/nginx/access.log | cut -d: -f2 | sort | uniq -c
```

---

## 🔍 Status Module

```nginx
# Enable stub_status module
server {
    listen 8080;
    server_name localhost;
    
    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```

**Access:**
```bash
curl http://localhost:8080/nginx_status
```

**Output:**
```
Active connections: 291
server accepts handled requests
 16630948 16630948 31070465
Reading: 6 Writing: 179 Waiting: 106
```

---

# Module 13: Advanced Topics 🎓

## 🔄 Rewrite Rules

### Basic Rewrites

```nginx
# Redirect /old to /new
rewrite ^/old$ /new permanent;

# Rewrite with capture groups
rewrite ^/user/(\w+)$ /profile.php?user=$1 last;

# Multiple rewrites
rewrite ^/product/(\d+)$ /products.php?id=$1 last;
rewrite ^/category/(\w+)$ /categories.php?name=$1 last;
```

**Flags:**
- `last` - Stop processing, search new location
- `break` - Stop processing
- `redirect` - Return 302 temporary redirect
- `permanent` - Return 301 permanent redirect

### Complex Rewrites

```nginx
server {
    # Remove www
    if ($host ~* ^www\.(.+)$) {
        return 301 https://$1$request_uri;
    }
    
    # Force HTTPS
    if ($scheme = http) {
        return 301 https://$server_name$request_uri;
    }
    
    # Clean URLs
    location / {
        rewrite ^/blog/([0-9]+)/([a-z0-9-]+)$ /blog.php?id=$1&slug=$2 last;
    }
}
```

---

## 🗺️ Maps

### Basic Map

```nginx
map $http_user_agent $device_type {
    default desktop;
    ~*mobile mobile;
    ~*tablet tablet;
}

server {
    location / {
        # Use $device_type variable
        add_header X-Device-Type $device_type;
    }
}
```

### Advanced Maps

```nginx
# Map status to cache time
map $status $cache_time {
    200 1h;
    301 1d;
    404 1m;
    default 0;
}

# Map URI to backend
map $request_uri $backend {
    default backend1;
    ~^/api/ backend2;
    ~^/admin/ backend3;
}

# Map country to language
map $geoip_country_code $lang {
    default en;
    US en;
    GB en;
    FR fr;
    DE de;
    ES es;
}
```

---

## 🌍 Variables

### Built-in Variables

```nginx
$remote_addr           # Client IP
$remote_port           # Client port
$server_addr           # Server IP
$server_port           # Server port
$host                  # Host header
$uri                   # Current URI
$request_uri           # Original URI with arguments
$args                  # Query string
$request_method        # HTTP method
$scheme                # http or https
$status                # Response status
$body_bytes_sent       # Response size
$request_time          # Request processing time
$upstream_addr         # Upstream server address
$upstream_status       # Upstream response status
$upstream_response_time # Upstream response time
```

### Custom Variables

```nginx
set $my_var "value";
set $custom_header $http_x_custom;
set $full_path $document_root$uri;
```

---

## 🌐 Stream Module (TCP/UDP)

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
        proxy_connect_timeout 1s;
    }
    
    # SSH proxy
    server {
        listen 2222;
        proxy_pass ssh.example.com:22;
    }
    
    # DNS load balancing
    upstream dns_servers {
        server 8.8.8.8:53;
        server 8.8.4.4:53;
    }
    
    server {
        listen 53 udp;
        proxy_pass dns_servers;
    }
}
```

---

# Module 14: Real-World Projects 🚀

## Project 1: WordPress Production Site

```nginx
# WordPress with FastCGI cache
fastcgi_cache_path /var/cache/nginx/wordpress levels=1:2 
                   keys_zone=wordpress:100m max_size=1g inactive=60m;

map $request_uri $skip_cache {
    default 0;
    ~*/wp-admin/ 1;
    ~*/wp-json/ 1;
}

map $http_cookie $skip_cache {
    default 0;
    ~*wordpress_logged_in 1;
}

server {
    listen 443 ssl http2;
    server_name wordpress.example.com;
    root /var/www/wordpress;
    index index.php;
    
    ssl_certificate /etc/letsencrypt/live/wordpress.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/wordpress.example.com/privkey.pem;
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        
        fastcgi_cache wordpress;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $skip_cache;
        fastcgi_no_cache $skip_cache;
        
        add_header X-Cache-Status $upstream_cache_status;
    }
    
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    location ~ /\.ht {
        deny all;
    }
}
```

---

## Project 2: Node.js Application with PM2

```nginx
upstream nodejs_app {
    least_conn;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
    keepalive 32;
}

server {
    listen 443 ssl http2;
    server_name app.example.com;
    
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    
    # Rate limiting
    limit_req zone=app_limit burst=20 nodelay;
    
    # Static files
    location /static/ {
        alias /var/www/app/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # API
    location /api/ {
        proxy_pass http://nodejs_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # WebSocket
    location /socket.io/ {
        proxy_pass http://nodejs_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

---

## Project 3: Microservices Gateway

```nginx
# Service upstreams
upstream user_service {
    server user-svc-1:3001;
    server user-svc-2:3001;
}

upstream order_service {
    server order-svc-1:3002;
    server order-svc-2:3002;
}

upstream payment_service {
    ip_hash;
    server payment-svc-1:3003;
    server payment-svc-2:3003;
}

# Rate limiting
limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;

server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    ssl_certificate /etc/ssl/certs/api.crt;
    ssl_certificate_key /etc/ssl/private/api.key;
    
    # CORS
    add_header Access-Control-Allow-Origin * always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    
    if ($request_method = OPTIONS) {
        return 204;
    }
    
    # Apply rate limit
    limit_req zone=api burst=200 nodelay;
    
    # Health check
    location /health {
        access_log off;
        return 200 "OK\n";
        add_header Content-Type text/plain;
    }
    
    # Users
    location /api/users {
        proxy_pass http://user_service;
        include proxy_params;
    }
    
    # Orders
    location /api/orders {
        proxy_pass http://order_service;
        include proxy_params;
    }
    
    # Payments
    location /api/payments {
        proxy_pass http://payment_service;
        include proxy_params;
        
        # Longer timeout for payments
        proxy_read_timeout 120s;
    }
}
```

---

## Project 4: High Availability Setup

```nginx
upstream primary_cluster {
    least_conn;
    server primary-1.dc1.example.com:8080 weight=3;
    server primary-2.dc1.example.com:8080 weight=3;
    server primary-3.dc1.example.com:8080 weight=2;
    keepalive 64;
}

upstream backup_cluster {
    server backup-1.dc2.example.com:8080;
    server backup-2.dc2.example.com:8080;
}

proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=ha_cache:10m max_size=1g;

server {
    listen 443 ssl http2;
    server_name production.example.com;
    
    ssl_certificate /etc/letsencrypt/live/production.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/production.example.com/privkey.pem;
    
    location / {
        proxy_pass http://primary_cluster;
        proxy_next_upstream error timeout http_502 http_503 http_504;
        
        # Cache for resilience
        proxy_cache ha_cache;
        proxy_cache_valid 200 5m;
        proxy_cache_use_stale error timeout updating;
        proxy_cache_background_update on;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        
        add_header X-Cache-Status $upstream_cache_status;
        add_header X-Upstream-Server $upstream_addr;
    }
    
    # Fallback
    error_page 502 503 504 @fallback;
    
    location @fallback {
        proxy_pass http://backup_cluster;
    }
}
```

---

## 🎓 Complete Example: Production Multi-Service Platform

```nginx
# /etc/nginx/nginx.conf - Complete production setup

user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    include mime.types;
    default_type application/octet-stream;
    
    # Logging
    log_format main '$remote_addr - [$time_local] "$request" '
                    '$status $body_bytes_sent rt=$request_time '
                    'uct=$upstream_connect_time urt=$upstream_response_time';
    
    access_log /var/log/nginx/access.log main buffer=32k flush=5s;
    error_log /var/log/nginx/error.log warn;
    
    # Performance
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    
    # Gzip
    gzip on;
    gzip_vary on;
    gzip_comp_level 6;
    gzip_types text/plain text/css application/json application/javascript;
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=api:10m rate=50r/s;
    
    # Caching
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=main_cache:10m;
    
    # Upstreams
    upstream web_app {
        least_conn;
        server web1:8080;
        server web2:8080;
        keepalive 32;
    }
    
    upstream api_servers {
        server api1:3000;
        server api2:3000;
        keepalive 32;
    }
    
    # Main site
    server {
        listen 443 ssl http2;
        server_name example.com;
        
        ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
        
        # Security
        include snippets/security-headers.conf;
        limit_req zone=general burst=20;
        
        # Static files
        location /static/ {
            alias /var/www/static/;
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
        
        # API
        location /api/ {
            limit_req zone=api burst=100;
            proxy_pass http://api_servers;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            include proxy_params;
        }
        
        # Main app
        location / {
            proxy_pass http://web_app;
            proxy_cache main_cache;
            proxy_cache_valid 200 10m;
            include proxy_params;
        }
    }
}
```

---

## 🔑 Key Takeaways

**Logging:**
- Use custom log formats for better insights
- Implement conditional logging to reduce noise
- Rotate logs regularly
- Monitor logs in real-time
- Analyze logs for patterns and issues

**Advanced Topics:**
- Rewrites for URL manipulation
- Maps for complex conditionals
- Variables for dynamic configuration
- Stream module for TCP/UDP proxying
- GeoIP for location-based routing

**Real-World:**
- WordPress needs FastCGI caching
- Node.js apps benefit from keepalive
- Microservices need proper routing
- High availability requires failover
- Production needs monitoring and logging

---

## 📚 Additional Resources

- [Nginx Documentation](http://nginx.org/en/docs/)
- [Nginx Admin Guide](https://docs.nginx.com/nginx/admin-guide/)
- [Nginx Blog](https://www.nginx.com/blog/)

---

**Congratulations!** 🎉 You've completed all 14 modules of the Nginx course! You now have expert-level knowledge to build, deploy, and manage production Nginx servers.

**Next**: Complete the [Final Study Guide](../FINAL_STUDY_GUIDE.md) for your certification!