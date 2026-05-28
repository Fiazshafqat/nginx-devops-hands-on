
## Section 1: What is NGINX?

NGINX (pronounced *"engine-x"*) is a free, open-source web server built for speed and efficiency. It is better known as:

- A **reverse proxy** — sits in front of your backend apps and forwards traffic to them
- A **load balancer** — splits traffic across multiple servers
- An **HTTP cache** — stores responses to reduce backend load
- An **SSL termination point** — handles HTTPS so your backend doesn't have to

NGINX uses an **event-driven, asynchronous architecture** — meaning it can handle thousands of simultaneous connections using very little memory. This is why it is the go-to choice for high-traffic production environments.

---

## Common DevOps Use Cases

| Use Case | What it means in practice |
|---|---|
| **Web server** | Serve built React, Angular, or as static files |
| **Reverse proxy** | Forward `http://yourdomain.com` traffic to `localhost:3000` (Node.js, Python, etc.) |
| **Load balancer** | Distribute traffic across 3 app instances to avoid overload |
| **SSL termination** | Handle HTTPS at the NGINX level; backends only deal with plain HTTP internally |
| **Caching** | Cache upstream responses to reduce database or API hits |
| **Kubernetes Ingress** | Route traffic inside a K8s cluster using the NGINX Ingress Controller |
| **Rate limiting** | Throttle requests to protect APIs from abuse or DDoS attempts |

---

## Installation

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install nginx -y
```

Start and enable on boot:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Check it is running:

```bash
sudo systemctl status nginx
```

Visit `http://localhost` — you should see the NGINX welcome page.

---

### RHEL / CentOS

```bash
sudo yum install epel-release -y
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

---

### Docker (recommended for DevOps practice)

No installation needed on the host. Just run:

```bash
docker run --name nginx-demo -p 8080:80 -d nginx
```

Visit `http://localhost:8080` — welcome page appears immediately.

> Docker is the fastest way to experiment with NGINX configs without touching your host system.

---

## Important File Locations

These paths apply to Ubuntu/Debian Linux installations:

| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main config file — global settings live here |
| `/etc/nginx/sites-available/` | Store all your virtual host (site) configs here |
| `/etc/nginx/sites-enabled/` | Symlink active configs here from `sites-available` |
| `/var/www/html` | Default web root — put your static files here |
| `/var/log/nginx/access.log` | Every incoming request is logged here |
| `/var/log/nginx/error.log` | NGINX errors and warnings |

**How `sites-available` and `sites-enabled` work:**

```bash
# Create config
sudo nano /etc/nginx/sites-available/myapp

# Enable it by symlinking
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/

# Test config syntax before reloading
sudo nginx -t

# Reload NGINX to apply changes (no downtime)
sudo systemctl reload nginx
```

> This pattern lets you keep configs for multiple sites ready without all of them being active at the same time.

---

## Quick Demo with Docker


**Step 1 — Start the NGINX container:**

```bash
docker run --name nginx-demo -p 8080:80 -d nginx
```

**Step 2 — Visit in browser:**

```
http://localhost:8080
```

You should see the **Welcome to nginx!** page.


```

---

## Summary

| Concept | Key takeaway |
|---|---|
| What NGINX is | High-performance web server, reverse proxy, load balancer, and more |
| Why DevOps use it | Lightweight, fast, easy to automate, Docker/K8s friendly |
| How to install | `apt install nginx` or `docker run nginx` |
| Config location | `/etc/nginx/sites-available/` on Ubuntu |
| After every config change | Always run `sudo nginx -t` then `sudo systemctl reload nginx` |

---
