# Day 16 — Configure Nginx Load Balancer

## Task

The Nautilus production support team is migrating its application to a high-availability stack in Stratos DC due to increasing traffic.

- Install Nginx on the load balancer (stlb01).
- Configure load balancing for all three application servers in the HTTP context, modifying only /etc/nginx/nginx.conf for Nginx configuration.
- Preserve the existing Apache ports and ensure Apache is running on all app servers.
- Verify using the StaticApp button or curl http://stlb01:80.

## Architecture

```text
Client -> stlb01:80 (Nginx)
             |-- stapp01:PORT1 (Apache)
             |-- stapp02:PORT2 (Apache)
             |-- stapp03:PORT3 (Apache)
```

## Step 1 — Discover Apache ports

Connect to each application server from the jump host:

```bash
ssh tony@stapp01
# Other servers: ssh steve@stapp02; ssh banner@stapp03
```

Run on **each** server:

```bash
sudo grep -R -nE '^[[:space:]]*Listen[[:space:]]' /etc/httpd/conf /etc/httpd/conf.d
sudo systemctl enable --now httpd
sudo systemctl status httpd --no-pager
sudo ss -lntp | grep httpd
```

Record the actual Apache port for each server. Do not modify Apache's Listen directive. On Debian-based systems the service may be apache2 instead.

## Step 2 — Install Nginx

```bash
ssh loki@stlb01
sudo -i
rpm -q nginx || yum install -y nginx
cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```

## Step 3 — Verify backend connectivity

Replace PORT1, PORT2 and PORT3 with the discovered numeric ports.

```bash
getent hosts stapp01 stapp02 stapp03
curl -i --max-time 5 http://stapp01:PORT1/
curl -i --max-time 5 http://stapp02:PORT2/
curl -i --max-time 5 http://stapp03:PORT3/
```

Verify that the responses are from the intended Apache application, not merely HTTP 200.

## Step 4 — Configure Nginx

Edit /etc/nginx/nginx.conf. Preserve essential existing settings and avoid duplicate HTTP or conflicting server blocks. For a dedicated lab load balancer, the following is a minimal complete configuration template. Replace PORT1, PORT2 and PORT3 with actual numeric ports before applying.

```nginx
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    sendfile on;

    upstream nautilus_backend {
        server stapp01:PORT1;
        server stapp02:PORT2;
        server stapp03:PORT3;
    }

    server {
        listen 80;
        server_name _;

        location / {
            proxy_pass http://nautilus_backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

Nginx uses round-robin load balancing by default.

## Step 5 — Validate and start Nginx

```bash
nginx -t && systemctl enable nginx && systemctl restart nginx
systemctl is-active nginx
curl -i http://stlb01:80
```

To verify distribution, temporarily add the following directive inside the location block:

```nginx
add_header X-Backend $upstream_addr always;
```

Then run:

```bash
nginx -t && systemctl reload nginx
for i in {1..9}; do
    curl -s -D - -o /dev/null http://stlb01:80 | grep -i X-Backend
done
```

Verify successful application responses from all three backend addresses. Remove the diagnostic header and reload when finished.

## Troubleshooting — Actual lab attempt

The grader reported:

> nginx on the LBR Server is not configured to use all app servers.

All three upstream entries were present and the short hostnames resolved. However, all three endpoints on port 8080 returned:

```text
HTTP/1.1 200 OK
server: ttyd/1.6.3-3b174da (libwebsockets/4.1.6-)
```

**Root cause identified:** port 8080 was serving the browser-based terminal (ttyd), not the intended Apache application. The next step is to discover the actual Apache ports and update the upstream entries accordingly. The suggested Stratos FQDNs did not resolve in this lab; keep the working short hostnames.

| Symptom | Troubleshooting |
|---|---|
| Unexpected closing brace | Review nginx.conf block structure; run nginx -t |
| 502 Bad Gateway | Verify Apache service, actual ports, network and Nginx error logs |
| HTTP 200 from ttyd | Wrong backend application; discover Apache listening port |
| Permission denied | Check SELinux audit logs and network-connect policy |

```bash
nginx -T
tail -n 30 /var/log/nginx/error.log
getenforce
getsebool httpd_can_network_connect
```

If SELinux audit logs confirm the policy is blocking Nginx backend connections, an authorized fix is:

```bash
sudo setsebool -P httpd_can_network_connect on
```

Do not disable SELinux.

## Lessons learned

- Never assume Apache uses port 80 or 8080.
- HTTP 200 alone does not prove the correct application is responding.
- Validate each backend independently before configuring load balancing.
- Verify actual request distribution, not just frontend availability.
- A single load balancer remains a single point of failure.

**Lab status:** Previous attempt failed. Incorrect backend service identified; actual Apache ports, final correction and grader pass remain unverified.
