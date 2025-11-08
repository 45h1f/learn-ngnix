# Module 11: Performance Tuning ⚡

## 📖 What You'll Learn

- Worker processes and connections optimization
- Buffer size tuning
- Keepalive connections
- Gzip and Brotli compression
- Static file optimization
- TCP optimizations
- Open file cache
- Performance monitoring
- Benchmarking and testing

---

## 🎯 Why Performance Tuning Matters

**Poor performance costs money:**
- Lost customers (slow sites lose visitors)
- Higher infrastructure costs
- Poor search engine rankings
- Reduced user satisfaction

**Well-tuned Nginx can:**
- Handle 10,000+ concurrent connections
- Serve content in milliseconds
- Reduce server costs by 50%+
- Improve user experience dramatically

---

## 👷 Worker Process Configuration

### Understanding Workers

```nginx
# Main context
user nginx;
worker_processes auto;  # One per CPU core (recommended)
worker_rlimit_nofile 65535;  # Max open files per worker

events {
    worker_connections 4096;  # Max connections per worker
    use epoll;  # Linux (auto-detected)
    multi_accept on;  # Accept multiple connections at once
}
```

### Calculate Maximum Connections

```
Max Connections = worker_processes × worker_connections
Example: 4 cores × 4096 = 16,384 concurrent connections
```

### Worker Configuration Examples

```nginx
# Small server (1-2 cores)
worker_processes 2;
worker_connections 1024;

# Medium server (4 cores)
worker_processes 4;
worker_connections 2048;

# Large server (8+ cores)
worker_processes auto;
worker_connections 4096;

# High-traffic server
worker_processes auto;
worker_connections 8192;
worker_rlimit_nofile 100000;
```

### CPU Affinity

```nginx
# Bind workers to specific CPU cores
worker_processes 4;
worker_cpu_affinity 0001 0010 0100 1000;

# Auto assignment
worker_cpu_affinity auto;
```

---

## 📦 Buffer Optimization

### Client Buffer Settings

```nginx
http {
    # Client body buffer (POST data)
    client_body_buffer_size 128k;
    client_max_body_size 50m;
    
    # Client header buffer
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    
    # Output buffers
    output_buffers 2 32k;
    postpone_output 1460;
}
```

### Proxy Buffer Settings

```nginx
location / {
    proxy_pass http://backend;
    
    # Proxy buffering
    proxy_buffering on;
    proxy_buffer_size 4k;
    proxy_buffers 8 4k;
    proxy_busy_buffers_size 8k;
    
    # Temp file settings
    proxy_max_temp_file_size 1024m;
    proxy_temp_file_write_size 8k;
}
```

### FastCGI Buffer Settings

```nginx
location ~ \.php$ {
    fastcgi_pass unix:/run/php/php-fpm.sock;
    
    # FastCGI buffers
    fastcgi_buffering on;
    fastcgi_buffer_size 4k;
    fastcgi_buffers 8 4k;
    fastcgi_busy_buffers_size 8k;
}
```

### Optimal Buffer Sizes

```nginx
# For typical web applications
http {
    client_body_buffer_size 128k;
    client_max_body_size 10m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    
    proxy_buffer_size 4k;
    proxy_buffers 8 4k;
    proxy_busy_buffers_size 16k;
}

# For large file uploads
http {
    client_body_buffer_size 1m;
    client_max_body_size 100m;
}

# For API servers (small responses)
http {
    proxy_buffer_size 4k;
    proxy_buffers 4 4k;
}
```

---

## 🔄 Keepalive Connections

### Client Keepalive

```nginx
http {
    # How long to keep client connections open
    keepalive_timeout 65;
    
    # Max requests per connection
    keepalive_requests 100;
    
    # Disable keepalive for old browsers
    keepalive_disable msie6;
}
```

### Upstream Keepalive

```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    
    # Keepalive connections to backend
    keepalive 32;  # Connection pool size
    keepalive_requests 100;
    keepalive_timeout 60s;
}

server {
    location / {
        proxy_pass http://backend;
        
        # Enable HTTP/1.1 keepalive
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

### Keepalive Best Practices

```nginx
# Production configuration
http {
    # Client keepalive
    keepalive_timeout 65;
    keepalive_requests 100;
    
    upstream app_servers {
        server app1:8080;
        server app2:8080;
        server app3:8080;
        
        # Backend keepalive
        keepalive 64;
        keepalive_requests 100;
        keepalive_timeout 60s;
    }
    
    server {
        location / {
            proxy_pass http://app_servers;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
        }
    }
}
```

---

## 🗜️ Compression

### Gzip Compression

```nginx
http {
    # Enable gzip
    gzip on;
    
    # Compression level (1-9, 6 is optimal)
    gzip_comp_level 6;
    
    # Minimum file size to compress
    gzip_min_length 1000;
    
    # Compress for all proxied requests
    gzip_proxied any;
    
    # Add Vary header
    gzip_vary on;
    
    # Disable for old IE
    gzip_disable "msie6";
    
    # MIME types to compress
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml
        font/truetype
        font/opentype
        application/vnd.ms-fontobject;
}
```

### Gzip Static Module

```nginx
# Serve pre-compressed files if they exist
location / {
    gzip_static on;
    root /var/www/html;
}

# Pre-compress files:
# find /var/www/html -name "*.css" -exec gzip -k {} \;
# find /var/www/html -name "*.js" -exec gzip -k {} \;
# Creates: style.css.gz, script.js.gz
```

### Brotli Compression (Better than Gzip)

```nginx
# Install: apt install libnginx-mod-http-brotli-filter

http {
    # Enable brotli
    brotli on;
    brotli_comp_level 6;
    brotli_min_length 1000;
    
    brotli_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        image/svg+xml;
    
    # Serve pre-compressed brotli files
    brotli_static on;
}
```

---

## 📁 Static File Optimization

### Sendfile and TCP Optimizations

```nginx
http {
    # Efficient file sending
    sendfile on;
    sendfile_max_chunk 1m;
    
    # Send headers in one packet
    tcp_nopush on;
    
    # Don't buffer data sends
    tcp_nodelay on;
}
```

### Open File Cache

```nginx
http {
    # Cache file metadata
    open_file_cache max=10000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
}
```

**Parameters explained:**
- `max=10000` - Cache up to 10,000 files
- `inactive=20s` - Remove from cache if not accessed in 20s
- `valid=30s` - Check if file changed every 30s
- `min_uses=2` - Cache file after 2 accesses
- `errors=on` - Cache file not found errors

### Complete Static File Configuration

```nginx
server {
    listen 80;
    server_name static.example.com;
    root /var/www/static;
    
    # File cache
    open_file_cache max=10000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    
    # Images and media
    location ~* \.(jpg|jpeg|png|gif|ico|svg|webp|mp4|webm)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
        
        # Serve pre-compressed if available
        gzip_static on;
        brotli_static on;
    }
    
    # CSS and JavaScript
    location ~* \.(css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
        
        gzip_static on;
        brotli_static on;
    }
    
    # Fonts
    location ~* \.(woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header Access-Control-Allow-Origin "*";
        access_log off;
    }
    
    # HTML
    location ~* \.(html|htm)$ {
        expires 1h;
        add_header Cache-Control "public, must-revalidate";
    }
}
```

---

## ⏱️ Timeout Configuration

```nginx
http {
    # Client timeouts
    client_body_timeout 12s;
    client_header_timeout 12s;
    send_timeout 10s;
    
    # Keepalive timeout
    keepalive_timeout 65s;
    
    # Resolver timeout
    resolver_timeout 5s;
}

server {
    location / {
        # Proxy timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        proxy_pass http://backend;
    }
}
```

---

## 🎯 Complete Performance Configuration

```nginx
# /etc/nginx/nginx.conf

user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    # MIME types
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" rt=$request_time';
    
    access_log /var/log/nginx/access.log main buffer=32k;
    
    # Client settings
    client_body_buffer_size 128k;
    client_max_body_size 50m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    client_body_timeout 12s;
    client_header_timeout 12s;
    
    # Keepalive
    keepalive_timeout 65s;
    keepalive_requests 100;
    
    # TCP optimizations
    sendfile on;
    sendfile_max_chunk 1m;
    tcp_nopush on;
    tcp_nodelay on;
    
    # Timeouts
    send_timeout 10s;
    reset_timedout_connection on;
    
    # File cache
    open_file_cache max=10000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    # Gzip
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
    
    # Proxy settings
    proxy_buffering on;
    proxy_buffer_size 4k;
    proxy_buffers 8 4k;
    proxy_busy_buffers_size 16k;
    proxy_connect_timeout 60s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
    
    # Hash sizes
    types_hash_max_size 2048;
    server_names_hash_bucket_size 64;
    
    # Hide version
    server_tokens off;
    
    # Include configs
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

---

## 📊 Performance Monitoring

### Access Log with Timing

```nginx
log_format performance '$remote_addr - $remote_user [$time_local] '
                       '"$request" $status $body_bytes_sent '
                       'rt=$request_time uct="$upstream_connect_time" '
                       'uht="$upstream_header_time" urt="$upstream_response_time"';

server {
    access_log /var/log/nginx/performance.log performance;
}
```

### Stub Status Module

```nginx
# Compile with --with-http_stub_status_module

server {
    listen 8080;
    server_name localhost;
    
    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}

# Access: curl http://localhost:8080/nginx_status
# Output:
# Active connections: 291
# server accepts handled requests
#  16630948 16630948 31070465
# Reading: 6 Writing: 179 Waiting: 106
```

---

## 🧪 Performance Testing

### Using Apache Bench

```bash
# Test with 1000 requests, 10 concurrent
ab -n 1000 -c 10 http://example.com/

# With keepalive
ab -n 1000 -c 10 -k http://example.com/

# POST requests
ab -n 100 -c 10 -p data.json -T application/json http://example.com/api/
```

### Using wrk

```bash
# Install wrk
sudo apt install wrk

# Test for 30 seconds, 12 threads, 400 connections
wrk -t12 -c400 -d30s http://example.com/

# With custom script
wrk -t4 -c100 -d10s --latency http://example.com/
```

### Using siege

```bash
# Install siege
sudo apt install siege

# Test with 25 concurrent users for 1 minute
siege -c25 -t1M http://example.com/

# From URLs file
siege -c50 -t2M -f urls.txt
```

---

## 📝 Exercises

### Exercise 1: Optimize Worker Configuration

```nginx
# Calculate optimal settings for your server
# Check CPU cores:
nproc

# Configure workers
worker_processes auto;  # Or specific number
worker_connections 2048;

# Test under load
ab -n 10000 -c 100 http://localhost/
```

### Exercise 2: Enable Compression

```nginx
http {
    gzip on;
    gzip_comp_level 6;
    gzip_types text/css application/javascript;
    
    server {
        listen 80;
        root /var/www/html;
        
        location / {
            # Test compression
            return 200 "Test compression with large text...";
            add_header Content-Type text/plain;
        }
    }
}

# Test:
# curl -H "Accept-Encoding: gzip" -I http://localhost/
# Should see: Content-Encoding: gzip
```

### Exercise 3: Configure File Cache

```nginx
http {
    open_file_cache max=1000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    
    server {
        listen 80;
        root /var/www/html;
        
        location ~* \.(jpg|css|js)$ {
            expires 1y;
            access_log off;
        }
    }
}
```

---

## 🔑 Key Takeaways

1. ✅ Set worker_processes = CPU cores
2. ✅ Tune buffer sizes for your workload
3. ✅ Enable keepalive for persistent connections
4. ✅ Use gzip/brotli compression
5. ✅ Configure sendfile and TCP optimizations
6. ✅ Enable open file cache for static files
7. ✅ Set appropriate timeouts
8. ✅ Monitor performance metrics
9. ✅ Benchmark before and after changes
10. ✅ Test under realistic load

---

## 📊 Performance Checklist

- [ ] Workers = CPU cores
- [ ] Worker connections ≥ 2048
- [ ] Buffers tuned appropriately
- [ ] Keepalive enabled
- [ ] Gzip compression on
- [ ] Sendfile enabled
- [ ] TCP optimizations set
- [ ] Open file cache configured
- [ ] Static files cached long-term
- [ ] Timeouts optimized
- [ ] Logging optimized
- [ ] Performance monitoring enabled
- [ ] Load tested
- [ ] Bottlenecks identified

---

## 🎯 Performance Tips

1. **Start with defaults, then optimize**
2. **Measure before and after changes**
3. **One change at a time**
4. **Test under realistic load**
5. **Monitor in production**
6. **Keep logs for analysis**
7. **Use CDN for static assets**
8. **Enable HTTP/2**
9. **Optimize backend first**
10. **Cache aggressively**

---

## 🚀 Next Steps

Excellent! Your Nginx is now optimized for performance. Next, learn about logging and monitoring.

**Continue to**: [Module 12: Logging & Monitoring](../12-logging-monitoring/README.md)

---

**Congratulations!** 🎉 You've mastered Nginx performance tuning! Your server can now handle high traffic efficiently.