# Module 08: SSL/HTTPS 🔒

## 📖 What You'll Learn

- SSL/TLS fundamentals
- Generating SSL certificates
- Self-signed certificates
- Let's Encrypt (free SSL)
- SSL configuration
- HTTP to HTTPS redirect
- SSL best practices
- Perfect Forward Secrecy
- HSTS and security headers

---

## 🎯 What is SSL/TLS?

**SSL (Secure Sockets Layer)** and **TLS (Transport Layer Security)** encrypt data between client and server.

### Why Use HTTPS?

✅ **Encryption** - Protect data in transit  
✅ **Authentication** - Verify server identity  
✅ **Integrity** - Prevent data tampering  
✅ **SEO** - Google ranks HTTPS sites higher  
✅ **Trust** - Users trust the padlock icon  
✅ **Required** - Many browsers warn about HTTP  

---

## 🔧 Basic SSL Configuration

### Minimal HTTPS Setup

```nginx
server {
    listen 443 ssl;
    server_name example.com;
    
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    
    root /var/www/html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 📜 Generating Certificates

### Method 1: Self-Signed Certificate (Testing)

```bash
# Create SSL directory
sudo mkdir -p /etc/nginx/ssl

# Generate self-signed certificate (valid for 365 days)
sudo openssl req -x509 -nodes -days 365 \
    -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/selfsigned.key \
    -out /etc/nginx/ssl/selfsigned.crt

# Answer the prompts:
# Country Name: US
# State: New York
# City: New York
# Organization: My Company
# Common Name: example.com
# Email: admin@example.com
```

### Method 2: Let's Encrypt (Production)

```bash
# Install Certbot
sudo apt update
sudo apt install certbot python3-certbot-nginx

# Get certificate (automatic)
sudo certbot --nginx -d example.com -d www.example.com

# Certbot will:
# 1. Verify domain ownership
# 2. Generate certificate
# 3. Configure Nginx automatically
# 4. Set up auto-renewal
```

### Method 3: Manual Let's Encrypt

```bash
# Get certificate only (manual Nginx config)
sudo certbot certonly --webroot \
    -w /var/www/html \
    -d example.com \
    -d www.example.com

# Certificates saved to:
# /etc/letsencrypt/live/example.com/fullchain.pem
# /etc/letsencrypt/live/example.com/privkey.pem
```

---

## 🔐 Complete SSL Configuration

### Production-Ready SSL Config

```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    
    # Redirect all HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name example.com www.example.com;
    
    # SSL Certificates
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # SSL Protocols (TLSv1.2 and TLSv1.3 only)
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # SSL Ciphers (strong ciphers only)
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;
    
    # SSL Session Cache
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;
    
    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    
    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    root /var/www/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 🔄 HTTP to HTTPS Redirect

### Method 1: Simple Redirect

```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;
    # SSL config...
}
```

### Method 2: Redirect All Except ACME Challenge

```nginx
server {
    listen 80;
    server_name example.com;
    
    # Allow Let's Encrypt verification
    location ^~ /.well-known/acme-challenge/ {
        default_type "text/plain";
        root /var/www/html;
    }
    
    # Redirect everything else
    location / {
        return 301 https://$server_name$request_uri;
    }
}
```

### Method 3: Force WWW and HTTPS

```nginx
# Redirect non-www HTTP to HTTPS www
server {
    listen 80;
    server_name example.com;
    return 301 https://www.example.com$request_uri;
}

# Redirect non-www HTTPS to HTTPS www
server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    return 301 https://www.example.com$request_uri;
}

# Redirect www HTTP to HTTPS www
server {
    listen 80;
    server_name www.example.com;
    return 301 https://$server_name$request_uri;
}

# Main HTTPS site
server {
    listen 443 ssl http2;
    server_name www.example.com;
    
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    # Site content...
}
```

---

## 📦 SSL Configuration Snippets

### Create Reusable SSL Config

**File: `/etc/nginx/snippets/ssl-params.conf`**

```nginx
# Modern SSL configuration
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers off;

# Session cache
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets off;

# OCSP Stapling
ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;

# Diffie-Hellman parameter
ssl_dhparam /etc/nginx/dhparam.pem;
```

**File: `/etc/nginx/snippets/security-headers.conf`**

```nginx
# HSTS
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;

# CSP (adjust as needed)
add_header Content-Security-Policy "default-src 'self' https: data: 'unsafe-inline' 'unsafe-eval';" always;
```

**Usage:**

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    include snippets/ssl-params.conf;
    include snippets/security-headers.conf;
    
    # Rest of config...
}
```

---

## 🔑 Generate Diffie-Hellman Parameters

```bash
# Generate strong DH params (takes a few minutes)
sudo openssl dhparam -out /etc/nginx/dhparam.pem 2048

# Or 4096 for extra security (takes much longer)
sudo openssl dhparam -out /etc/nginx/dhparam.pem 4096
```

---

## 🔄 Let's Encrypt Auto-Renewal

### Check Renewal

```bash
# Test renewal (dry run)
sudo certbot renew --dry-run

# Manual renewal
sudo certbot renew

# Check certificate expiry
sudo certbot certificates
```

### Auto-Renewal (Already Set Up by Certbot)

```bash
# Check systemd timer
sudo systemctl status certbot.timer

# Verify cron job
sudo cat /etc/cron.d/certbot
```

### Manual Cron Setup (if needed)

```bash
# Add to crontab
sudo crontab -e

# Add this line (runs twice daily)
0 0,12 * * * certbot renew --quiet --post-hook "systemctl reload nginx"
```

---

## 🎯 SSL Configuration Examples

### Example 1: Simple Blog with Let's Encrypt

```nginx
server {
    listen 80;
    server_name blog.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name blog.example.com;
    
    ssl_certificate /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blog.example.com/privkey.pem;
    
    include snippets/ssl-params.conf;
    include snippets/security-headers.conf;
    
    root /var/www/blog;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Example 2: Reverse Proxy with SSL

```nginx
server {
    listen 443 ssl http2;
    server_name app.example.com;
    
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    
    include snippets/ssl-params.conf;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Example 3: Multiple Subdomains

```nginx
# Main domain
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    include snippets/ssl-params.conf;
    root /var/www/main;
}

# API subdomain
server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    
    include snippets/ssl-params.conf;
    
    location / {
        proxy_pass http://localhost:3000;
    }
}

# Blog subdomain
server {
    listen 443 ssl http2;
    server_name blog.example.com;
    
    ssl_certificate /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blog.example.com/privkey.pem;
    
    include snippets/ssl-params.conf;
    root /var/www/blog;
}
```

---

## 🛡️ Security Best Practices

### 1. Use Strong Protocols

```nginx
# Only TLS 1.2 and 1.3
ssl_protocols TLSv1.2 TLSv1.3;
```

### 2. Use Strong Ciphers

```nginx
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
```

### 3. Enable HSTS

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

### 4. Disable SSL Session Tickets

```nginx
ssl_session_tickets off;
```

### 5. Enable OCSP Stapling

```nginx
ssl_stapling on;
ssl_stapling_verify on;
```

### 6. Hide Nginx Version

```nginx
server_tokens off;
```

---

## 📝 Exercises

### Exercise 1: Self-Signed Certificate

```bash
# Generate certificate
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 \
    -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/nginx.key \
    -out /etc/nginx/ssl/nginx.crt \
    -subj "/C=US/ST=State/L=City/O=Org/CN=localhost"

# Create config
sudo tee /etc/nginx/sites-available/ssl-test > /dev/null <<'EOF'
server {
    listen 443 ssl;
    server_name localhost;
    
    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;
    
    root /var/www/html;
    
    location / {
        return 200 "HTTPS is working!\n";
        add_header Content-Type text/plain;
    }
}
EOF

# Enable and test
sudo ln -s /etc/nginx/sites-available/ssl-test /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test (ignore certificate warning)
curl -k https://localhost
```

### Exercise 2: HTTP to HTTPS Redirect

```bash
sudo tee /etc/nginx/sites-available/redirect-test > /dev/null <<'EOF'
server {
    listen 80;
    server_name localhost;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;
    
    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;
    
    root /var/www/html;
    
    location / {
        return 200 "Redirected to HTTPS!\n";
        add_header Content-Type text/plain;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/redirect-test /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test redirect
curl -I http://localhost
```

### Exercise 3: SSL Snippets

```bash
# Create SSL params snippet
sudo tee /etc/nginx/snippets/ssl-test.conf > /dev/null <<'EOF'
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
EOF

# Create security headers snippet
sudo tee /etc/nginx/snippets/security-test.conf > /dev/null <<'EOF'
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
EOF

# Use in config
sudo tee /etc/nginx/sites-available/snippet-test > /dev/null <<'EOF'
server {
    listen 443 ssl;
    server_name localhost;
    
    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;
    
    include snippets/ssl-test.conf;
    include snippets/security-test.conf;
    
    location / {
        return 200 "SSL with snippets!\n";
        add_header Content-Type text/plain;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/snippet-test /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test headers
curl -k -I https://localhost
```

---

## 🔍 Testing SSL Configuration

### Online SSL Test Tools

1. **SSL Labs** - https://www.ssllabs.com/ssltest/
2. **Security Headers** - https://securityheaders.com/
3. **Mozilla Observatory** - https://observatory.mozilla.org/

### Command Line Testing

```bash
# Test SSL connection
openssl s_client -connect example.com:443 -servername example.com

# Check certificate expiry
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates

# Test specific TLS version
openssl s_client -connect example.com:443 -tls1_2
openssl s_client -connect example.com:443 -tls1_3

# Check cipher suites
nmap --script ssl-enum-ciphers -p 443 example.com
```

---

## 🔑 Key Takeaways

1. ✅ Always use HTTPS in production
2. ✅ Let's Encrypt provides free SSL certificates
3. ✅ Redirect all HTTP traffic to HTTPS
4. ✅ Use only TLS 1.2 and 1.3
5. ✅ Enable HSTS for better security
6. ✅ Use OCSP stapling for performance
7. ✅ Test SSL configuration regularly
8. ✅ Auto-renew certificates before expiry
9. ✅ Use security headers
10. ✅ Monitor certificate expiration

---

## 📚 Certificate Management Checklist

- [ ] SSL certificate obtained
- [ ] Private key secured (600 permissions)
- [ ] Certificate chain complete
- [ ] HTTPS configured in Nginx
- [ ] HTTP to HTTPS redirect working
- [ ] Auto-renewal configured
- [ ] Certificate expiry monitoring set up
- [ ] SSL Labs test passed (A+ grade)
- [ ] HSTS enabled
- [ ] Security headers configured

---

## 🚀 Next Steps

Excellent! Your site is now secure with HTTPS. Next, we'll learn about caching to improve performance.

**Continue to**: [Module 09: Caching](../09-caching/README.md)

---

**Congratulations!** 🎉 You've secured your website with SSL/HTTPS! This is essential for modern web applications.