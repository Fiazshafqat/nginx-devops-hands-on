# Section 5: SSL/TLS with Self-Signed Certificates


Learn how to secure NGINX using HTTPS with self-signed SSL certificates for local development and testing environments.

---

## Why Use SSL/TLS?

SSL/TLS encrypts communication between clients and servers.

Using HTTPS helps:

* Protect sensitive data
* Simulate production environments
* Test secure applications locally
* Improve application security

---

## When to Use Self-Signed Certificates

Self-signed certificates are useful for:

* Local development
* Sandbox/testing environments
* Internal applications

In production environments, use trusted certificate providers such as:

* Let's Encrypt
* AWS ACM
* Cloudflare SSL

---

## Generate a Self-Signed SSL Certificate

Run the following command:

```bash id="4m8w2c"
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/nginx-dev.key \
  -out /etc/ssl/certs/nginx-dev.crt
```

---

## Command Breakdown

| Option      | Purpose                              |
| ----------- | ------------------------------------ |
| `-x509`     | Creates a self-signed certificate    |
| `-nodes`    | Generates the key without passphrase |
| `-days 365` | Certificate validity period          |
| `rsa:2048`  | Creates a 2048-bit RSA private key   |
| `-keyout`   | Output path for private key          |
| `-out`      | Output path for certificate          |

---

## Secure NGINX Configuration

```nginx id="m7w5bz"
server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate /etc/ssl/certs/nginx-dev.crt;
    ssl_certificate_key /etc/ssl/private/nginx-dev.key;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```

---

## Redirect HTTP to HTTPS

Automatically redirect all HTTP traffic to HTTPS:

```nginx id="3s8v6m"
server {
    listen 80;
    server_name localhost;

    return 301 https://$host$request_uri;
}
```

---

## Configuration Breakdown

| Directive             | Purpose                                 |
| --------------------- | --------------------------------------- |
| `listen 443 ssl`      | Enables HTTPS traffic                   |
| `ssl_certificate`     | Path to SSL certificate                 |
| `ssl_certificate_key` | Path to private key                     |
| `proxy_pass`          | Forwards traffic to backend application |
| `return 301`          | Redirects HTTP traffic to HTTPS         |

---

## Test HTTPS Setup

### Validate NGINX Configuration

```bash id="0x4u2n"
sudo nginx -t
```

Reload NGINX:

```bash id="9f5v1d"
sudo systemctl reload nginx
```

---

### Test Using Browser

Open:

```text id="w2s8x3"
https://localhost
```

Your browser will show a security warning because the certificate is self-signed.

This is expected in local environments.

---



## Summary

* SSL/TLS secures communication using HTTPS.
* Self-signed certificates are ideal for development and testing.
* NGINX can terminate HTTPS traffic and forward requests to backend applications.
* Always validate NGINX configuration before reload.
