# Module 02: Installing Nginx 🛠️

## 📖 What You'll Learn

- Installing Nginx on Ubuntu/Debian
- Installing Nginx on CentOS/RHEL
- Installing Nginx on macOS
- Installing Nginx on Windows
- Building Nginx from source
- Using Docker for Nginx
- Verifying installation
- Basic Nginx commands

---

## 🎯 Installation Methods Overview

There are several ways to install Nginx:

1. **Package Manager** (Recommended for beginners)
   - Easy and quick
   - Automatic updates
   - Pre-configured

2. **Official Nginx Repository**
   - Latest stable version
   - Better than distribution packages

3. **Build from Source**
   - Full control over modules
   - Latest features
   - More complex

4. **Docker**
   - Isolated environment
   - Easy to experiment
   - Great for development

---

## 🐧 Installation on Ubuntu/Debian

### Method 1: Using Default Repository (Easiest)

```bash
# Update package list
sudo apt update

# Install Nginx
sudo apt install nginx

# Start Nginx
sudo systemctl start nginx

# Enable auto-start on boot
sudo systemctl enable nginx

# Check status
sudo systemctl status nginx
```

### Method 2: Using Official Nginx Repository (Recommended)

```bash
# Install prerequisites
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring

# Import Nginx signing key
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null

# Set up the repository for stable version
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list

# Update and install
sudo apt update
sudo apt install nginx

# Start and enable
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Verify Installation

```bash
# Check version
nginx -v

# Check detailed version with modules
nginx -V

# Test in browser (should see "Welcome to nginx!")
curl http://localhost

# Or open in browser
# http://localhost
```

---

## 🎩 Installation on CentOS/RHEL

### Method 1: Using Default Repository

```bash
# CentOS 7/8 or RHEL 7/8
sudo yum install epel-release
sudo yum install nginx

# CentOS Stream 9 or RHEL 9
sudo dnf install nginx

# Start Nginx
sudo systemctl start nginx

# Enable auto-start
sudo systemctl enable nginx

# Configure firewall
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### Method 2: Using Official Nginx Repository (Recommended)

```bash
# Create repository file
sudo vi /etc/yum.repos.d/nginx.repo
```

Add this content:
```
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
```

Then install:
```bash
# Install Nginx
sudo yum install nginx

# Start and enable
sudo systemctl start nginx
sudo systemctl enable nginx

# Configure firewall
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload
```

---

## 🍎 Installation on macOS

### Using Homebrew (Recommended)

```bash
# Install Homebrew if you don't have it
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Nginx
brew install nginx

# Start Nginx
brew services start nginx

# Or start manually
nginx

# Check status
brew services list
```

### Configuration Locations on macOS:
- **Config**: `/usr/local/etc/nginx/nginx.conf`
- **Document Root**: `/usr/local/var/www`
- **Logs**: `/usr/local/var/log/nginx`

### Commands on macOS:
```bash
# Start
nginx
# or
brew services start nginx

# Stop
nginx -s stop
# or
brew services stop nginx

# Reload
nginx -s reload

# Test configuration
nginx -t
```

---

## 🪟 Installation on Windows

### Using Pre-built Binary

1. **Download**
   - Go to http://nginx.org/en/download.html
   - Download the Windows version (e.g., nginx-1.24.0.zip)

2. **Extract**
   - Extract to `C:\nginx` (or your preferred location)

3. **Start Nginx**
   ```cmd
   cd C:\nginx
   start nginx
   ```

4. **Verify**
   - Open browser: http://localhost

### Windows Commands:

```cmd
# Start Nginx
start nginx

# Stop Nginx (fast shutdown)
nginx -s stop

# Stop Nginx (graceful shutdown)
nginx -s quit

# Reload configuration
nginx -s reload

# Check version
nginx -v

# Test configuration
nginx -t
```

### Running as a Windows Service (Advanced)

You'll need third-party tools like:
- **NSSM** (Non-Sucking Service Manager)
- **Windows Service Wrapper**

Example with NSSM:
```cmd
nssm install nginx "C:\nginx\nginx.exe"
nssm start nginx
```

---

## 🐳 Installation with Docker

### Quick Start

```bash
# Pull the official image
docker pull nginx

# Run Nginx container
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  nginx

# Verify (open http://localhost:8080)
curl http://localhost:8080
```

### With Custom Configuration

```bash
# Create a directory for your project
mkdir nginx-docker
cd nginx-docker

# Create a simple HTML file
echo "<h1>Hello from Docker Nginx!</h1>" > index.html

# Run with mounted volume
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  -v $(pwd)/index.html:/usr/share/nginx/html/index.html \
  nginx
```

### Using Docker Compose

Create `docker-compose.yml`:
```yaml
version: '3'
services:
  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
      - ./nginx.conf:/etc/nginx/nginx.conf
    restart: unless-stopped
```

Run:
```bash
docker-compose up -d
```

### Useful Docker Commands

```bash
# View logs
docker logs my-nginx

# Follow logs
docker logs -f my-nginx

# Execute commands inside container
docker exec -it my-nginx bash

# Stop container
docker stop my-nginx

# Start container
docker start my-nginx

# Remove container
docker rm my-nginx

# Remove image
docker rmi nginx
```

---

## 🔨 Building from Source

### Why Build from Source?

✅ Custom modules  
✅ Latest version  
✅ Optimizations  
✅ Remove unnecessary modules  

### Prerequisites

```bash
# Ubuntu/Debian
sudo apt install build-essential libpcre3 libpcre3-dev zlib1g zlib1g-dev libssl-dev libgd-dev

# CentOS/RHEL
sudo yum install gcc pcre pcre-devel zlib zlib-devel openssl openssl-devel gd gd-devel
```

### Build Steps

```bash
# Download source
cd /tmp
wget http://nginx.org/download/nginx-1.24.0.tar.gz
tar -xzf nginx-1.24.0.tar.gz
cd nginx-1.24.0

# Configure with options
./configure \
  --prefix=/etc/nginx \
  --sbin-path=/usr/sbin/nginx \
  --conf-path=/etc/nginx/nginx.conf \
  --error-log-path=/var/log/nginx/error.log \
  --http-log-path=/var/log/nginx/access.log \
  --pid-path=/var/run/nginx.pid \
  --lock-path=/var/run/nginx.lock \
  --user=nginx \
  --group=nginx \
  --with-http_ssl_module \
  --with-http_v2_module \
  --with-http_realip_module \
  --with-http_gzip_static_module \
  --with-http_stub_status_module

# Compile
make

# Install
sudo make install

# Create nginx user
sudo useradd -r -M -s /sbin/nologin nginx

# Create systemd service file
sudo vi /lib/systemd/system/nginx.service
```

Add this content:
```
[Unit]
Description=The NGINX HTTP and reverse proxy server
After=syslog.target network.target remote-fs.target nss-lookup.target

[Service]
Type=forking
PIDFile=/var/run/nginx.pid
ExecStartPre=/usr/sbin/nginx -t
ExecStart=/usr/sbin/nginx
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable nginx
sudo systemctl start nginx
```

### Common Configure Options

```bash
# View all available options
./configure --help

# Common modules to add:
--with-http_ssl_module          # SSL/HTTPS support
--with-http_v2_module           # HTTP/2 support
--with-http_realip_module       # Real IP from proxy
--with-http_addition_module     # Add content to response
--with-http_gzip_static_module  # Serve pre-compressed files
--with-http_stub_status_module  # Status page
--with-stream                   # TCP/UDP load balancing
--with-mail                     # Mail proxy

# Modules to remove:
--without-http_rewrite_module   # Remove rewrite
--without-http_gzip_module      # Remove gzip
```

---

## ✅ Verifying Your Installation

### Basic Checks

```bash
# 1. Check if Nginx is installed
nginx -v
# Expected: nginx version: nginx/1.24.0

# 2. Check version with compile options
nginx -V

# 3. Check if Nginx is running
sudo systemctl status nginx
# or
ps aux | grep nginx

# 4. Test configuration
sudo nginx -t
# Expected: configuration file ... test is successful

# 5. Check listening ports
sudo netstat -tlnp | grep nginx
# or
sudo ss -tlnp | grep nginx
# Expected: port 80 (and 443 if SSL configured)

# 6. Test HTTP response
curl http://localhost
# Should return HTML content

# 7. Check from browser
# Open: http://localhost or http://your-server-ip
```

### Expected Output

When you visit `http://localhost` in your browser, you should see:
```
Welcome to nginx!

If you see this page, the nginx web server is successfully installed and working.
```

---

## 📁 Important File Locations

### Ubuntu/Debian (Package Manager)
```
Configuration:     /etc/nginx/
Main Config:       /etc/nginx/nginx.conf
Site Configs:      /etc/nginx/sites-available/
Enabled Sites:     /etc/nginx/sites-enabled/
Default Root:      /var/www/html/
Logs:              /var/log/nginx/
Binary:            /usr/sbin/nginx
```

### CentOS/RHEL (Package Manager)
```
Configuration:     /etc/nginx/
Main Config:       /etc/nginx/nginx.conf
Site Configs:      /etc/nginx/conf.d/
Default Root:      /usr/share/nginx/html/
Logs:              /var/log/nginx/
Binary:            /usr/sbin/nginx
```

### macOS (Homebrew)
```
Configuration:     /usr/local/etc/nginx/
Main Config:       /usr/local/etc/nginx/nginx.conf
Default Root:      /usr/local/var/www/
Logs:              /usr/local/var/log/nginx/
Binary:            /usr/local/bin/nginx
```

### Windows
```
Configuration:     C:\nginx\conf\
Main Config:       C:\nginx\conf\nginx.conf
Default Root:      C:\nginx\html\
Logs:              C:\nginx\logs\
Binary:            C:\nginx\nginx.exe
```

---

## 🎮 Essential Nginx Commands

### Starting, Stopping, Reloading

```bash
# Start Nginx
sudo systemctl start nginx         # Linux (systemd)
sudo service nginx start           # Linux (older)
nginx                              # macOS, Windows

# Stop Nginx (graceful)
sudo systemctl stop nginx          # Linux (systemd)
sudo nginx -s quit                 # All platforms

# Stop Nginx (fast)
sudo nginx -s stop                 # All platforms

# Restart Nginx
sudo systemctl restart nginx       # Linux (systemd)
sudo service nginx restart         # Linux (older)

# Reload configuration (without downtime)
sudo systemctl reload nginx        # Linux (systemd)
sudo nginx -s reload               # All platforms

# Enable auto-start on boot
sudo systemctl enable nginx        # Linux (systemd)

# Disable auto-start on boot
sudo systemctl disable nginx       # Linux (systemd)
```

### Testing and Checking

```bash
# Test configuration syntax
sudo nginx -t

# Test and dump configuration
sudo nginx -T

# Check version
nginx -v

# Check version with compile options
nginx -V

# Check status
sudo systemctl status nginx        # Linux
```

### Signals

```bash
# Send signals to Nginx master process
sudo nginx -s [signal]

# Available signals:
stop    # Fast shutdown
quit    # Graceful shutdown
reload  # Reload configuration
reopen  # Reopen log files
```

---

## 🔧 Troubleshooting Installation

### Issue: Port 80 already in use

```bash
# Check what's using port 80
sudo netstat -tlnp | grep :80
# or
sudo lsof -i :80

# Solutions:
# 1. Stop the service using port 80
# 2. Change Nginx to use a different port (8080)
# 3. Remove conflicting service (e.g., Apache)
sudo systemctl stop apache2
sudo systemctl disable apache2
```

### Issue: Permission denied

```bash
# Run with sudo
sudo nginx

# Check if nginx user exists
cat /etc/passwd | grep nginx

# Create nginx user if missing
sudo useradd -r -M -s /sbin/nologin nginx
```

### Issue: Configuration test failed

```bash
# Test configuration and see errors
sudo nginx -t

# Common causes:
# - Syntax errors in config files
# - Missing semicolons
# - Wrong file paths
# - Port conflicts
```

### Issue: Nginx won't start

```bash
# Check logs for errors
sudo tail -f /var/log/nginx/error.log

# Check system logs
sudo journalctl -u nginx -n 50

# Verify permissions
ls -la /etc/nginx/
ls -la /var/log/nginx/
```

### Issue: Can't access from browser

```bash
# Check if Nginx is running
sudo systemctl status nginx

# Check firewall
sudo ufw status                    # Ubuntu
sudo firewall-cmd --list-all       # CentOS

# Allow HTTP through firewall
sudo ufw allow 'Nginx Full'        # Ubuntu
sudo firewall-cmd --add-service=http --permanent  # CentOS
sudo firewall-cmd --reload         # CentOS

# Test locally first
curl http://localhost
```

---

## 📝 Exercises

### Exercise 1: Basic Installation

**Task**: Install Nginx using your operating system's package manager

**Steps**:
1. Choose the installation method for your OS
2. Install Nginx
3. Start the Nginx service
4. Verify it's running
5. Access the default page in your browser

**Verification**:
```bash
nginx -v
sudo systemctl status nginx
curl http://localhost
```

**Expected Result**: You should see the "Welcome to nginx!" page

---

### Exercise 2: Verify Installation Details

**Task**: Gather information about your Nginx installation

**Steps**:
1. Check Nginx version
2. Check compile options and modules
3. Find all configuration files
4. Locate log files
5. Identify the document root directory

**Commands**:
```bash
nginx -v
nginx -V
sudo nginx -t
ls -la /etc/nginx/
ls -la /var/log/nginx/
```

**Questions to Answer**:
- What version did you install?
- Where is the main configuration file?
- Where are the log files located?
- What is the default document root?

---

### Exercise 3: Control Nginx Service

**Task**: Practice starting, stopping, and reloading Nginx

**Steps**:
1. Stop Nginx
2. Verify it's stopped (browser should not connect)
3. Start Nginx
4. Verify it's running
5. Reload Nginx configuration
6. Check the status

**Commands**:
```bash
sudo systemctl stop nginx
sudo systemctl status nginx
curl http://localhost  # Should fail
sudo systemctl start nginx
curl http://localhost  # Should work
sudo systemctl reload nginx
```

---

### Exercise 4: Docker Installation (Optional)

**Task**: Run Nginx in a Docker container

**Steps**:
1. Install Docker if not already installed
2. Pull the Nginx image
3. Run Nginx container on port 8080
4. Access it in your browser
5. View container logs
6. Stop and remove the container

**Commands**:
```bash
docker pull nginx
docker run -d --name test-nginx -p 8080:80 nginx
curl http://localhost:8080
docker logs test-nginx
docker stop test-nginx
docker rm test-nginx
```

---

### Exercise 5: Test Configuration

**Task**: Practice testing Nginx configuration

**Steps**:
1. Test current configuration
2. Check for any warnings or errors
3. View the complete configuration dump

**Commands**:
```bash
sudo nginx -t
sudo nginx -T | less
```

---

## ✅ Exercise Solutions

### Solution 1: Basic Installation

**Ubuntu/Debian**:
```bash
sudo apt update
sudo apt install nginx
sudo systemctl start nginx
sudo systemctl enable nginx
nginx -v
curl http://localhost
```

**CentOS/RHEL**:
```bash
sudo yum install nginx
sudo systemctl start nginx
sudo systemctl enable nginx
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
nginx -v
curl http://localhost
```

**macOS**:
```bash
brew install nginx
brew services start nginx
nginx -v
curl http://localhost:8080  # Default port is 8080 on Homebrew
```

---

### Solution 2: Verify Installation Details

```bash
# Version
nginx -v
# Output: nginx version: nginx/1.18.0 (or similar)

# Detailed version with modules
nginx -V

# Configuration test shows file locations
sudo nginx -t
# Output shows: nginx: configuration file /etc/nginx/nginx.conf test is successful

# List configuration directory
ls -la /etc/nginx/

# List logs directory
ls -la /var/log/nginx/

# Check main config for document root
grep -r "root" /etc/nginx/nginx.conf
# or
cat /etc/nginx/sites-enabled/default | grep root
```

**Typical Answers**:
- Version: 1.18.0 - 1.24.0 (depends on distro)
- Main config: `/etc/nginx/nginx.conf`
- Logs: `/var/log/nginx/access.log` and `error.log`
- Document root: `/var/www/html` (Ubuntu) or `/usr/share/nginx/html` (CentOS)

---

### Solution 3: Control Nginx Service

```bash
# Stop
sudo systemctl stop nginx
sudo systemctl status nginx
# Output: Active: inactive (dead)

# Try to access (should fail)
curl http://localhost
# Output: curl: (7) Failed to connect to localhost port 80

# Start
sudo systemctl start nginx
sudo systemctl status nginx
# Output: Active: active (running)

# Access (should work)
curl http://localhost
# Output: HTML content

# Reload
sudo systemctl reload nginx
# or
sudo nginx -s reload

# Status
systemctl status nginx
```

---

### Solution 4: Docker Installation

```bash
# Pull image
docker pull nginx
# Output: Status: Downloaded newer image for nginx:latest

# Run container
docker run -d --name test-nginx -p 8080:80 nginx
# Output: container ID

# Verify
curl http://localhost:8080
# Output: Welcome to nginx! HTML

# Check logs
docker logs test-nginx

# Stop and remove
docker stop test-nginx
docker rm test-nginx

# Verify removal
docker ps -a | grep test-nginx
# Output: (empty)
```

---

### Solution 5: Test Configuration

```bash
# Test configuration
sudo nginx -t
# Output: 
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# Dump configuration
sudo nginx -T
# Shows the complete merged configuration

# View with pager
sudo nginx -T | less
```

---

## 🔑 Key Takeaways

1. ✅ Nginx can be installed via package managers, from source, or Docker
2. ✅ Official Nginx repository provides newer versions than OS defaults
3. ✅ Configuration locations vary by OS and installation method
4. ✅ Basic commands: `start`, `stop`, `reload`, `restart`, `test`
5. ✅ Always test configuration before reloading: `nginx -t`
6. ✅ Docker is great for learning and isolated environments
7. ✅ Check logs when troubleshooting: `/var/log/nginx/error.log`

---

## 🎯 Quick Reference

```bash
# Installation (choose your OS)
sudo apt install nginx              # Ubuntu/Debian
sudo yum install nginx              # CentOS/RHEL
brew install nginx                  # macOS
docker run -d -p 80:80 nginx       # Docker

# Control
sudo systemctl start nginx          # Start
sudo systemctl stop nginx           # Stop
sudo systemctl reload nginx         # Reload config
sudo systemctl status nginx         # Check status

# Testing
sudo nginx -t                       # Test config
nginx -v                           # Version
curl http://localhost              # Test response

# Logs
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

---

## 🚀 Next Steps

Great job! You've successfully installed Nginx and learned the basic commands. Now you're ready to configure it!

**Continue to**: [Module 03: Basic Configuration](../03-basic-configuration/README.md)

---

**Congratulations!** 🎉 You now have Nginx installed and running! In the next module, we'll dive into configuration and make Nginx work the way you want it to.