# Module 07: Load Balancing ⚖️

## 📖 What You'll Learn

- Understanding load balancing concepts
- Load balancing algorithms
- Round Robin, Least Connections, IP Hash
- Weighted load balancing
- Health checks and monitoring
- Session persistence (sticky sessions)
- Backup servers
- Real-world load balancing scenarios

---

## 🎯 What is Load Balancing?

**Load Balancing** distributes incoming traffic across multiple backend servers to:

✅ **Improve performance** - No single server gets overloaded  
✅ **Increase availability** - If one server fails, others continue  
✅ **Enable scalability** - Add more servers as traffic grows  
✅ **Reduce latency** - Route to nearest/fastest server  
✅ **Maintenance** - Take servers offline without downtime  

### Visual Example:

```
Client Requests
      ↓
   Nginx (Load Balancer)
      ↓
   ┌──┴──┬──────┬──────┐
   ↓     ↓      ↓      ↓
Server1 Server2 Server3 Server4
```

---

## 🏗️ Upstream Directive

The `upstream` block defines a group of backend servers.

### Basic Upstream

```nginx
upstream backend {
    server 192.168.1.100:8080;
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Upstream with Different Ports

```nginx
upstream app_servers {
    server localhost:3000;
    server localhost:3001;
    server localhost:3002;
}
```

### Upstream with Domain Names

```nginx
upstream external_apis {
    server api1.example.com;
    server api2.example.com;
    server api3.example.com;
}
```

### Upstream with Unix Sockets

```nginx
upstream php_fpm {
    server unix:/run/php/php7.4-fpm.sock;
    server unix:/run/php/php8.0-fpm.sock;
}
```

---

## 🔄 Load Balancing Algorithms

### 1. Round Robin (Default)

Distributes requests evenly in rotation.

```nginx
upstream backend {
    # Round robin is default (no directive needed)
    server server1.example.com;
    server server2.example.com;
    server server3.example.com;
}
```

**How it works:**
- Request 1 → Server 1
- Request 2 → Server 2
- Request 3 → Server 3
- Request 4 → Server 1
- Request 5 → Server 2
- ...

**Best for:** Servers with equal capacity

---

### 2. Least Connections

Routes to server with fewest active connections.

```nginx
upstream backend {
    least_conn;
    
    server server1.example.com;
    server server2.example.com;
    server server3.example.com;
}
```

**How it works:**
- Server 1: 10 connections
- Server 2: 5 connections ← Next request goes here
- Server 3: 8 connections

**Best for:** Requests with varying processing times

---

### 3. IP Hash

Routes client to same server based on IP address.

```nginx
upstream backend {
    ip_hash;
    
    server server1.example.com;
    server server2.example.com;
    server server3.example.com;
}
```

**How it works:**
- Client IP: 192.168.1.50 → Always routes to Server 2
- Client IP: 192.168.1.51 → Always routes to Server 1
- Client IP: 192.168.1.52 → Always routes to Server 3

**Best for:** Session persistence without cookies

---

### 4. Generic Hash

Hash based on any variable (URL, cookie, etc.).

```nginx
upstream backend {
    hash $request_uri consistent;
    
    server server1.example.com;
    server server2.example.com;
    server server3.example.com;
}
```

**Examples:**

```nginx
# Hash by URI (cache distribution)
upstream cache_servers {
    hash $request_uri consistent;
    server cache1.example.com;
    server cache2.example.com;
}

# Hash by cookie
upstream app_servers {
    hash $cookie_user_id consistent;
    server app1.example.com;
    server app2.example.com;
}

# Hash by custom header
upstream api_servers {
    hash $http_x_user_id consistent;
    server api1.example.com;
    server api2.example.com;
}
```

**Best for:** Consistent routing for caching

---

### 5. Least Time (Commercial Only)

Routes to server with lowest average response time.

```nginx
upstream backend {
    least_time header;  # or: last_byte, header + last_byte
    
    server server1.example.com;
    server server2.example.com;
}
```

**Note:** Available in Nginx Plus only

---

## ⚖️ Weighted Load Balancing

Give servers different weights based on capacity.

### Weight Configuration

```nginx
upstream backend {
    server server1.example.com weight=3;  # Gets 3x traffic
    server server2.example.com weight=2;  # Gets 2x traffic
    server server3.example.com weight=1;  # Gets 1x traffic
}
```

**Traffic distribution:**
- Server 1: 50% (3/6)
- Server 2: 33% (2/6)
- Server 3: 17% (1/6)

### Real-World Example

```nginx
upstream mixed_capacity {
    # Powerful server - 8 cores, 32GB RAM
    server powerful.example.com weight=5;
    
    # Medium servers - 4 cores, 16GB RAM
    server medium1.example.com weight=3;
    server medium2.example.com weight=3;
    
    # Small server - 2 cores, 8GB RAM
    server small.example.com weight=1;
}
```

### Weighted with Algorithm

```nginx
upstream backend {
    least_conn;  # Use least connections with weights
    
    server server1.example.com weight=3;
    server server2.example.com weight=1;
}
```

---

## 🏥 Health Checks

Monitor backend server health and remove failed servers.

### Passive Health Checks (Built-in)

```nginx
upstream backend {
    server server1.example.com max_fails=3 fail_timeout=30s;
    server server2.example.com max_fails=3 fail_timeout=30s;
    server server3.example.com max_fails=3 fail_timeout=30s;
}
```

**Parameters:**
- `max_fails=3` - Mark as down after 3 failed attempts
- `fail_timeout=30s` - Wait 30s before retrying

**How it works:**
1. Request to Server 1 fails
2. Try again, fails (2 failures)
3. Try again, fails (3 failures)
4. Server 1 marked as down for 30 seconds
5. After 30s, Nginx tries Server 1 again

### Advanced Health Check Configuration

```nginx
upstream backend {
    server server1.example.com 
        max_fails=3 
        fail_timeout=30s;
    
    server server2.example.com 
        max_fails=5 
        fail_timeout=60s;
    
    # Backup server (only used when all others fail)
    server backup.example.com backup;
}
```

### Active Health Checks (Nginx Plus)

```nginx
upstream backend {
    zone backend 64k;
    server server1.example.com;
    server server2.example.com;
}

server {
    location / {
        proxy_pass http://backend;
        health_check interval=5s fails=3 passes=2;
    }
}
```

---

## 🎯 Server States and Flags

### Server State Flags

```nginx
upstream backend {
    # Normal server
    server server1.example.com;
    
    # Backup server (only used when primary servers down)
    server backup1.example.com backup;
    
    # Server marked as down (maintenance)
    server server2.example.com down;
    
    # Max concurrent connections limit
    server server3.example.com max_conns=100;
    
    # Slowly ramp up traffic (commercial)
    server server4.example.com slow_start=30s;
}
```

### Complete Example

```nginx
upstream production_backend {
    # Primary servers
    server prod1.example.com weight=5 max_fails=3 fail_timeout=30s;
    server prod2.example.com weight=5 max_fails=3 fail_timeout=30s;
    server prod3.example.com weight=3 max_fails=3 fail_timeout=30s;
    
    # Backup server
    server backup.example.com backup;
    
    # Server in maintenance
    server maint.example.com down;
}
```

---

## 🔐 Session Persistence (Sticky Sessions)

Ensure clients always route to the same server.

### Method 1: IP Hash

```nginx
upstream backend {
    ip_hash;
    
    server server1.example.com;
    server server2.example.com;
    server server3.example.com;
}
```

**Pros:** Simple, no cookies needed  
**Cons:** Problems with proxies/NAT, uneven distribution

### Method 2: Cookie-based (Nginx Plus)

```nginx
upstream backend {
    server server1.example.com;
    server server2.example.com;
    
    sticky cookie srv_id expires=1h domain=.example.com path=/;
}
```

### Method 3: Hash by Session ID

```nginx
upstream backend {
    hash $cookie_sessionid consistent;
    
    server server1.example.com;
    server server2.example.com;
}
```

### Method 4: Custom Header

```nginx
map $cookie_user_pref $backend_server {
    default         backend_default;
    "server1"       backend_server1;
    "server2"       backend_server2;
}

upstream backend_default {
    server server1.example.com;
    server server2.example.com;
}

upstream backend_server1 {
    server server1.example.com;
}

upstream backend_server2 {
    server server2.example.com;
}

server {
    location / {
        proxy_pass http://$backend_server;
    }
}
```

---

## 🌐 Real-World Examples

### Example 1: Web Application with 3 Servers

```nginx
upstream web_app {
    least_conn;
    
    server app1.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server app2.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server app3.example.com:8080 weight=2 max_fails=3 fail_timeout=30s;
    
    # Backup server
    server backup.example.com:8080 backup;
    
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://web_app;
        proxy_http_version 1.1;
        
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
    }
}
```

### Example 2: API Gateway with Microservices

```nginx
# User Service
upstream user_service {
    least_conn;
    server user1.internal:3001 weight=2;
    server user2.internal:3001 weight=2;
    server user3.internal:3001 weight=1;
}

# Order Service
upstream order_service {
    least_conn;
    server order1.internal:3002;
    server order2.internal:3002;
}

# Payment Service
upstream payment_service {
    ip_hash;  # Session persistence for payments
    server payment1.internal:3003 max_fails=1 fail_timeout=10s;
    server payment2.internal:3003 max_fails=1 fail_timeout=10s;
}

server {
    listen 80;
    server_name api.example.com;
    
    location /api/users/ {
        proxy_pass http://user_service/;
        include /etc/nginx/proxy_params;
    }
    
    location /api/orders/ {
        proxy_pass http://order_service/;
        include /etc/nginx/proxy_params;
    }
    
    location /api/payments/ {
        proxy_pass http://payment_service/;
        include /etc/nginx/proxy_params;
    }
}
```

### Example 3: Docker Swarm / Kubernetes

```nginx
upstream docker_app {
    least_conn;
    
    # Docker containers (DNS round-robin)
    server app:8080 max_fails=2 fail_timeout=10s;
    
    # Or multiple replicas
    # server app_1:8080;
    # server app_2:8080;
    # server app_3:8080;
    
    keepalive 16;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://docker_app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
    }
}
```

### Example 4: Content Delivery with Geographic Distribution

```nginx
# East Coast Servers
upstream east_coast {
    server east1.example.com;
    server east2.example.com;
}

# West Coast Servers
upstream west_coast {
    server west1.example.com;
    server west2.example.com;
}

# Europe Servers
upstream europe {
    server eu1.example.com;
    server eu2.example.com;
}

# Map based on GeoIP (requires GeoIP module)
geo $closest_region {
    default         east_coast;
    1.0.0.0/8       west_coast;
    2.0.0.0/8       europe;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://$closest_region;
    }
}
```

---

## 📊 Monitoring and Logging

### Upstream Status (Nginx Plus)

```nginx
server {
    listen 8080;
    
    location /status {
        status;
    }
    
    location /api {
        api write=on;
    }
}
```

### Custom Logging

```nginx
log_format upstreamlog '[$time_local] $remote_addr - $server_name '
                       'to: $upstream_addr: $request '
                       'upstream_response_time $upstream_response_time '
                       'request_time $request_time';

upstream backend {
    server server1.example.com;
    server server2.example.com;
}

server {
    access_log /var/log/nginx/upstream.log upstreamlog;
    
    location / {
        proxy_pass http://backend;
    }
}
```

### Health Check Endpoint

```nginx
upstream backend {
    server server1.example.com;
    server server2.example.com;
}

server {
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
    
    location / {
        proxy_pass http://backend;
    }
}
```

---

## 📝 Exercises

### Exercise 1: Basic Load Balancing

**Task**: Set up load balancing between 3 local servers

```bash
# Create 3 simple Node.js servers
for port in 3001 3002 3003; do
    cat > ~/server-$port.js <<EOF
const http = require('http');
http.createServer((req, res) => {
    res.end('Response from server on port $port\n');
}).listen($port, () => {
    console.log('Server running on port $port');
});
EOF
    node ~/server-$port.js &
done

# Create Nginx config
sudo tee /etc/nginx/sites-available/load-balance > /dev/null <<'EOF'
upstream backend {
    server localhost:3001;
    server localhost:3002;
    server localhost:3003;
}

server {
    listen 80;
    server_name lb.local;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        add_header X-Upstream-Server $upstream_addr;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/load-balance /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test
echo "127.0.0.1 lb.local" | sudo tee -a /etc/hosts
for i in {1..6}; do curl http://lb.local; done
```

### Exercise 2: Weighted Load Balancing

**Task**: Configure different weights based on server capacity

```bash
sudo tee /etc/nginx/sites-available/weighted-lb > /dev/null <<'EOF'
upstream backend {
    server localhost:3001 weight=3;  # Most powerful
    server localhost:3002 weight=2;  # Medium
    server localhost:3003 weight=1;  # Least powerful
}

server {
    listen 80;
    server_name weighted.local;
    
    location / {
        proxy_pass http://backend;
        add_header X-Backend-Server $upstream_addr;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/weighted-lb /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test distribution
echo "127.0.0.1 weighted.local" | sudo tee -a /etc/hosts
for i in {1..12}; do 
    curl -s http://weighted.local | grep -o "port [0-9]*"
done | sort | uniq -c
```

### Exercise 3: Least Connections

**Task**: Use least_conn algorithm

```bash
sudo tee /etc/nginx/sites-available/least-conn-lb > /dev/null <<'EOF'
upstream backend {
    least_conn;
    
    server localhost:3001;
    server localhost:3002;
    server localhost:3003;
}

server {
    listen 80;
    server_name leastconn.local;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/least-conn-lb /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Exercise 4: IP Hash (Session Persistence)

**Task**: Configure sticky sessions with IP hash

```bash
sudo tee /etc/nginx/sites-available/iphash-lb > /dev/null <<'EOF'
upstream backend {
    ip_hash;
    
    server localhost:3001;
    server localhost:3002;
    server localhost:3003;
}

server {
    listen 80;
    server_name iphash.local;
    
    location / {
        proxy_pass http://backend;
        add_header X-Backend-Server $upstream_addr;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/iphash-lb /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test - should always hit same server
echo "127.0.0.1 iphash.local" | sudo tee -a /etc/hosts
for i in {1..5}; do curl http://iphash.local; done
```

### Exercise 5: Health Checks and Backup Server

**Task**: Configure health checks with a backup server

```bash
# Create a backup server
cat > ~/backup-server.js <<'EOF'
const http = require('http');
http.createServer((req, res) => {
    res.end('BACKUP SERVER - All primary servers are down!\n');
}).listen(4000);
EOF

node ~/backup-server.js &

# Configure with health checks
sudo tee /etc/nginx/sites-available/health-lb > /dev/null <<'EOF'
upstream backend {
    server localhost:3001 max_fails=2 fail_timeout=10s;
    server localhost:3002 max_fails=2 fail_timeout=10s;
    server localhost:3003 max_fails=2 fail_timeout=10s;
    
    # Backup server
    server localhost:4000 backup;
}

server {
    listen 80;
    server_name health.local;
    
    location / {
        proxy_pass http://backend;
        proxy_next_upstream error timeout http_502 http_503 http_504;
        add_header X-Backend-Server $upstream_addr;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/health-lb /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# Test - stop primary servers to see backup
echo "127.0.0.1 health.local" | sudo tee -a /etc/hosts
curl http://health.local

# Stop all primary servers
pkill -f "server-300"

# Now should hit backup
curl http://health.local
```

---

## 🔑 Key Takeaways

1. ✅ Load balancing distributes traffic across multiple servers
2. ✅ `upstream` block defines server groups
3. ✅ Round robin is the default algorithm
4. ✅ Use `least_conn` for varying request times
5. ✅ Use `ip_hash` for session persistence
6. ✅ Weight servers based on capacity
7. ✅ Configure health checks with max_fails and fail_timeout
8. ✅ Use backup servers for high availability
9. ✅ Monitor upstream performance with logging
10. ✅ Test failover scenarios before production

---

## 🎯 Algorithm Selection Guide

| Scenario | Algorithm | Reason |
|----------|-----------|--------|
| Equal servers, simple traffic | Round Robin | Default, even distribution |
| Varying request times | Least Connections | Balances actual load |
| Need session persistence | IP Hash | Same client → same server |
| Cache optimization | Hash (URI) | Same content → same cache |
| Different server capacities | Weighted | Match traffic to capacity |
| Geographic distribution | GeoIP + Upstream | Route to nearest region |

---

## 🚨 Common Issues and Solutions

### Issue 1: Uneven Distribution

**Problem:** One server gets more traffic than others

**Solutions:**
```nginx
# Use least_conn instead of round robin
upstream backend {
    least_conn;
    server server1.example.com;
    server server2.example.com;
}

# Or check weights
upstream backend {
    server server1.example.com weight=1;
    server server2.example.com weight=1;
}
```

### Issue 2: Session Loss

**Problem:** Users lose sessions when hitting different servers

**Solutions:**
```nginx
# Use ip_hash
upstream backend {
    ip_hash;
    server server1.example.com;
    server server2.example.com;
}

# Or use shared session storage (Redis, Memcached)
# in your application
```

### Issue 3: Slow Failover

**Problem:** Takes too long to detect failed server

**Solutions:**
```nginx
upstream backend {
    # Reduce fail_timeout
    server server1.example.com max_fails=2 fail_timeout=5s;
    server server2.example.com max_fails=2 fail_timeout=5s;
}
```

---

## 📚 Best Practices

1. **Always define backup servers** for critical applications
2. **Set appropriate max_fails and fail_timeout** values
3. **Use keepalive connections** to backend for better performance
4. **Monitor upstream servers** with proper logging
5. **Test failover scenarios** regularly
6. **Use weights** to match server capacities
7. **Configure health checks** properly
8. **Document your load balancing strategy**
9. **Plan for capacity** - monitor and scale proactively
10. **Use consistent hashing** for caching scenarios

---

## 🚀 Next Steps

Excellent! You now know how to distribute load across multiple servers. Next, we'll secure your setup with SSL/HTTPS.

**Continue to**: [Module 08: SSL/HTTPS](../08-ssl-https/README.md)

---

**Congratulations!** 🎉 You've mastered Nginx load balancing! You can now build highly available and scalable applications.