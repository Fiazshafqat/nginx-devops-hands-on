#  Section 2: NGINX as a Web Server



When NGINX works as a web server, it uses a **server block** to decide how incoming traffic should be handled.


Example configuration:

```
server {
    listen 80;
    server_name mysite.local;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 📖 Configuration Breakdown

| Directive     | Purpose                                                            |
| ------------- | ------------------------------------------------------------------ |
| `listen 80`   | NGINX listens for HTTP traffic on port 80                          |
| `server_name` | Defines the domain or hostname                                     |
| `root`        | Location where website files are stored                            |
| `index`       | Default file served when accessing the site                        |
| `try_files`   | Checks if the requested file exists, otherwise returns a 404 error |

---

## Default Web Root

```bash
/var/www/html
```

This is the default directory where NGINX looks for website files on Ubuntu/Linux systems.

---

## Simple Demo

Create a test HTML page:

```bash
echo "<h1>Hello from NGINX 🚀</h1>" | sudo tee /var/www/html/index.html
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

Open in browser:

```text
http://localhost
```

---

## Common Troubleshooting

### ❌ 403 Forbidden

NGINX does not have permission to read the files.

Fix permissions:

```bash
sudo chmod -R 755 /var/www/html
sudo chown -R www-data:www-data /var/www/html
```

---

### Changes Not Showing

Always test the configuration before reloading NGINX:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

---

## Summary

* NGINX can efficiently serve static websites.
* The `root` directive defines where website files are stored.
* `try_files` helps NGINX safely handle missing files.
* Always test configuration changes before reloading NGINX.
