# Module 13: Advanced Topics 🎓

This module is covered in detail in the consolidated guide.

**Please refer to**: [Module 12-14 Consolidated Guide](../12-logging-monitoring/README.md#module-13-advanced-topics-)

## Topics Covered

- **Rewrite Rules** - URL manipulation and redirects
- **Maps** - Complex conditional logic
- **Variables** - Built-in and custom variables
- **Stream Module** - TCP/UDP load balancing
- **GeoIP** - Geographic routing
- **Embedded Lua** - OpenResty integration
- **Custom Modules** - Extending Nginx

## Quick Examples

### Rewrite Rules
```nginx
# Basic rewrite
rewrite ^/old$ /new permanent;

# With capture groups
rewrite ^/user/(\w+)$ /profile.php?user=$1 last;
```

### Maps
```nginx
map $http_user_agent $device_type {
    default desktop;
    ~*mobile mobile;
    ~*tablet tablet;
}
```

### Stream Module
```nginx
stream {
    upstream mysql_backend {
        server db1.example.com:3306;
        server db2.example.com:3306;
    }
    
    server {
        listen 3306;
        proxy_pass mysql_backend;
    }
}
```

---

**For complete details, exercises, and examples:**

👉 **[Go to Module 12-14 Consolidated Guide](../12-logging-monitoring/README.md)**

---

**Continue to**: [Module 14: Real-World Projects](../14-real-world-projects/README.md)