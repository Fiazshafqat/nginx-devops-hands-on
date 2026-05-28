# Section 3: NGINX as a Reverse Proxy


Learn how to use NGINX as a reverse proxy to securely forward client requests to backend applications such as Node.js, Python, Java, or Flask apps.

---

## Why Use a Reverse Proxy?

Instead of exposing backend applications directly to the internet on ports like:

```text id="v2g9s9"
3000, 5000, 8000
```

NGINX handles public traffic on standard ports:

```text id="59mgd4"
80 (HTTP)
443 (HTTPS)
```

and safely forwards requests to internal backend services.

---

## Benefits of Using NGINX as a Reverse Proxy

* Improves security by hiding backend services
* Handles HTTPS/SSL termination
* Centralizes traffic management
* Supports load balancing and caching
* Makes backend applications easier to scale

---

## Reverse Proxy Configuration

```nginx id="l25t4g"
server {
    listen 80;
    server_name app.local;

    location / {
        proxy_pass http://localhost:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

---

## Configuration Breakdown

| Directive               | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| `proxy_pass`            | Forwards requests to the backend application |
| `proxy_set_header Host` | Passes the original hostname to the backend  |
| `X-Real-IP`             | Sends the client’s real IP address           |
| `X-Forwarded-For`       | Tracks original client IP through proxies    |

---

## DevOps Tip

Always pass forwarding headers like:

```text id="j9k67m"
X-Real-IP
X-Forwarded-For
```

Without these headers, backend applications may think all requests are coming from the NGINX server itself instead of the real client.

This is especially important for:

* Logging
* Monitoring
* Security auditing
* Rate limiting

---

## Common Troubleshooting

### 502 Bad Gateway

Cause:

* Backend application is not running
* Wrong backend port configured

Check backend service:

```bash id="m7db4z"
sudo lsof -i :3000
```

---

### Configuration Errors

Always test configuration before reload:

```bash id="g5f6kg"
sudo nginx -t
```

---

## Summary

* NGINX reverse proxy helps protect backend applications.
* Traffic is forwarded internally using `proxy_pass`.
* Forwarding headers preserve real client information.
* Reverse proxies are widely used in modern DevOps architectures.
