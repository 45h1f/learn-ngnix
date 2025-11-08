# Module 10: Security 🔒

## 📖 What You'll Learn

- Rate limiting and DDoS protection
- IP-based access control
- Basic authentication
- Security headers
- Preventing common attacks
- ModSecurity WAF integration
- SSL/TLS hardening
- Best security practices

---

## 🎯 Why Security Matters

Web applications face constant threats:
- **DDoS attacks** - Overwhelming server resources
- **Brute force** - Password guessing attacks
- **SQL injection** - Database attacks
- **XSS** - Cross-site scripting
- **Clickjacking** - UI redress attacks
- **Data theft** - Unauthorized access

**Nginx provides multiple layers of security to protect your applications.**

---

## 🚦 Rate Limiting

Prevent abuse by limiting request rates.

### Basic Rate Limiting

```nginx
http {
    # Define rate limit zone
    # 10MB = ~160,000 IP addresses
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    
    server {
        listen 80;
        server_name example.com;
        
        location / {
            # Apply rate limit
            limit_req zone=general burst=20 nodelay;
            proxy_pass http://backend;
        }
    }
}
```

**Parameters explained:**
- `$binary_remote_addr` - Client IP (binary format, saves memory)
- `zone=general:10m` - Zone name and memory size
- `rate=10r/s` - 10 requests per second
- `burst=20` - Allow burst of 20 requests
- `nodelay` - Don't delay excess requests, reject immediately

### Multiple Rate Limit Zones

```nginx
http {
    # General traffic - 10 req/sec
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    
    # API endpoints - 5 req/sec
    limit_req_zone $binary_remote_addr zone=api:10m rate=5r/s;
    
    # Login attempts - 1 req/min
    limit_req_zone $binary_remote_addr zone=login:10m rate=1r/m;
    
    # Downloads - 1 req/sec
    limit_req_zone $binary_remote_addr zone=downloads:10m rate=1r/s;
    
    server {
        listen 80;
        server_name example.com;
        
        # General pages
        location / {
            limit_req zone=general burst=20 nodelay;
            proxy_pass http://backend;
        }
        
        # API - stricter limit
        location /api/ {
            limit_req zone=api burst=10 nodelay;
            proxy_pass http://backend;
        }
        
        # Login - very strict
        location /login {
            limit_req zone=login burst=5;
            proxy_pass http://backend;
        }
        
        # Downloads - one at a time
        location /downloads/ {
            limit_req zone=downloads burst=1;
            root /var/www/files;
        }
    }
}
```

### Custom Rate Limiting

```nginx
# Rate limit by session ID instead of IP
limit_req_zone $cookie_sessionid zone=session_limit:10m rate=10r/s;

# Rate limit by API key
limit_req_zone $http_x_api_key zone=api_key_limit:10m rate=100r/s;

# Rate limit by combination
limit_req_zone $binary_remote_addr$request_uri zone=per_uri:10m rate=5r/s;

server {
    location /api/ {
        limit_req zone=api_key_limit burst=200;
        proxy_pass http://backend;
    }
}
```

### Rate Limit Status Codes

```nginx
location / {
    limit_req zone=general burst=20 nodelay;
    limit_req_status 429;  # Return 429 Too Many Requests
    proxy_pass http://backend;
}
```

### Whitelisting IPs from Rate Limits

```nginx
geo $limit {
    default 1;
    10.0.0.0/8 0;      # Internal network
    192.168.1.0/24 0;  # Office network
}

map $limit $limit_key {
    0 "";
    1 $binary_remote_addr;
}

limit_req_zone $limit_key zone=smart_limit:10m rate=10r/s;

server {
    location / {
        limit_req zone=smart_limit burst=20;
        proxy_pass http://backend;
    }
}
```

---

## 🔌 Connection Limiting

Limit concurrent connections per IP.

### Basic Connection Limit

```nginx
http {
    # Limit concurrent connections
    limit_conn_zone $binary_remote_addr zone=addr:10m;
    
    server {
        # Max 10 concurrent connections per IP
        limit_conn addr 10;
        
        location /downloads/ {
            # Only 1 download at a time per IP
            limit_conn addr 1;
            
            # Limit bandwidth to 500 KB/s
            limit_rate 500k;
            
            root /var/www/files;
        }
    }
}
```

### Combined Limits

```nginx
http {
    limit_conn_zone $binary_remote_addr zone=perip:10m;
    limit_conn_zone $server_name zone=perserver:10m;
    
    server {
        # Max 10 connections per IP
        limit_conn perip 10;
        
        # Max 1000 connections to this server
        limit_conn perserver 1000;
        
        location / {
            proxy_pass http://backend;
        }
    }
}
```

### Bandwidth Limiting

```nginx
location /videos/ {
    # After 10MB, limit to 1MB/s
    limit_rate_after 10m;
    limit_rate 1m;
    
    root /var/www/media;
}
```

---

## 🚫 IP-Based Access Control

Allow or deny access based on IP addresses.

### Basic IP Whitelisting

```nginx
server {
    location /admin/ {
        # Allow specific IPs
        allow 192.168.1.0/24;
        allow 10.0.0.1;
        deny all;
        
        proxy_pass http://backend;
    }
}
```

### IP Blacklisting

```nginx
server {
    # Block specific IPs
    deny 123.45.67.89;
    deny 98.76.54.0/24;
    allow all;
    
    location / {
        proxy_pass http://backend;
    }
}
```

### Geographic Blocking with GeoIP

```nginx
# Install: apt install libnginx-mod-http-geoip
http {
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    
    map $geoip_country_code $allowed_country {
        default no;
        US yes;
        CA yes;
        GB yes;
        DE yes;
    }
    
    server {
        if ($allowed_country = no) {
            return 403;
        }
        
        location / {
            proxy_pass http://backend;
        }
    }
}
```

### Dynamic IP Blocking

```nginx
# Block IPs from file
geo $blocked_ip {
    default 0;
    include /etc/nginx/blocked_ips.conf;
}

server {
    if ($blocked_ip) {
        return 403;
    }
    
    location / {
        proxy_pass http://backend;
    }
}

# File: /etc/nginx/blocked_ips.conf
# 123.45.67.89 1;
# 98.76.54.0/24 1;
```

---

## 🔐 Authentication

Protect resources with authentication.

### Basic Authentication

```nginx
# Create password file
# sudo htpasswd -c /etc/nginx/.htpasswd admin
# sudo htpasswd /etc/nginx/.htpasswd user2

server {
    location /admin/ {
        auth_basic "Restricted Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        proxy_pass http://backend;
    }
}
```

### Combining Authentication and IP Restrictions

```nginx
location /admin/ {
    # Satisfy either condition (OR logic)
    satisfy any;
    
    # Allow from office
    allow 192.168.1.0/24;
    deny all;
    
    # Or provide password
    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    proxy_pass http://backend;
}

# Satisfy all conditions (AND logic)
location /secure/ {
    satisfy all;
    
    # Must be from allowed IP
    allow 10.0.0.0/8;
    deny all;
    
    # AND provide password
    auth_basic "Secure Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

### Request-Based Authentication

```nginx
# Auth for specific user agents
map $http_user_agent $auth_required {
    default "Restricted";
    ~*bot off;
}

location / {
    auth_basic $auth_required;
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

---

## 🛡️ Security Headers

Essential HTTP security headers.

### Complete Security Headers

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    # HSTS (HTTP Strict Transport Security)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    
    # Prevent clickjacking
    add_header X-Frame-Options "SAMEORIGIN" always;
    
    # Prevent MIME type sniffing
    add_header X-Content-Type-Options "nosniff" always;
    
    # XSS Protection
    add_header X-XSS-Protection "1; mode=block" always;
    
    # Referrer Policy
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    
    # Content Security Policy
    add_header Content-Security-Policy "default-src 'self' https:; script-src 'self' 'unsafe-inline' 'unsafe-eval' https:; style-src 'self' 'unsafe-inline' https:; img-src 'self' data: https:; font-src 'self' data: https:; connect-src 'self' https:; frame-ancestors 'self';" always;
    
    # Permissions Policy
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    
    # Remove server identification
    server_tokens off;
    more_clear_headers Server;  # Requires headers-more module
    
    location / {
        proxy_pass http://backend;
    }
}
```

### Security Headers Snippet

```nginx
# /etc/nginx/snippets/security-headers.conf

# HSTS
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Clickjacking protection
add_header X-Frame-Options "SAMEORIGIN" always;

# MIME sniffing protection
add_header X-Content-Type-Options "nosniff" always;

# XSS protection
add_header X-XSS-Protection "1; mode=block" always;

# Referrer policy
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# CSP (customize as needed)
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" always;

# Usage in server block:
# include snippets/security-headers.conf;
```

---

## 🚨 Preventing Common Attacks

### Block SQL Injection Attempts

```nginx
# Block suspicious query strings
if ($args ~* "union.*select|insert.*into|delete.*from|drop.*table") {
    return 403;
}

# Block script injections
if ($query_string ~* "(<|%3C).*script.*(>|%3E)") {
    return 403;
}
```

### Prevent Path Traversal

```nginx
# Block directory traversal attempts
location ~ \.\. {
    deny all;
}

# Block access to hidden files
location ~ /\. {
    deny all;
    access_log off;
    log_not_found off;
}
```

### Block Bad User Agents

```nginx
# Block bad bots and scrapers
map $http_user_agent $bad_bot {
    default 0;
    ~*malicious 1;
    ~*bot 1;
    ~*scrapy 1;
    ~*python-requests 1;
    ~*curl 1;
    ~*wget 1;
}

server {
    if ($bad_bot) {
        return 403;
    }
}
```

### Prevent Hotlinking

```nginx
# Prevent image hotlinking
location ~* \.(gif|jpg|jpeg|png|bmp)$ {
    valid_referers none blocked example.com *.example.com;
    
    if ($invalid_referer) {
        return 403;
        # Or serve placeholder image:
        # rewrite ^(.*)$ /hotlink.jpg break;
    }
}
```

### Block Specific Request Methods

```nginx
# Only allow GET, POST, HEAD
if ($request_method !~ ^(GET|POST|HEAD)$ ) {
    return 405;
}
```

### Limit Request Body Size

```nginx
server {
    # Limit upload size to 10MB
    client_max_body_size 10m;
    
    location /upload/ {
        # Allow larger uploads here
        client_max_body_size 100m;
    }
}
```

---

## 🔥 ModSecurity WAF Integration

Web Application Firewall for advanced protection.

### Install ModSecurity

```bash
# Ubuntu/Debian
sudo apt install libnginx-mod-http-modsecurity

# Enable module
sudo ln -s /usr/share/modsecurity-crs /etc/nginx/modsecurity-crs
```

### Basic ModSecurity Config

```nginx
# /etc/nginx/modsec/main.conf
SecRuleEngine On
SecRequestBodyAccess On
SecResponseBodyAccess Off
SecResponseBodyMimeType text/plain text/html text/xml
SecDataDir /var/cache/modsecurity

# Include OWASP Core Rule Set
Include /etc/nginx/modsecurity-crs/crs-setup.conf
Include /etc/nginx/modsecurity-crs/rules/*.conf
```

```nginx
# Nginx config
server {
    listen 80;
    server_name example.com;
    
    # Enable ModSecurity
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/main.conf;
    
    location / {
        proxy_pass http://backend;
    }
}
```

---

## 📊 Security Monitoring

### Custom Security Log

```nginx
# Define custom log format for security events
log_format security '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'blocked=$limit_req_status';

server {
    # Log security events separately
    access_log /var/log/nginx/security.log security;
    
    location / {
        limit_req zone=general burst=20 nodelay;
        proxy_pass http://backend;
    }
}
```

### Log Failed Authentication

```nginx
server {
    location /admin/ {
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        # Log authentication failures
        error_log /var/log/nginx/auth_errors.log;
        
        proxy_pass http://backend;
    }
}
```

---

## 🎯 Complete Security Example

```nginx
# /etc/nginx/sites-available/secure-site.com

# Rate limiting zones
limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=api:10m rate=5r/s;
limit_req_zone $binary_remote_addr zone=login:10m rate=1r/m;

# Connection limiting
limit_conn_zone $binary_remote_addr zone=perip:10m;

# Block bad bots
map $http_user_agent $bad_bot {
    default 0;
    ~*malicious 1;
    ~*scrapy 1;
}

# HTTP - Redirect to HTTPS
server {
    listen 80;
    server_name secure-site.com www.secure-site.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name secure-site.com www.secure-site.com;
    
    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/secure-site.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/secure-site.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    # Security Headers
    include snippets/security-headers.conf;
    server_tokens off;
    
    # Connection limits
    limit_conn perip 10;
    
    # Upload limit
    client_max_body_size 10m;
    
    # Block bad bots
    if ($bad_bot) {
        return 403;
    }
    
    # Block suspicious requests
    if ($args ~* "union.*select|insert.*into") {
        return 403;
    }
    
    # Logging
    access_log /var/log/nginx/secure-site.access.log;
    error_log /var/log/nginx/secure-site.error.log;
    
    # Hidden files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
    
    # Admin area
    location /admin/ {
        # Rate limit
        limit_req zone=login burst=5;
        
        # IP restriction
        allow 192.168.1.0/24;
        deny all;
        
        # Authentication
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        proxy_pass http://backend;
    }
    
    # API endpoints
    location /api/ {
        # Rate limit
        limit_req zone=api burst=10 nodelay;
        
        # CORS (if needed)
        add_header Access-Control-Allow-Origin "https://trusted-site.com" always;
        
        proxy_pass http://backend;
    }
    
    # Static files
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        # Prevent hotlinking
        valid_referers none blocked secure-site.com *.secure-site.com;
        if ($invalid_referer) {
            return 403;
        }
        
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Main content
    location / {
        # Rate limit
        limit_req zone=general burst=20 nodelay;
        
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 📝 Exercises

### Exercise 1: Implement Rate Limiting

```nginx
# Task: Set up rate limiting for your site

limit_req_zone $binary_remote_addr zone=mysite:10m rate=10r/s;

server {
    listen 80;
    server_name mysite.local;
    
    location / {
        limit_req zone=mysite burst=20 nodelay;
        limit_req_status 429;
        return 200 "Rate limit test\n";
        add_header Content-Type text/plain;
    }
}

# Test with:
# for i in {1..30}; do curl http://mysite.local; done
```

### Exercise 2: Basic Authentication

```bash
# Create password file
sudo apt install apache2-utils
sudo htpasswd -c /etc/nginx/.htpasswd admin

# Configure Nginx
cat <<'EOF' | sudo tee /etc/nginx/sites-available/auth-test
server {
    listen 80;
    server_name auth.local;
    
    location / {
        auth_basic "Protected Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        return 200 "Authenticated!\n";
        add_header Content-Type text/plain;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/auth-test /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

# Test:
# curl http://auth.local  # 401 Unauthorized
# curl -u admin:password http://auth.local  # 200 OK
```

### Exercise 3: Security Headers

```nginx
server {
    listen 443 ssl;
    server_name secure.local;
    
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    
    # Add all security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    location / {
        return 200 "Secure!\n";
        add_header Content-Type text/plain;
    }
}

# Test headers:
# curl -I https://secure.local
```

---

## 🔑 Key Takeaways

1. ✅ Rate limiting prevents abuse and DDoS
2. ✅ IP restrictions add another security layer
3. ✅ Basic auth protects sensitive areas
4. ✅ Security headers prevent common attacks
5. ✅ HTTPS is mandatory for production
6. ✅ Hide server information
7. ✅ Limit request body sizes
8. ✅ Block malicious user agents
9. ✅ Monitor security logs regularly
10. ✅ Use WAF for advanced protection

---

## 🎯 Security Checklist

- [ ] HTTPS enabled with strong ciphers
- [ ] Rate limiting configured
- [ ] Connection limits set
- [ ] Security headers added
- [ ] Server tokens hidden
- [ ] IP restrictions for admin areas
- [ ] Authentication configured
- [ ] Request body size limited
- [ ] Hidden files blocked
- [ ] Bad bots blocked
- [ ] Hotlinking prevented
- [ ] Security logging enabled
- [ ] Regular security audits
- [ ] Nginx kept updated
- [ ] Fail2ban integrated (optional)

---

## 🚀 Next Steps

Excellent! You now know how to secure your Nginx server. Next, we'll optimize for performance.

**Continue to**: [Module 11: Performance Tuning](../11-performance-tuning/README.md)

---

**Congratulations!** 🎉 You've learned essential Nginx security! Your applications are now protected against common threats.