# Module 06: Reverse Proxy 🔄

## 📖 What You'll Learn

- Understanding reverse proxy concept
- Proxying to backend servers
- Proxy headers and their importance
- WebSocket proxying
- Proxy buffering and caching
- Timeouts and error handling
- Common proxy patterns
- Production best practices

---

## 🎯 What is a Reverse Proxy?

A **reverse proxy** sits between clients and backend servers, forwarding client requests to the appropriate backend and returning the response.

### Forward Proxy vs Reverse Proxy

```
Forward Proxy (Client-side):
Client → Proxy → Internet → Server

Reverse Proxy (Server-side):
Client → Internet → Proxy → Backend Server(s)
```

### Why Use a Reverse Proxy?

✅ **Load balancing** - Distribute traffic across servers  
✅ **SSL termination** - Handle HTTPS encryption  
✅ **Caching** - Cache responses to reduce backend load  
✅ **Security** - Hide backend infrastructure  
✅ **Compression** - Compress responses  
✅ **Static content** - Serve static files, proxy dynamic  
✅ **Single entry point** - One domain for multiple services  

---

## 🏗️ Basic Reverse Proxy Configuration

### Minimal Example

```nginx
server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://localhost:3000;
    }
}
```

**How it works:**
1. Client requests `http://example.com/api/users`
2. Nginx receives request
3. Nginx forwards to `http://localhost:3000/api/users`
4. Backend responds
5. Nginx returns response to client

---

## 🔧 Proxy Pass Directive

### Basic Usage

```nginx
# Proxy to local application
location / {
    proxy_pass http://localhost:3000;
}

# Proxy to specific IP
location /api/ {
    proxy_pass http://192.168.1.100:8080;
}

# Proxy to domain
location /external/ {
    proxy_pass http://api.example.com;
}
```

### Trailing Slash Behavior

```nginx
# WITHOUT trailing slash on proxy_pass
location /api/ {
    proxy_pass http://localhost:3000;
}
# Request: /api/users
# Proxies to: http://localhost:3000/api/users

# WITH trailing slash on proxy_pass
location /api/ {
    proxy_pass http://localhost:3000/;
}
# Request: /api/users
# Proxies to: http://localhost:3000/users (drops /api)
```

### URI Replacement

```nginx
# Replace /old with /new
location /old/ {
    proxy_pass http://localhost:3000/new/;
}
# Request: /old/page
# Proxies to: http://localhost:3000/new/page

# Remove path completely
location /app/ {
    proxy_pass http://localhost:3000/;
}
# Request: /app/dashboard
# Proxies to: http://localhost:3000/dashboard
```

---

## 📨 Proxy Headers

Headers tell the backend server about the original request.

### Essential Proxy Headers

```nginx
location / {
    proxy_pass http://localhost:3000;
    
    # Original client IP
    proxy_set_header X-Real-IP $remote_addr;
    
    # Client IP and all proxy IPs
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    
    # Original protocol (http or https)
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # Original host requested by client
    proxy_set_header Host $host;
    
    # Preserve original host header
    proxy_set_header X-Forwarded-Host $host;
    
    # Original port
    proxy_set_header X-Forwarded-Port $server_port;
}
```

### Why Headers Matter

```nginx
# WITHOUT proper headers:
# Backend sees: IP = 127.0.0.1, Host = localhost:3000

# WITH proper headers:
# Backend sees: 
#   X-Real-IP = 203.0.113.45 (actual client)
#   Host = example.com (actual domain)
#   X-Forwarded-Proto = https (actual protocol)
```

### Complete Header Configuration

```nginx
location / {
    proxy_pass http://backend;
    
    # Client info
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port $server_port;
    
    # Host header
    proxy_set_header Host $host;
    
    # Connection header for WebSocket
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    
    # Don't pass server identification
    proxy_hide_header X-Powered-By;
}
```

---

## ⚙️ Proxy Buffering

Buffering allows Nginx to close the backend connection early and slowly send to client.

### Enable Buffering (Default)

```nginx
location / {
    proxy_pass http://backend;
    
    # Enable buffering (default is on)
    proxy_buffering on;
    
    # Buffer size for reading response headers
    proxy_buffer_size 4k;
    
    # Number and size of buffers for response body
    proxy_buffers 8 4k;
    
    # Maximum buffer size for busy buffers
    proxy_busy_buffers_size 8k;
    
    # Temp file size when buffers are exceeded
    proxy_max_temp_file_size 1024m;
}
```

### Disable Buffering (Streaming)

```nginx
location /stream/ {
    proxy_pass http://backend;
    
    # Disable buffering for streaming
    proxy_buffering off;
    
    # Or for specific content
    proxy_set_header X-Accel-Buffering no;
}
```

### When to Use Each:

**Buffering ON** (default):
- Regular web applications
- API responses
- Most use cases

**Buffering OFF**:
- Server-Sent Events (SSE)
- Live video streaming
- Real-time data feeds
- Long-polling

---

## ⏱️ Timeouts

Control how long Nginx waits for the backend.

### Timeout Configuration

```nginx
location / {
    proxy_pass http://backend;
    
    # Timeout for establishing connection to backend
    proxy_connect_timeout 60s;
    
    # Timeout for reading response from backend
    proxy_read_timeout 60s;
    
    # Timeout for sending request to backend
    proxy_send_timeout 60s;
}
```

### Timeouts for Different Use Cases

```nginx
# Quick API (default timeouts)
location /api/quick/ {
    proxy_pass http://backend;
    proxy_connect_timeout 10s;
    proxy_read_timeout 30s;
}

# Long-running processes
location /api/export/ {
    proxy_pass http://backend;
    proxy_connect_timeout 10s;
    proxy_read_timeout 300s;  # 5 minutes
}

# Real-time connections
location /websocket/ {
    proxy_pass http://backend;
    proxy_connect_timeout 10s;
    proxy_read_timeout 3600s;  # 1 hour
    proxy_send_timeout 3600s;
}
```

---

## 🔌 WebSocket Proxying

WebSockets require special configuration for upgrade headers.

### WebSocket Configuration

```nginx
# HTTP to WebSocket upgrade
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 80;
    server_name example.com;
    
    location /ws/ {
        proxy_pass http://localhost:3000;
        
        # WebSocket headers
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        
        # Standard headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Disable buffering
        proxy_buffering off;
        
        # Timeouts
        proxy_connect_timeout 7d;
        proxy_send_timeout 7d;
        proxy_read_timeout 7d;
    }
}
```

### Socket.io Example

```nginx
server {
    listen 80;
    server_name chat.example.com;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        
        # Socket.io specific
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        
        # Long timeout for persistent connections
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }
}
```

---

## 🎯 Common Proxy Patterns

### Pattern 1: Node.js Application

```nginx
upstream nodejs_backend {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name example.com;
    
    # Serve static files directly
    location /static/ {
        alias /var/www/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Proxy dynamic content
    location / {
        proxy_pass http://nodejs_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Pattern 2: Python/Django Application

```nginx
upstream django_backend {
    server unix:/run/gunicorn.sock;
}

server {
    listen 80;
    server_name django-app.com;
    
    client_max_body_size 50M;
    
    # Static files
    location /static/ {
        alias /var/www/django-app/static/;
    }
    
    # Media files
    location /media/ {
        alias /var/www/django-app/media/;
    }
    
    # Proxy to Django
    location / {
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Pattern 3: Microservices Architecture

```nginx
server {
    listen 80;
    server_name api.example.com;
    
    # User service
    location /api/users/ {
        proxy_pass http://user-service:3001/;
        include proxy_params;
    }
    
    # Order service
    location /api/orders/ {
        proxy_pass http://order-service:3002/;
        include proxy_params;
    }
    
    # Payment service
    location /api/payments/ {
        proxy_pass http://payment-service:3003/;
        include proxy_params;
    }
    
    # Notification service
    location /api/notifications/ {
        proxy_pass http://notification-service:3004/;
        include proxy_params;
    }
}
```

Create `/etc/nginx/proxy_params`:
```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

### Pattern 4: API Gateway

```nginx
server {
    listen 80;
    server_name gateway.example.com;
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    
    location /api/ {
        limit_req zone=api_limit burst=20 nodelay;
        
        # CORS headers
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "Authorization, Content-Type";
        
        # Handle OPTIONS for CORS
        if ($request_method = OPTIONS) {
            return 204;
        }
        
        proxy_pass http://backend-api:8080;
        include proxy_params;
    }
}
```

### Pattern 5: Docker Containers

```nginx
upstream app_container {
    server app:8080;
}

upstream db_admin {
    server phpmyadmin:80;
}

server {
    listen 80;
    server_name example.com;
    
    # Main application
    location / {
        proxy_pass http://app_container;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # Database admin panel
    location /admin/db/ {
        proxy_pass http://db_admin/;
        proxy_set_header Host $host;
    }
}
```

---

## 🔒 Security Considerations

### Hide Backend Information

```nginx
location / {
    proxy_pass http://backend;
    
    # Hide backend server headers
    proxy_hide_header X-Powered-By;
    proxy_hide_header Server;
    
    # Set your own server header
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
}
```

### IP Restrictions

```nginx
location /admin/ {
    # Only allow specific IPs
    allow 192.168.1.0/24;
    allow 10.0.0.1;
    deny all;
    
    proxy_pass http://backend;
    include proxy_params;
}
```

### Request Size Limits

```nginx
server {
    listen 80;
    
    # Maximum upload size
    client_max_body_size 10M;
    
    location /upload/ {
        # Override for this location
        client_max_body_size 100M;
        proxy_pass http://backend;
    }
}
```

---

## 🚨 Error Handling

### Custom Error Pages for Backend Failures

```nginx
server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend;
        
        # Custom error pages
        proxy_intercept_errors on;
        error_page 502 503 504 /50x.html;
    }
    
    location = /50x.html {
        root /var/www/errors;
        internal;
    }
}
```

### Fallback to Different Backend

```nginx
location / {
    proxy_pass http://primary-backend;
    proxy_next_upstream error timeout http_502 http_503 http_504;
    proxy_next_upstream_tries 2;
    
    # If primary fails, try backup
    error_page 502 503 504 = @backup;
}

location @backup {
    proxy_pass http://backup-backend;
}
```

---

## 📝 Exercises

### Exercise 1: Basic Reverse Proxy

**Task**: Proxy Nginx to a Node.js application

```bash
# Install Node.js (if not installed)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Create simple Node.js app
mkdir ~/node-app && cd ~/node-app
cat > app.js <<'EOF'
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end(`
        <h1>Hello from Node.js!</h1>
        <p>Request URL: ${req.url}</p>
        <p>Request Method: ${req.method}</p>
        <p>Request Headers:</p>
        <pre>${JSON.stringify(req.headers, null, 2)}</pre>
    `);
});

server.listen(3000, () => {
    console.log('Server running on port 3000');
});
EOF

# Run the app (in background)
node app.js &

# Create Nginx config
sudo tee /etc/nginx/sites-available/node-proxy > /dev/null <<'EOF'
server {
    listen 80;
    server_name node.local;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF

# Enable and test
sudo ln -s /etc/nginx/sites-available/node-proxy /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Add to hosts
echo "127.0.0.1 node.local" | sudo tee -a /etc/hosts

# Test
curl http://node.local
```

---

### Exercise 2: Multiple Backend Services

**Task**: Create a gateway to multiple services

```bash
# Start multiple services
# Service 1 (port 3001)
cat > ~/service1.js <<'EOF'
const http = require('http');
http.createServer((req, res) => {
    res.end('Service 1: User Service');
}).listen(3001);
EOF

# Service 2 (port 3002)
cat > ~/service2.js <<'EOF'
const http = require('http');
http.createServer((req, res) => {
    res.end('Service 2: Order Service');
}).listen(3002);
EOF

# Run services
node ~/service1.js &
node ~/service2.js &

# Create Nginx config
sudo tee /etc/nginx/sites-available/gateway > /dev/null <<'EOF'
server {
    listen 80;
    server_name gateway.local;
    
    location /users/ {
        proxy_pass http://localhost:3001/;
        proxy_set_header Host $host;
    }
    
    location /orders/ {
        proxy_pass http://localhost:3002/;
        proxy_set_header Host $host;
    }
}
EOF

# Enable and test
sudo ln -s /etc/nginx/sites-available/gateway /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test
echo "127.0.0.1 gateway.local" | sudo tee -a /etc/hosts
curl http://gateway.local/users/
curl http://gateway.local/orders/
```

---

### Exercise 3: WebSocket Proxy

**Task**: Proxy WebSocket connections

```bash
# Create WebSocket server
cat > ~/websocket-server.js <<'EOF'
const http = require('http');
const WebSocket = require('ws');

const server = http.createServer();
const wss = new WebSocket.Server({ server });

wss.on('connection', (ws) => {
    console.log('Client connected');
    
    ws.on('message', (message) => {
        console.log('Received:', message);
        ws.send(`Echo: ${message}`);
    });
    
    ws.send('Welcome to WebSocket server!');
});

server.listen(3000, () => {
    console.log('WebSocket server on port 3000');
});
EOF

# Install ws module
cd ~
npm init -y
npm install ws

# Run server
node ~/websocket-server.js &

# Create Nginx config
sudo tee /etc/nginx/sites-available/websocket > /dev/null <<'EOF'
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 80;
    server_name ws.local;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
    }
}
EOF

# Enable
sudo ln -s /etc/nginx/sites-available/websocket /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

### Exercise 4: Static + Dynamic Content

**Task**: Serve static files directly, proxy dynamic requests

```bash
# Create static files
sudo mkdir -p /var/www/hybrid/static
echo "body { background: #f0f0f0; }" | sudo tee /var/www/hybrid/static/style.css

# Create backend
cat > ~/backend.js <<'EOF'
const http = require('http');
http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'application/json'});
    res.end(JSON.stringify({
        message: 'Dynamic content from backend',
        timestamp: new Date().toISOString()
    }));
}).listen(3000);
EOF

node ~/backend.js &

# Create Nginx config
sudo tee /etc/nginx/sites-available/hybrid > /dev/null <<'EOF'
server {
    listen 80;
    server_name hybrid.local;
    
    # Serve static files directly
    location /static/ {
        alias /var/www/hybrid/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Proxy API requests
    location /api/ {
        proxy_pass http://localhost:3000/;
        proxy_set_header Host $host;
    }
}
EOF

# Enable
sudo ln -s /etc/nginx/sites-available/hybrid /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test
echo "127.0.0.1 hybrid.local" | sudo tee -a /etc/hosts
curl http://hybrid.local/static/style.css
curl http://hybrid.local/api/
```

---

## 🔑 Key Takeaways

1. ✅ Reverse proxy forwards requests to backend servers
2. ✅ `proxy_pass` is the main directive for proxying
3. ✅ Always set proper headers (X-Real-IP, X-Forwarded-For, Host)
4. ✅ Trailing slash in proxy_pass affects URI handling
5. ✅ WebSockets need special upgrade headers
6. ✅ Configure timeouts based on application needs
7. ✅ Buffer for regular content, don't buffer for streaming
8. ✅ Hide backend information for security
9. ✅ Use upstream blocks for better organization
10. ✅ Test thoroughly with real traffic patterns

---

## 🎯 Production Checklist

- [ ] Proper proxy headers configured
- [ ] Timeouts set appropriately
- [ ] Buffering configured for use case
- [ ] WebSocket support if needed
- [ ] Error handling in place
- [ ] Backend information hidden
- [ ] Request size limits set
- [ ] Logging configured
- [ ] Health checks implemented
- [ ] Failover configured

---

## 🚀 Next Steps

Great! You now understand reverse proxying. Next, we'll learn about load balancing to distribute traffic across multiple backend servers.

**Continue to**: [Module 07: Load Balancing](../07-load-balancing/README.md)

---

**Congratulations!** 🎉 You've mastered Nginx reverse proxy! This is one of the most powerful features of Nginx.