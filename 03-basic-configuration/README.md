# Module 03: Basic Configuration ⚙️

## 📖 What You'll Learn

- Understanding Nginx configuration structure
- Configuration file syntax
- Directives and contexts
- Main configuration file overview
- Testing and reloading configurations
- Common configuration patterns
- Configuration best practices

---

## 🎯 Configuration File Structure

Nginx configuration follows a hierarchical structure with **contexts** and **directives**.

### Basic Syntax

```nginx
# This is a comment

# Simple directive (ends with semicolon)
worker_processes 2;

# Block directive (context)
http {
    # Directives inside context
    include mime.types;
    
    server {
        listen 80;
        server_name example.com;
        
        location / {
            root /var/www/html;
        }
    }
}
```

### Key Rules:

1. **Directives** end with semicolon (`;`)
2. **Blocks** use curly braces (`{ }`)
3. **Comments** start with `#`
4. **Case-sensitive** (except some parameters)
5. **Inheritance**: Inner contexts inherit from outer contexts
6. **Order matters** for some directives

---

## 📁 Configuration File Locations

### Main Configuration File

**Location varies by installation:**

```bash
# Ubuntu/Debian
/etc/nginx/nginx.conf

# CentOS/RHEL
/etc/nginx/nginx.conf

# macOS (Homebrew)
/usr/local/etc/nginx/nginx.conf

# Windows
C:\nginx\conf\nginx.conf
```

### Additional Configuration Files

```bash
# Ubuntu/Debian structure
/etc/nginx/
├── nginx.conf              # Main config
├── sites-available/        # Available site configs
│   └── default
├── sites-enabled/          # Enabled site configs (symlinks)
│   └── default -> ../sites-available/default
├── conf.d/                 # Additional configs
├── snippets/               # Reusable config snippets
└── modules-enabled/        # Enabled modules

# CentOS/RHEL structure
/etc/nginx/
├── nginx.conf              # Main config
├── conf.d/                 # Additional configs (*.conf)
│   └── default.conf
└── default.d/              # Default server configs
```

---

## 🏗️ Configuration Contexts (Blocks)

Nginx uses a hierarchical context system:

```nginx
# Main/Global Context (top-level)
user nginx;
worker_processes auto;

# Events Context
events {
    worker_connections 1024;
}

# HTTP Context
http {
    include mime.types;
    
    # Server Context
    server {
        listen 80;
        server_name example.com;
        
        # Location Context
        location / {
            root /var/www/html;
        }
        
        location /images/ {
            root /var/www/data;
        }
    }
    
    # Another Server Context
    server {
        listen 443 ssl;
        server_name secure.example.com;
    }
}

# Stream Context (TCP/UDP)
stream {
    server {
        listen 12345;
        proxy_pass backend.example.com:12345;
    }
}

# Mail Context
mail {
    server {
        listen 25;
        protocol smtp;
    }
}
```

### Context Hierarchy

```
Main Context (global)
├── Events Context
├── HTTP Context
│   ├── Upstream Context
│   ├── Server Context
│   │   ├── Location Context
│   │   │   └── If Context
│   │   └── If Context
│   └── Map Context
├── Stream Context
│   ├── Upstream Context
│   └── Server Context
└── Mail Context
    └── Server Context
```

---

## 📜 Main Configuration File Deep Dive

Let's examine a typical `nginx.conf` file:

```nginx
# /etc/nginx/nginx.conf

# === MAIN CONTEXT ===
# Run as this user
user nginx;

# Number of worker processes (auto = number of CPU cores)
worker_processes auto;

# Error log location and level
error_log /var/log/nginx/error.log warn;

# Process ID file
pid /var/run/nginx.pid;


# === EVENTS CONTEXT ===
events {
    # Maximum connections per worker
    worker_connections 1024;
    
    # Connection processing method (auto-detected)
    # use epoll;  # Linux
    # use kqueue; # BSD/macOS
}


# === HTTP CONTEXT ===
http {
    # --- Basic Settings ---
    
    # MIME types
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging format
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    
    # Access log
    access_log /var/log/nginx/access.log main;
    
    
    # --- Performance Settings ---
    
    # Efficient file sending
    sendfile on;
    
    # Send headers in one packet
    tcp_nopush on;
    
    # Don't buffer data-sends
    tcp_nodelay on;
    
    # Timeout for keep-alive connections
    keepalive_timeout 65;
    
    # Hash table sizes
    types_hash_max_size 2048;
    
    
    # --- Gzip Settings ---
    
    # Enable gzip compression
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript 
               application/json application/javascript application/xml+rss;
    
    
    # --- Virtual Host Configs ---
    
    # Include all server configs
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

---

## 🔧 Essential Directives

### Main Context Directives

```nginx
# User and group for worker processes
user nginx nginx;

# Number of worker processes
worker_processes 4;           # Specific number
worker_processes auto;        # Auto-detect (recommended)

# Error log
error_log /var/log/nginx/error.log;
error_log /var/log/nginx/error.log warn;    # With level
error_log /var/log/nginx/error.log info;

# Levels: debug, info, notice, warn, error, crit, alert, emerg

# PID file location
pid /var/run/nginx.pid;

# Maximum open files per worker
worker_rlimit_nofile 8192;
```

### Events Context Directives

```nginx
events {
    # Max connections per worker
    worker_connections 1024;
    
    # Accept multiple connections
    multi_accept on;
    
    # Connection processing method
    use epoll;  # Linux (auto-detected)
}
```

### HTTP Context Directives

```nginx
http {
    # File sending optimization
    sendfile on;
    sendfile_max_chunk 1m;
    
    # TCP optimizations
    tcp_nopush on;
    tcp_nodelay on;
    
    # Timeouts
    keepalive_timeout 65;
    client_body_timeout 12;
    client_header_timeout 12;
    send_timeout 10;
    
    # Buffer sizes
    client_body_buffer_size 10K;
    client_header_buffer_size 1k;
    client_max_body_size 8m;
    large_client_header_buffers 2 1k;
    
    # MIME types
    include mime.types;
    default_type application/octet-stream;
    
    # Character encoding
    charset utf-8;
    
    # Hide Nginx version
    server_tokens off;
}
```

### Server Context Directives

```nginx
server {
    # Listen directive
    listen 80;                          # IPv4
    listen [::]:80;                     # IPv6
    listen 80 default_server;           # Default server
    listen 443 ssl;                     # HTTPS
    listen 8080;                        # Custom port
    
    # Server name (domain)
    server_name example.com;
    server_name example.com www.example.com;
    server_name *.example.com;          # Wildcard
    server_name ~^www\d+\.example\.com$;  # Regex
    
    # Document root
    root /var/www/html;
    
    # Index files
    index index.html index.htm index.php;
    
    # Access and error logs
    access_log /var/log/nginx/example.access.log;
    error_log /var/log/nginx/example.error.log;
    
    # Error pages
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
}
```

### Location Context Directives

```nginx
location / {
    # Document root
    root /var/www/html;
    
    # Index files
    index index.html index.htm;
    
    # Try files in order
    try_files $uri $uri/ =404;
    
    # Deny access
    deny all;
    allow 192.168.1.0/24;
    
    # Authentication
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

---

## 🎨 Common Configuration Patterns

### Pattern 1: Simple Static Website

```nginx
server {
    listen 80;
    server_name mysite.com www.mysite.com;
    
    root /var/www/mysite;
    index index.html index.htm;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### Pattern 2: PHP Website (WordPress, etc.)

```nginx
server {
    listen 80;
    server_name mysite.com;
    
    root /var/www/mysite;
    index index.php index.html;
    
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
    
    # Deny access to sensitive files
    location ~ /\. {
        deny all;
    }
}
```

### Pattern 3: Multiple Domains

```nginx
# Site 1
server {
    listen 80;
    server_name site1.com www.site1.com;
    root /var/www/site1;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

# Site 2
server {
    listen 80;
    server_name site2.com www.site2.com;
    root /var/www/site2;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

# Default server (catch-all)
server {
    listen 80 default_server;
    server_name _;
    return 444;  # Close connection
}
```

### Pattern 4: Redirect WWW to Non-WWW

```nginx
# Redirect www to non-www
server {
    listen 80;
    server_name www.example.com;
    return 301 http://example.com$request_uri;
}

# Main server
server {
    listen 80;
    server_name example.com;
    root /var/www/html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Pattern 5: Redirect Non-WWW to WWW

```nginx
# Redirect non-www to www
server {
    listen 80;
    server_name example.com;
    return 301 http://www.example.com$request_uri;
}

# Main server
server {
    listen 80;
    server_name www.example.com;
    root /var/www/html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 🧪 Testing Configuration

### Test Configuration Syntax

```bash
# Test configuration
sudo nginx -t

# Output on success:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# Output on error:
# nginx: [emerg] unexpected "}" in /etc/nginx/nginx.conf:25
# nginx: configuration file /etc/nginx/nginx.conf test failed
```

### Dump Complete Configuration

```bash
# Show complete parsed configuration
sudo nginx -T

# Save to file
sudo nginx -T > /tmp/nginx-config-dump.txt

# View with less
sudo nginx -T | less
```

### Common Syntax Errors

```nginx
# ❌ Missing semicolon
server {
    listen 80
    server_name example.com;
}

# ✅ Correct
server {
    listen 80;
    server_name example.com;
}

# ❌ Missing closing brace
server {
    listen 80;
    location / {
        root /var/www/html;
}

# ✅ Correct
server {
    listen 80;
    location / {
        root /var/www/html;
    }
}

# ❌ Wrong directive placement
server {
    listen 80;
    worker_processes 2;  # This belongs in main context
}

# ✅ Correct
worker_processes 2;

server {
    listen 80;
}
```

---

## 🔄 Reloading Configuration

### Reload Without Downtime

```bash
# Method 1: Using systemctl (recommended)
sudo systemctl reload nginx

# Method 2: Using nginx signal
sudo nginx -s reload

# Method 3: Sending signal to master process
sudo kill -HUP $(cat /var/run/nginx.pid)
```

### How Reload Works:

1. Master process receives reload signal
2. Tests new configuration
3. If valid:
   - Starts new worker processes with new config
   - Sends shutdown signal to old workers
   - Old workers finish current requests and exit
   - New workers handle new requests
4. If invalid:
   - Keeps running with old configuration
   - Logs error

### Restart vs Reload

```bash
# Reload (no downtime, graceful)
sudo systemctl reload nginx

# Restart (brief downtime)
sudo systemctl restart nginx

# When to use each:
# Reload: Configuration changes
# Restart: Module changes, severe issues
```

---

## 📂 Include Directive

The `include` directive allows you to split configuration into multiple files.

### Basic Usage

```nginx
# Main nginx.conf
http {
    include mime.types;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

### Creating Modular Configuration

```nginx
# /etc/nginx/nginx.conf
http {
    include /etc/nginx/conf.d/gzip.conf;
    include /etc/nginx/conf.d/ssl.conf;
    include /etc/nginx/sites-enabled/*;
}

# /etc/nginx/conf.d/gzip.conf
gzip on;
gzip_vary on;
gzip_comp_level 6;
gzip_types text/plain text/css application/json;

# /etc/nginx/conf.d/ssl.conf
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers HIGH:!aNULL:!MD5;

# /etc/nginx/sites-available/mysite
server {
    listen 80;
    server_name mysite.com;
    root /var/www/mysite;
}
```

### Creating Reusable Snippets

```nginx
# /etc/nginx/snippets/static-cache.conf
location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# /etc/nginx/snippets/deny-hidden.conf
location ~ /\. {
    deny all;
}

# Use in server block
server {
    listen 80;
    server_name example.com;
    root /var/www/html;
    
    include snippets/static-cache.conf;
    include snippets/deny-hidden.conf;
}
```

---

## 🎯 Variables in Nginx

Nginx provides many built-in variables:

### Common Variables

```nginx
$uri                    # Current URI (normalized)
$request_uri           # Original request URI
$args                  # Query string
$host                  # Host header
$remote_addr           # Client IP address
$remote_port           # Client port
$server_addr           # Server IP address
$server_name           # Server name
$server_port           # Server port
$scheme                # http or https
$request_method        # GET, POST, etc.
$request_filename      # Full path to requested file
$document_root         # Document root value
$http_user_agent       # User-Agent header
$http_referer          # Referer header
$http_cookie           # Cookie header
$cookie_NAME           # Specific cookie value
$time_local            # Local time
$status                # Response status
```

### Using Variables

```nginx
server {
    listen 80;
    server_name example.com;
    
    # Log variable values
    error_log /var/log/nginx/debug.log debug;
    
    location / {
        # Use in return
        return 200 "URI: $uri, Host: $host, IP: $remote_addr\n";
        add_header Content-Type text/plain;
    }
    
    # Custom header with variable
    add_header X-Server-Name $hostname;
    
    # Conditional logic with variables
    if ($request_method = POST) {
        return 405;
    }
}
```

---

## 📝 Exercises

### Exercise 1: View Default Configuration

**Task**: Examine the default Nginx configuration file

**Steps**:
1. Open the main configuration file
2. Identify all contexts (main, events, http, server)
3. Find the `worker_processes` directive
4. Find the `worker_connections` directive
5. Calculate max concurrent connections

**Commands**:
```bash
sudo cat /etc/nginx/nginx.conf
# or
sudo less /etc/nginx/nginx.conf
```

**Questions**:
- How many worker processes are configured?
- What is the max connections per worker?
- What is the total max concurrent connections?
  (worker_processes × worker_connections)

---

### Exercise 2: Create a Custom Configuration

**Task**: Create a simple custom server configuration

**Steps**:
1. Create a new file: `/etc/nginx/sites-available/test`
2. Add a server block listening on port 8080
3. Set server_name to `test.local`
4. Set root to `/var/www/test`
5. Test the configuration
6. Enable the site (symlink to sites-enabled)
7. Reload Nginx

**Solution Template**:
```nginx
server {
    listen 8080;
    server_name test.local;
    root /var/www/test;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Commands**:
```bash
sudo nano /etc/nginx/sites-available/test
# (add configuration)
sudo nginx -t
sudo ln -s /etc/nginx/sites-available/test /etc/nginx/sites-enabled/
sudo systemctl reload nginx
```

---

### Exercise 3: Test Configuration Changes

**Task**: Intentionally break the configuration and fix it

**Steps**:
1. Edit main nginx.conf
2. Remove a semicolon from a directive
3. Test configuration (should fail)
4. Note the error message
5. Fix the error
6. Test again (should succeed)

**Commands**:
```bash
sudo nano /etc/nginx/nginx.conf
# Remove semicolon from: worker_processes auto;
sudo nginx -t
# Read error message
# Fix the error
sudo nginx -t
```

---

### Exercise 4: Create Configuration Snippet

**Task**: Create a reusable configuration snippet

**Steps**:
1. Create directory: `/etc/nginx/snippets/`
2. Create file: `security-headers.conf`
3. Add security headers
4. Include snippet in a server block
5. Test and reload

**Snippet Content**:
```nginx
# /etc/nginx/snippets/security-headers.conf
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

**Usage**:
```nginx
server {
    listen 80;
    server_name example.com;
    
    include snippets/security-headers.conf;
    
    location / {
        root /var/www/html;
    }
}
```

---

### Exercise 5: Practice with Variables

**Task**: Create a debug endpoint that shows request information

**Steps**:
1. Create a location block that returns request details
2. Use variables to show: URI, IP, User-Agent, Method
3. Test with curl

**Configuration**:
```nginx
server {
    listen 80;
    server_name debug.local;
    
    location /debug {
        return 200 "URI: $uri\nIP: $remote_addr\nUser-Agent: $http_user_agent\nMethod: $request_method\n";
        add_header Content-Type text/plain;
    }
}
```

**Test**:
```bash
curl http://debug.local/debug
```

---

## ✅ Exercise Solutions

### Solution 1: View Default Configuration

```bash
# View configuration
sudo cat /etc/nginx/nginx.conf | grep -E "worker_processes|worker_connections"

# Typical output:
# worker_processes auto;  (or 1, 2, 4, etc.)
# worker_connections 1024;

# Calculation:
# If worker_processes = 4 and worker_connections = 1024
# Max concurrent connections = 4 × 1024 = 4,096

# If worker_processes = auto (and you have 4 cores)
# Same result: 4 × 1024 = 4,096
```

---

### Solution 2: Create Custom Configuration

```bash
# Create document root
sudo mkdir -p /var/www/test

# Create test HTML file
echo "<h1>Test Site on Port 8080</h1>" | sudo tee /var/www/test/index.html

# Create configuration
sudo tee /etc/nginx/sites-available/test > /dev/null <<EOF
server {
    listen 8080;
    server_name test.local;
    root /var/www/test;
    index index.html;
    
    location / {
        try_files \$uri \$uri/ =404;
    }
}
EOF

# Test configuration
sudo nginx -t

# Enable site
sudo ln -s /etc/nginx/sites-available/test /etc/nginx/sites-enabled/

# Reload
sudo systemctl reload nginx

# Test
curl http://localhost:8080
# Output: <h1>Test Site on Port 8080</h1>
```

---

### Solution 3: Test Configuration Changes

```bash
# Break configuration
sudo sed -i 's/worker_processes auto;/worker_processes auto/' /etc/nginx/nginx.conf

# Test (will fail)
sudo nginx -t
# Output: 
# nginx: [emerg] unexpected "events" in /etc/nginx/nginx.conf:X
# nginx: configuration file /etc/nginx/nginx.conf test failed

# Fix it
sudo sed -i 's/worker_processes auto$/worker_processes auto;/' /etc/nginx/nginx.conf

# Test (should succeed)
sudo nginx -t
# Output:
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

### Solution 4: Create Configuration Snippet

```bash
# Create snippets directory if not exists
sudo mkdir -p /etc/nginx/snippets

# Create security headers snippet
sudo tee /etc/nginx/snippets/security-headers.conf > /dev/null <<EOF
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
EOF

# Use in default site
sudo nano /etc/nginx/sites-available/default
# Add this line inside server block:
# include snippets/security-headers.conf;

# Test and reload
sudo nginx -t
sudo systemctl reload nginx

# Verify headers
curl -I http://localhost | grep -i "x-frame-options"
```

---

### Solution 5: Practice with Variables

```bash
# Create debug configuration
sudo tee /etc/nginx/sites-available/debug > /dev/null <<'EOF'
server {
    listen 8081;
    server_name debug.local localhost;
    
    location /debug {
        return 200 "=== Request Information ===\nURI: $uri\nQuery: $args\nIP Address: $remote_addr\nPort: $remote_port\nUser-Agent: $http_user_agent\nMethod: $request_method\nHost: $host\nScheme: $scheme\n";
        add_header Content-Type text/plain;
    }
}
EOF

# Enable
sudo ln -s /etc/nginx/sites-available/debug /etc/nginx/sites-enabled/

# Test and reload
sudo nginx -t
sudo systemctl reload nginx

# Test with curl
curl http://localhost:8081/debug

# Test with parameters
curl http://localhost:8081/debug?foo=bar&test=123

# Test different methods
curl -X POST http://localhost:8081/debug
```

---

## 🔑 Key Takeaways

1. ✅ Nginx config has hierarchical structure: main → events → http → server → location
2. ✅ Directives end with semicolon, blocks use curly braces
3. ✅ Always test config before reload: `nginx -t`
4. ✅ Use `include` to split configuration into manageable files
5. ✅ Reload is graceful (no downtime), restart is not
6. ✅ Variables provide dynamic configuration capabilities
7. ✅ Inner contexts inherit from outer contexts
8. ✅ Configuration files can be split for better organization

---

## 🎯 Best Practices

1. **Always test before reload**
   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

2. **Use descriptive server names**
   ```nginx
   server_name example.com www.example.com;
   ```

3. **Organize with includes**
   ```nginx
   include /etc/nginx/conf.d/*.conf;
   include /etc/nginx/sites-enabled/*;
   ```

4. **Comment your configuration**
   ```nginx
   # Cache static files for 1 year
   expires 1y;
   ```

5. **Use snippets for reusable configs**
   ```nginx
   include snippets/ssl-params.conf;
   ```

6. **Keep one server per file in sites-available**

7. **Use meaningful file names**
   - `example.com.conf` instead of `site1.conf`

8. **Backup before major changes**
   ```bash
   sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
   ```

---

## 📚 Configuration Checklist

Before putting Nginx into production:

- [ ] Configuration syntax is valid (`nginx -t`)
- [ ] All file paths exist
- [ ] Permissions are correct
- [ ] Logs directory exists and is writable
- [ ] Server names are correct
- [ ] Ports are not conflicting
- [ ] Firewall allows necessary ports
- [ ] SELinux/AppArmor configured (if applicable)
- [ ] Error pages configured
- [ ] Security headers added
- [ ] Backup of working configuration exists

---

## 🚀 Next Steps

Excellent! You now understand how Nginx configuration works. Next, we'll use this knowledge to serve static content.

**Continue to**: [Module 04: Serving Static Content](../04-serving-static-content/README.md)

---

**Congratulations!** 🎉 You've mastered Nginx basic configuration! You can now read, write, and understand Nginx configuration files. Time to put this knowledge to use!