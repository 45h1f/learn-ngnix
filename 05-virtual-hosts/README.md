# Module 05: Virtual Hosts (Server Blocks) 🌐

## 📖 What You'll Learn

- Understanding Virtual Hosts (Server Blocks)
- Name-based virtual hosts
- IP-based virtual hosts
- Port-based virtual hosts
- Hosting multiple websites on one server
- Default server configuration
- Wildcard and regex server names
- Best practices for organizing virtual hosts

---

## 🎯 What are Virtual Hosts?

**Virtual Hosts** (called **Server Blocks** in Nginx) allow you to host multiple websites/domains on a single server.

### Why Use Virtual Hosts?

✅ Host multiple domains on one server  
✅ Save costs (one server for many sites)  
✅ Organize websites separately  
✅ Different configurations per site  
✅ Easy to manage and maintain  

### Example Scenario:

```
One Server (192.168.1.100)
├── site1.com       → /var/www/site1
├── site2.com       → /var/www/site2
├── blog.site1.com  → /var/www/blog
└── api.site1.com   → /var/www/api
```

---

## 🏗️ Types of Virtual Hosts

### 1. Name-Based Virtual Hosts (Most Common)

Multiple domains sharing the same IP address, distinguished by hostname.

```nginx
# site1.com
server {
    listen 80;
    server_name site1.com www.site1.com;
    root /var/www/site1;
}

# site2.com
server {
    listen 80;
    server_name site2.com www.site2.com;
    root /var/www/site2;
}
```

**How it works:**
1. Client requests `http://site1.com`
2. Browser sends `Host: site1.com` header
3. Nginx matches `server_name site1.com`
4. Serves content from `/var/www/site1`

### 2. IP-Based Virtual Hosts

Different websites on different IP addresses.

```nginx
# Site 1 on IP 192.168.1.100
server {
    listen 192.168.1.100:80;
    server_name site1.com;
    root /var/www/site1;
}

# Site 2 on IP 192.168.1.101
server {
    listen 192.168.1.101:80;
    server_name site2.com;
    root /var/www/site2;
}
```

### 3. Port-Based Virtual Hosts

Different websites on different ports.

```nginx
# Site 1 on port 80
server {
    listen 80;
    server_name site1.com;
    root /var/www/site1;
}

# Site 2 on port 8080
server {
    listen 8080;
    server_name site2.com;
    root /var/www/site2;
}
```

---

## 📝 Basic Virtual Host Configuration

### Step-by-Step: Creating a Virtual Host

**1. Create directory structure:**

```bash
sudo mkdir -p /var/www/example.com/public_html
sudo mkdir -p /var/www/example.com/logs
```

**2. Create a simple index file:**

```bash
sudo tee /var/www/example.com/public_html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Welcome to example.com</title>
</head>
<body>
    <h1>Success! example.com is working!</h1>
</body>
</html>
EOF
```

**3. Set proper permissions:**

```bash
sudo chown -R www-data:www-data /var/www/example.com
sudo chmod -R 755 /var/www/example.com
```

**4. Create Nginx configuration:**

```bash
sudo nano /etc/nginx/sites-available/example.com
```

```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name example.com www.example.com;
    
    root /var/www/example.com/public_html;
    index index.html index.htm;
    
    access_log /var/www/example.com/logs/access.log;
    error_log /var/www/example.com/logs/error.log;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**5. Enable the site:**

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

**6. Test and reload:**

```bash
sudo nginx -t
sudo systemctl reload nginx
```

**7. Test in browser:**

```bash
# Add to /etc/hosts for testing
echo "127.0.0.1 example.com" | sudo tee -a /etc/hosts

# Test
curl http://example.com
```

---

## 🌟 Server Name Directive

The `server_name` directive tells Nginx which server block to use.

### Exact Match

```nginx
server {
    listen 80;
    server_name example.com;
}
```

### Multiple Domains

```nginx
server {
    listen 80;
    server_name example.com www.example.com example.net;
}
```

### Wildcard at Start

```nginx
server {
    listen 80;
    # Matches: blog.example.com, shop.example.com, etc.
    server_name *.example.com;
}
```

### Wildcard at End

```nginx
server {
    listen 80;
    # Matches: example.com, example.net, example.org
    server_name example.*;
}
```

### Regular Expression

```nginx
server {
    listen 80;
    # Matches: www1.example.com, www2.example.com, etc.
    server_name ~^www\d+\.example\.com$;
}
```

### Capture Groups in Regex

```nginx
server {
    listen 80;
    server_name ~^(www\.)?(?<domain>.+)$;
    
    location / {
        return 200 "Domain: $domain\n";
        add_header Content-Type text/plain;
    }
}
```

### Catch-All (Default Server)

```nginx
server {
    listen 80 default_server;
    server_name _;
    
    # Return 444 (close connection)
    return 444;
}
```

---

## 🎯 Server Name Matching Priority

Nginx matches server names in this order:

1. **Exact match**
   ```nginx
   server_name example.com;
   ```

2. **Wildcard at start**
   ```nginx
   server_name *.example.com;
   ```

3. **Wildcard at end**
   ```nginx
   server_name example.*;
   ```

4. **Regular expressions (first match)**
   ```nginx
   server_name ~^www\.example\.com$;
   ```

5. **Default server**
   ```nginx
   listen 80 default_server;
   ```

### Example:

```nginx
# Priority 1: Exact match
server {
    listen 80;
    server_name example.com;
    return 200 "Exact match\n";
}

# Priority 2: Wildcard at start
server {
    listen 80;
    server_name *.example.com;
    return 200 "Wildcard start\n";
}

# Priority 3: Wildcard at end
server {
    listen 80;
    server_name example.*;
    return 200 "Wildcard end\n";
}

# Priority 4: Regex
server {
    listen 80;
    server_name ~^.+\.example\.com$;
    return 200 "Regex match\n";
}

# Priority 5: Default
server {
    listen 80 default_server;
    server_name _;
    return 200 "Default server\n";
}
```

---

## 🔧 Default Server Configuration

The **default server** handles requests that don't match any server_name.

### Define Default Server

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    server_name _;
    
    # Option 1: Close connection
    return 444;
}
```

### Or redirect to main site:

```nginx
server {
    listen 80 default_server;
    server_name _;
    
    # Option 2: Redirect to main site
    return 301 https://mainsite.com$request_uri;
}
```

### Or show maintenance page:

```nginx
server {
    listen 80 default_server;
    server_name _;
    
    root /var/www/default;
    
    location / {
        return 503;
    }
    
    error_page 503 /maintenance.html;
    location = /maintenance.html {
        internal;
    }
}
```

---

## 🌐 Multiple Sites Example

### Site Structure:

```bash
/var/www/
├── site1.com/
│   ├── public_html/
│   │   └── index.html
│   └── logs/
├── site2.com/
│   ├── public_html/
│   │   └── index.html
│   └── logs/
└── blog.site1.com/
    ├── public_html/
    │   └── index.html
    └── logs/
```

### Configuration Files:

**File: `/etc/nginx/sites-available/site1.com`**

```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name site1.com www.site1.com;
    
    root /var/www/site1.com/public_html;
    index index.html index.htm;
    
    access_log /var/www/site1.com/logs/access.log;
    error_log /var/www/site1.com/logs/error.log;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    # Cache static files
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

**File: `/etc/nginx/sites-available/site2.com`**

```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name site2.com www.site2.com;
    
    root /var/www/site2.com/public_html;
    index index.html index.htm;
    
    access_log /var/www/site2.com/logs/access.log;
    error_log /var/www/site2.com/logs/error.log;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**File: `/etc/nginx/sites-available/blog.site1.com`**

```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name blog.site1.com;
    
    root /var/www/blog.site1.com/public_html;
    index index.html index.htm;
    
    access_log /var/www/blog.site1.com/logs/access.log;
    error_log /var/www/blog.site1.com/logs/error.log;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Enable all sites:**

```bash
sudo ln -s /etc/nginx/sites-available/site1.com /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/site2.com /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/blog.site1.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## 🔄 Redirects Between Domains

### WWW to Non-WWW

```nginx
# Redirect www to non-www
server {
    listen 80;
    server_name www.example.com;
    return 301 http://example.com$request_uri;
}

# Main site
server {
    listen 80;
    server_name example.com;
    root /var/www/example.com;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Non-WWW to WWW

```nginx
# Redirect non-www to www
server {
    listen 80;
    server_name example.com;
    return 301 http://www.example.com$request_uri;
}

# Main site
server {
    listen 80;
    server_name www.example.com;
    root /var/www/example.com;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Old Domain to New Domain

```nginx
# Redirect old domain to new
server {
    listen 80;
    server_name oldsite.com www.oldsite.com;
    return 301 http://newsite.com$request_uri;
}

# New site
server {
    listen 80;
    server_name newsite.com www.newsite.com;
    root /var/www/newsite.com;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 🎨 Subdomain Configuration

### Wildcard Subdomain

```nginx
server {
    listen 80;
    server_name *.example.com;
    
    root /var/www/subdomains/$host;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Directory structure:
```
/var/www/subdomains/
├── blog.example.com/
├── shop.example.com/
└── forum.example.com/
```

### User Subdomains

```nginx
server {
    listen 80;
    server_name ~^(?<user>.+)\.users\.example\.com$;
    
    root /var/www/users/$user/public_html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Access:
- `john.users.example.com` → `/var/www/users/john/public_html`
- `mary.users.example.com` → `/var/www/users/mary/public_html`

### Specific Subdomains

```nginx
# Blog subdomain
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/blog;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

# API subdomain
server {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://localhost:3000;
    }
}

# Static CDN subdomain
server {
    listen 80;
    server_name cdn.example.com;
    root /var/www/cdn;
    
    location / {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 📂 Organization Best Practices

### File Naming Convention

```bash
# Use domain name as filename
/etc/nginx/sites-available/example.com.conf
/etc/nginx/sites-available/blog.example.com.conf
/etc/nginx/sites-available/api.example.com.conf

# Or without .conf extension (also common)
/etc/nginx/sites-available/example.com
/etc/nginx/sites-available/blog.example.com
```

### Directory Structure

```bash
/etc/nginx/
├── nginx.conf                    # Main config
├── sites-available/              # All site configs
│   ├── site1.com
│   ├── site2.com
│   └── blog.site1.com
├── sites-enabled/                # Enabled sites (symlinks)
│   ├── site1.com -> ../sites-available/site1.com
│   └── site2.com -> ../sites-available/site2.com
├── snippets/                     # Reusable configs
│   ├── ssl-params.conf
│   └── security-headers.conf
└── conf.d/                       # Additional configs
    └── custom.conf
```

### Site Directory Structure

```bash
/var/www/
├── example.com/
│   ├── public_html/              # Web root
│   │   ├── index.html
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   ├── logs/                     # Site logs
│   │   ├── access.log
│   │   └── error.log
│   ├── ssl/                      # SSL certificates
│   │   ├── cert.pem
│   │   └── key.pem
│   └── backups/                  # Backups
```

---

## 📝 Exercises

### Exercise 1: Create Two Virtual Hosts

**Task**: Set up two different websites on one server

**Steps**:

```bash
# Create directories
sudo mkdir -p /var/www/site1.local/public_html
sudo mkdir -p /var/www/site2.local/public_html

# Create index files
sudo tee /var/www/site1.local/public_html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Site 1</title></head>
<body>
    <h1>Welcome to Site 1</h1>
    <p>This is site1.local</p>
</body>
</html>
EOF

sudo tee /var/www/site2.local/public_html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Site 2</title></head>
<body>
    <h1>Welcome to Site 2</h1>
    <p>This is site2.local</p>
</body>
</html>
EOF

# Create Nginx configs
sudo tee /etc/nginx/sites-available/site1.local > /dev/null <<'EOF'
server {
    listen 80;
    server_name site1.local;
    root /var/www/site1.local/public_html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

sudo tee /etc/nginx/sites-available/site2.local > /dev/null <<'EOF'
server {
    listen 80;
    server_name site2.local;
    root /var/www/site2.local/public_html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

# Enable sites
sudo ln -s /etc/nginx/sites-available/site1.local /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/site2.local /etc/nginx/sites-enabled/

# Test
sudo nginx -t
sudo systemctl reload nginx

# Add to hosts file for testing
echo "127.0.0.1 site1.local site2.local" | sudo tee -a /etc/hosts

# Test
curl http://site1.local
curl http://site2.local
```

---

### Exercise 2: Redirect WWW to Non-WWW

**Task**: Create a site that redirects www to non-www

```bash
sudo tee /etc/nginx/sites-available/redirect-example.local > /dev/null <<'EOF'
# Redirect www to non-www
server {
    listen 80;
    server_name www.redirect-example.local;
    return 301 http://redirect-example.local$request_uri;
}

# Main site
server {
    listen 80;
    server_name redirect-example.local;
    root /var/www/html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/redirect-example.local /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test redirect
curl -I http://www.redirect-example.local
```

---

### Exercise 3: Subdomain Configuration

**Task**: Create a subdomain

```bash
# Create subdomain directory
sudo mkdir -p /var/www/blog.site1.local/public_html

# Create content
sudo tee /var/www/blog.site1.local/public_html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Blog</title></head>
<body>
    <h1>Blog Subdomain</h1>
    <p>This is blog.site1.local</p>
</body>
</html>
EOF

# Create config
sudo tee /etc/nginx/sites-available/blog.site1.local > /dev/null <<'EOF'
server {
    listen 80;
    server_name blog.site1.local;
    root /var/www/blog.site1.local/public_html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

# Enable
sudo ln -s /etc/nginx/sites-available/blog.site1.local /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Add to hosts
echo "127.0.0.1 blog.site1.local" | sudo tee -a /etc/hosts

# Test
curl http://blog.site1.local
```

---

### Exercise 4: Default Server

**Task**: Create a default server that handles unmatched requests

```bash
sudo tee /etc/nginx/sites-available/000-default > /dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    server_name _;
    
    root /var/www/default;
    
    location / {
        return 200 "This is the default server. No matching site found.\n";
        add_header Content-Type text/plain;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/000-default /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test with non-existent domain
curl -H "Host: nonexistent.com" http://localhost
```

---

### Exercise 5: Wildcard Subdomain

**Task**: Set up wildcard subdomain handling

```bash
# Create structure
sudo mkdir -p /var/www/wildcard/{app1,app2,app3}

# Create content
for app in app1 app2 app3; do
    sudo tee /var/www/wildcard/$app/index.html > /dev/null <<EOF
<!DOCTYPE html>
<html>
<head><title>$app</title></head>
<body><h1>Application: $app</h1></body>
</html>
EOF
done

# Create config
sudo tee /etc/nginx/sites-available/wildcard.local > /dev/null <<'EOF'
server {
    listen 80;
    server_name ~^(?<subdomain>.+)\.wildcard\.local$;
    
    root /var/www/wildcard/$subdomain;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

# Enable
sudo ln -s /etc/nginx/sites-available/wildcard.local /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Add to hosts
echo "127.0.0.1 app1.wildcard.local app2.wildcard.local app3.wildcard.local" | sudo tee -a /etc/hosts

# Test
curl http://app1.wildcard.local
curl http://app2.wildcard.local
curl http://app3.wildcard.local
```

---

## 🔑 Key Takeaways

1. ✅ Virtual hosts allow multiple sites on one server
2. ✅ Name-based virtual hosts use `server_name` to distinguish sites
3. ✅ `default_server` handles unmatched requests
4. ✅ Server name matching has a specific priority order
5. ✅ Wildcards and regex provide flexible matching
6. ✅ One config file per site in sites-available
7. ✅ Symlink to sites-enabled to activate
8. ✅ Use domain names as config filenames
9. ✅ Organize files logically for easy maintenance
10. ✅ Always test config before reloading

---

## 🎯 Best Practices

1. **One site per configuration file**
2. **Use descriptive filenames** (domain.com.conf)
3. **Keep sites-available and sites-enabled separate**
4. **Always define a default_server**
5. **Use www redirects consistently**
6. **Log each site separately**
7. **Test configuration after changes**
8. **Document complex configurations**
9. **Use include for repeated configs**
10. **Set proper file permissions**

---

## ✅ Checklist for New Virtual Host

- [ ] Create directory structure
- [ ] Create web content
- [ ] Set proper permissions (755 for dirs, 644 for files)
- [ ] Create Nginx configuration file
- [ ] Test configuration (`nginx -t`)
- [ ] Enable site (symlink to sites-enabled)
- [ ] Reload Nginx
- [ ] Update DNS records (production)
- [ ] Test in browser
- [ ] Check logs for errors

---

## 🚀 Next Steps

Excellent! You now know how to host multiple websites on a single Nginx server. Next, we'll learn about reverse proxying to backend applications.

**Continue to**: [Module 06: Reverse Proxy](../06-reverse-proxy/README.md)

---

**Congratulations!** 🎉 You've mastered Nginx virtual hosts! You can now host multiple websites efficiently on one server.