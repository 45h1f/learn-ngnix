# Module 09: Caching 💾

## 📖 What You'll Learn

- Understanding caching concepts
- Proxy caching configuration
- FastCGI caching for PHP
- Micro-caching strategies
- Cache keys and zones
- Cache bypass and purging
- Cache performance optimization
- Real-world caching scenarios

---

## 🎯 What is Caching?

**Caching** stores responses from backend servers to serve future requests faster without hitting the backend.

### Benefits of Caching

✅ **Faster Response Times** - Serve from memory/disk instead of backend  
✅ **Reduced Backend Load** - Fewer requests to application servers  
✅ **Better Scalability** - Handle more traffic with same resources  
✅ **Cost Savings** - Less server infrastructure needed  
✅ **Improved Reliability** - Serve stale content if backend fails  

### Cache Flow

```
Without Cache:
Client → Nginx → Backend → Database
                  ↓
         (Every request hits backend)

With Cache:
Client → Nginx → [Cache Hit] → Return cached response
              → [Cache Miss] → Backend → Cache + Return
```

---

## 🔧 Proxy Cache Configuration

### Basic Proxy Cache Setup

```nginx
# Define cache path
http {
    proxy_cache_path /var/cache/nginx/proxy
                     levels=1:2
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
        
        # Cache for 10 minutes
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        
        # Show cache status
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

### Cache Path Parameters Explained

```nginx
proxy_cache_path /var/cache/nginx/proxy  # Directory for cache
    levels=1:2                            # Directory hierarchy (1 char / 2 chars)
    keys_zone=my_cache:10m                # Shared memory zone name:size
    max_size=1g                           # Maximum cache size
    inactive=60m                          # Remove if not accessed in 60 min
    use_temp_path=off;                    # Write directly to cache path
```

**Directory Structure Example:**
```
/var/cache/nginx/proxy/
├── a/
│   └── 2f/
│       └── 3a2f8b9... (cached file)
├── b/
│   └── 1c/
│       └── 4b1c3d2... (cached file)
```

---

## 🔑 Cache Keys

The cache key determines what makes a request unique.

### Default Cache Key

```nginx
# Default key (method + host + uri)
proxy_cache_key "$scheme$request_method$host$request_uri";
```

### Custom Cache Keys

```nginx
# Include query parameters
proxy_cache_key "$scheme$request_method$host$request_uri$is_args$args";

# Include cookie
proxy_cache_key "$scheme$request_method$host$request_uri$cookie_user";

# Include custom header
proxy_cache_key "$scheme$request_method$host$request_uri$http_x_custom_id";

# Cache per user
proxy_cache_key "$scheme$request_method$host$request_uri$http_authorization";
```

### Cache Key Examples

```nginx
# Example 1: Cache API responses by endpoint
location /api/ {
    proxy_cache api_cache;
    proxy_cache_key "$request_uri";
    proxy_pass http://api_backend;
}

# Example 2: Cache by user session
location / {
    proxy_cache user_cache;
    proxy_cache_key "$request_uri$cookie_sessionid";
    proxy_pass http://backend;
}

# Example 3: Cache with device type
map $http_user_agent $device_type {
    default desktop;
    ~*mobile mobile;
    ~*tablet tablet;
}

location / {
    proxy_cache device_cache;
    proxy_cache_key "$request_uri$device_type";
    proxy_pass http://backend;
}
```

---

## ⏱️ Cache Validity

Control how long responses are cached.

### Basic Cache Validity

```nginx
location / {
    proxy_cache my_cache;
    proxy_pass http://backend;
    
    # Cache by status code
    proxy_cache_valid 200 302 10m;    # Success - 10 minutes
    proxy_cache_valid 301 1h;         # Permanent redirect - 1 hour
    proxy_cache_valid 404 1m;         # Not found - 1 minute
    proxy_cache_valid any 5m;         # Everything else - 5 minutes
}
```

### Cache Based on Response Headers

```nginx
location / {
    proxy_cache my_cache;
    proxy_pass http://backend;
    
    # Respect backend cache headers
    proxy_cache_valid 200 10m;
    
    # Use Cache-Control from backend
    proxy_cache_revalidate on;
    
    # Ignore certain headers
    proxy_ignore_headers Cache-Control;
    proxy_ignore_headers Set-Cookie;
}
```

### Dynamic Cache Times

```nginx
map $request_uri $cache_time {
    default 10m;
    ~*\.(jpg|jpeg|png|gif)$ 1y;
    ~*\.(css|js)$ 1M;
    ~/api/dynamic/ 1m;
    ~/api/static/ 1h;
}

location / {
    proxy_cache my_cache;
    proxy_cache_valid 200 $cache_time;
    proxy_pass http://backend;
}
```

---

## 🚫 Cache Bypass and Exclusions

Control when to skip the cache.

### Cache Bypass Conditions

```nginx
# Skip cache for logged-in users
map $cookie_session $skip_cache {
    default 0;
    ~.+ 1;  # If cookie exists, skip cache
}

# Skip cache for POST requests
map $request_method $skip_cache_method {
    default 0;
    POST 1;
    PUT 1;
    DELETE 1;
}

server {
    location / {
        proxy_cache my_cache;
        proxy_cache_bypass $skip_cache $skip_cache_method;
        proxy_no_cache $skip_cache;
        proxy_pass http://backend;
    }
}
```

### Advanced Cache Bypass

```nginx
# Multiple bypass conditions
map $request_uri $skip_cache_uri {
    default 0;
    ~*/admin/ 1;
    ~*/api/realtime/ 1;
    ~*/checkout/ 1;
}

map $http_cookie $skip_cache_cookie {
    default 0;
    ~*wordpress_logged_in 1;
    ~*wordpress_sec 1;
    ~*comment_author 1;
}

location / {
    proxy_cache my_cache;
    
    # Bypass if any condition is true
    proxy_cache_bypass $skip_cache_uri $skip_cache_cookie $arg_nocache;
    proxy_no_cache $skip_cache_uri $skip_cache_cookie;
    
    proxy_pass http://backend;
}
```

### Cache Methods

```nginx
location / {
    proxy_cache my_cache;
    
    # Only cache GET and HEAD requests
    proxy_cache_methods GET HEAD;
    
    proxy_pass http://backend;
}
```

---

## 🗑️ Cache Purging

Remove cached content manually.

### Basic Cache Purge

```nginx
# Cache purge configuration
location ~ /purge(/.*) {
    # Restrict access
    allow 127.0.0.1;
    allow 10.0.0.0/8;
    deny all;
    
    # Purge cache
    proxy_cache_purge my_cache "$scheme$request_method$host$1";
}

# Usage:
# curl http://localhost/purge/api/users
# Purges: http://localhost/api/users
```

### Advanced Purge with Authentication

```nginx
location ~ /cache-purge(/.*) {
    # IP whitelist
    allow 192.168.1.0/24;
    deny all;
    
    # Basic auth
    auth_basic "Cache Purge";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    # Purge
    proxy_cache_purge my_cache "$scheme$request_method$host$1";
}
```

### Wildcard Purge (Nginx Plus)

```nginx
# Purge all cached files matching pattern
location ~ /purge-all {
    allow 127.0.0.1;
    deny all;
    
    proxy_cache_purge my_cache "*";
}
```

---

## 🚀 Cache Optimization

Improve cache performance and efficiency.

### Use Stale Cache

```nginx
location / {
    proxy_cache my_cache;
    proxy_pass http://backend;
    
    # Serve stale content if backend is down
    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    
    # Update cache in background
    proxy_cache_background_update on;
    
    # Lock multiple requests for same resource
    proxy_cache_lock on;
    proxy_cache_lock_timeout 5s;
}
```

### Cache Revalidation

```nginx
location / {
    proxy_cache my_cache;
    proxy_pass http://backend;
    
    # Revalidate with If-Modified-Since
    proxy_cache_revalidate on;
    
    # Minimum uses before caching
    proxy_cache_min_uses 3;
}
```

### Cache Headers

```nginx
location / {
    proxy_cache my_cache;
    proxy_pass http://backend;
    
    # Add cache status headers
    add_header X-Cache-Status $upstream_cache_status;
    add_header X-Cache-Key $scheme$request_method$host$request_uri;
    
    # Hide backend headers
    proxy_hide_header Set-Cookie;
    proxy_hide_header X-Powered-By;
    
    # Add cache control
    add_header Cache-Control "public, max-age=600";
}
```

---

## 📝 FastCGI Caching (PHP)

Cache PHP responses.

### Basic FastCGI Cache

```nginx
# Define cache path
fastcgi_cache_path /var/cache/nginx/fastcgi
                   levels=1:2
                   keys_zone=php_cache:10m
                   max_size=1g
                   inactive=60m;

# Cache bypass conditions
map $request_uri $skip_cache {
    default 0;
    ~*/wp-admin/ 1;
    ~*/wp-login.php 1;
}

map $request_method $skip_cache_method {
    default 0;
    POST 1;
}

server {
    listen 80;
    server_name example.com;
    root /var/www/html;
    
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        
        # FastCGI cache
        fastcgi_cache php_cache;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $skip_cache $skip_cache_method;
        fastcgi_no_cache $skip_cache;
        
        # Cache status
        add_header X-FastCGI-Cache $upstream_cache_status;
    }
}
```

### WordPress FastCGI Cache

```nginx
fastcgi_cache_path /var/cache/nginx/wordpress
                   levels=1:2
                   keys_zone=wordpress:100m
                   max_size=1g
                   inactive=60m;

# Skip cache conditions
map $request_method $skip_cache {
    default 0;
    POST 1;
}

map $request_uri $skip_cache {
    default 0;
    ~*/wp-admin/ 1;
    ~*/wp-json/ 1;
    ~/wp-.*.php 1;
    ~/xmlrpc.php 1;
}

map $http_cookie $skip_cache {
    default 0;
    ~*wordpress_logged_in 1;
    ~*comment_author 1;
}

server {
    listen 80;
    server_name wordpress.com;
    root /var/www/wordpress;
    
    index index.php;
    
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
}
```

---

## ⚡ Micro-Caching

Cache for very short periods (1-2 seconds) for high-traffic dynamic sites.

### Micro-Cache Configuration

```nginx
proxy_cache_path /var/cache/nginx/micro
                 levels=1:2
                 keys_zone=micro_cache:10m
                 max_size=1g
                 inactive=1m;

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_cache micro_cache;
        proxy_pass http://backend;
        
        # Cache for only 1 second
        proxy_cache_valid 200 1s;
        
        # Serve stale while updating
        proxy_cache_use_stale updating;
        proxy_cache_background_update on;
        
        # Lock to prevent cache stampede
        proxy_cache_lock on;
        
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

### Benefits of Micro-Caching

- Protects against traffic spikes
- Reduces database load significantly
- Nearly real-time content
- Prevents cache stampede

---

## 🎯 Complete Caching Example

### Production-Ready Cache Setup

```nginx
# /etc/nginx/nginx.conf

http {
    # Proxy cache
    proxy_cache_path /var/cache/nginx/proxy
                     levels=1:2
                     keys_zone=proxy_cache:100m
                     max_size=10g
                     inactive=60m
                     use_temp_path=off;
    
    # FastCGI cache
    fastcgi_cache_path /var/cache/nginx/fastcgi
                       levels=1:2
                       keys_zone=fastcgi_cache:100m
                       max_size=5g
                       inactive=60m;
    
    # Micro cache
    proxy_cache_path /var/cache/nginx/micro
                     levels=1:2
                     keys_zone=micro_cache:10m
                     max_size=1g
                     inactive=1m;
    
    # Cache bypass maps
    map $request_method $no_cache_method {
        default 0;
        POST 1;
        PUT 1;
        DELETE 1;
    }
    
    map $request_uri $no_cache_uri {
        default 0;
        ~*/admin/ 1;
        ~*/api/realtime/ 1;
    }
    
    map $http_cookie $no_cache_cookie {
        default 0;
        ~*session 1;
        ~*logged_in 1;
    }
    
    # Upstream
    upstream backend {
        server app1:8080;
        server app2:8080;
        keepalive 32;
    }
    
    server {
        listen 443 ssl http2;
        server_name example.com;
        
        ssl_certificate /etc/ssl/cert.pem;
        ssl_certificate_key /etc/ssl/key.pem;
        
        # Static files - long cache
        location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2)$ {
            root /var/www/static;
            expires 1y;
            add_header Cache-Control "public, immutable";
            access_log off;
        }
        
        # API - micro cache
        location /api/ {
            proxy_cache micro_cache;
            proxy_cache_valid 200 1s;
            proxy_cache_use_stale updating;
            proxy_cache_background_update on;
            proxy_cache_lock on;
            proxy_cache_bypass $no_cache_method;
            
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            
            add_header X-Cache-Status $upstream_cache_status;
        }
        
        # Dynamic content - standard cache
        location / {
            proxy_cache proxy_cache;
            proxy_cache_valid 200 10m;
            proxy_cache_valid 404 1m;
            proxy_cache_bypass $no_cache_method $no_cache_uri $no_cache_cookie;
            proxy_no_cache $no_cache_uri $no_cache_cookie;
            
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
            proxy_cache_background_update on;
            proxy_cache_lock on;
            proxy_cache_revalidate on;
            
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            
            add_header X-Cache-Status $upstream_cache_status;
        }
        
        # Cache purge endpoint
        location ~ /cache-purge(/.*) {
            allow 127.0.0.1;
            allow 10.0.0.0/8;
            deny all;
            
            proxy_cache_purge proxy_cache "$scheme$request_method$host$1";
        }
    }
}
```

---

## 📝 Exercises

### Exercise 1: Basic Proxy Cache

**Task**: Set up basic proxy caching

```bash
# Create cache directory
sudo mkdir -p /var/cache/nginx/exercise
sudo chown www-data:www-data /var/cache/nginx/exercise

# Create backend server (Node.js)
cat > ~/backend.js <<'EOF'
const http = require('http');
http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end(`Response at ${new Date().toISOString()}\n`);
}).listen(3000);
EOF

node ~/backend.js &

# Create Nginx config
sudo tee /etc/nginx/sites-available/cache-exercise <<'EOF'
proxy_cache_path /var/cache/nginx/exercise levels=1:2 keys_zone=ex_cache:10m max_size=100m;

server {
    listen 80;
    server_name cache.local;
    
    location / {
        proxy_cache ex_cache;
        proxy_cache_valid 200 30s;
        proxy_pass http://localhost:3000;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/cache-exercise /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

# Test
echo "127.0.0.1 cache.local" | sudo tee -a /etc/hosts
curl -I http://cache.local  # First request - MISS
sleep 1
curl -I http://cache.local  # Second request - HIT
```

### Exercise 2: Cache Bypass

**Task**: Implement cache bypass for specific conditions

```nginx
map $arg_nocache $bypass_cache {
    default 0;
    1 1;
}

server {
    listen 80;
    server_name bypass.local;
    
    location / {
        proxy_cache ex_cache;
        proxy_cache_valid 200 60s;
        proxy_cache_bypass $bypass_cache;
        proxy_no_cache $bypass_cache;
        proxy_pass http://localhost:3000;
        add_header X-Cache-Status $upstream_cache_status;
    }
}

# Test
# curl http://bypass.local           # Cached
# curl http://bypass.local?nocache=1 # Bypass cache
```

### Exercise 3: FastCGI Cache

**Task**: Set up PHP FastCGI caching

```nginx
fastcgi_cache_path /var/cache/nginx/php levels=1:2 keys_zone=php:10m;

server {
    listen 80;
    server_name php.local;
    root /var/www/php;
    
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        
        fastcgi_cache php;
        fastcgi_cache_valid 200 10m;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

---

## 🔑 Key Takeaways

1. ✅ Caching dramatically improves performance
2. ✅ Proxy cache for reverse proxy scenarios
3. ✅ FastCGI cache for PHP applications
4. ✅ Micro-caching protects against traffic spikes
5. ✅ Use cache keys to control uniqueness
6. ✅ Implement cache bypass for dynamic content
7. ✅ Serve stale content when backend fails
8. ✅ Monitor with X-Cache-Status header
9. ✅ Purge cache when content updates
10. ✅ Test cache effectiveness regularly

---

## 📊 Cache Status Values

- **MISS** - Response not in cache, fetched from backend
- **HIT** - Response served from cache
- **EXPIRED** - Cached response expired, fetching new
- **STALE** - Serving stale cached response
- **UPDATING** - Cache being updated in background
- **REVALIDATED** - Cache validated and still fresh
- **BYPASS** - Cache bypassed due to conditions

---

## 🎯 Best Practices

1. **Start conservative** - Short cache times initially
2. **Monitor cache hit ratio** - Aim for 80%+
3. **Use appropriate cache keys** - Balance uniqueness vs hit rate
4. **Implement cache bypass** - For authenticated users
5. **Set up cache purging** - For content updates
6. **Use stale cache** - For reliability
7. **Size cache appropriately** - Monitor disk usage
8. **Cache at multiple layers** - Browser + CDN + Nginx + App
9. **Test thoroughly** - Verify cache behavior
10. **Document strategy** - Cache rules and TTLs

---

## 🚀 Next Steps

Great! You now understand Nginx caching. Next, we'll learn about security features.

**Continue to**: [Module 10: Security](../10-security/README.md)

---

**Congratulations!** 🎉 You've mastered Nginx caching! You can now dramatically improve your application's performance.