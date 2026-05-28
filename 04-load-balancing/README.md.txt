# Section 4: Load Balancing with NGINX


Learn how to use NGINX to distribute traffic across multiple backend servers for better performance, scalability, and high availability.

---

## What is Load Balancing?

Load balancing is the process of spreading incoming traffic across multiple backend servers instead of sending all requests to a single server.

NGINX acts like a traffic manager and forwards requests to available backend applications.

---

## Why Load Balancing is Important

* Prevents server overload
* Improves application performance
* Increases availability and reliability
* Supports horizontal scaling
* Reduces downtime risk

---

## NGINX Load Balancer Configuration

```nginx id="3t9l0m"
upstream my_backend_cluster {

    # ip_hash;
    # least_conn;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 80;

    location / {
        proxy_pass http://my_backend_cluster;
    }
}
```

---

## Configuration Breakdown

| Directive    | Purpose                                |
| ------------ | -------------------------------------- |
| `upstream`   | Defines a group of backend servers     |
| `server`     | Backend application server             |
| `proxy_pass` | Forwards requests to the backend group |
| `listen 80`  | Accepts incoming HTTP traffic          |

---

## Load Balancing Strategies

### Round Robin (Default)

NGINX automatically distributes requests evenly between backend servers.

Example flow:

```text id="0m4s7y"
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 1
```

Best for:

* General-purpose applications
* Even traffic distribution

---

### Least Connections (`least_conn`)

```nginx id="owzsl6"
least_conn;
```

NGINX sends traffic to the server with the fewest active connections.

Best for:

* Long-running requests
* Heavy backend workloads
* APIs with variable response times

---

### IP Hash (`ip_hash`)

```nginx id="qkzv6q"
ip_hash;
```

Keeps the same client connected to the same backend server based on their IP address.

Best for:

* Session-based applications
* Applications storing user sessions locally

---


## Summary

* NGINX can distribute traffic across multiple backend servers.
* Load balancing improves scalability and reliability.
* `round-robin`, `least_conn`, and `ip_hash` are the most common balancing methods.
* Load balancing is widely used in production DevOps environments.
