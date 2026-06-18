# Secure Containerized Web Stack

A production-ready Docker Compose template demonstrating **Zero-Trust network principles** for small agencies and development teams. Drop in your own backend image and have a hardened, TLS-terminated service running in minutes.

---

## Architecture Overview

```
Internet
   │
   ▼ (ports 80 / 443)
┌──────────────────────┐
│   Caddy Reverse Proxy │  ← TLS termination, header hardening
│   (caddy:2-alpine)   │
└──────────┬───────────┘
           │  internal Docker bridge network only
           ▼
┌──────────────────────┐
│   Backend Application │  ← NO host ports exposed
│   (nginx:alpine)     │
└──────────────────────┘
```

---

## Security Pillars

### 1. Network Segregation
The backend container is **never directly reachable from the host or the public internet**. It lives exclusively on an internal Docker bridge network. Caddy is the sole gateway — an attacker who finds no open port on the backend has no direct attack surface to probe.

### 2. Automated Cryptography (Zero-Config TLS)
Caddy automatically provisions and renews **Let's Encrypt certificates** using the ACME HTTP-01 challenge. There are no manual certificate steps, no cron jobs, and no chance of serving expired TLS. Certificates are stored in a named Docker volume so they survive container restarts.

Only **TLS 1.2 and TLS 1.3** are accepted. Older, broken protocol versions (TLS 1.0/1.1, SSLv3) are explicitly disabled.

### 3. Hardened HTTP Security Headers

| Header | Value | Purpose |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | Forces HTTPS for one year, including all subdomains |
| `X-Content-Type-Options` | `nosniff` | Blocks MIME-type sniffing attacks |
| `X-Frame-Options` | `DENY` | Prevents clickjacking via iframes |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits referrer data leakage |
| `Permissions-Policy` | `geolocation=(), microphone=(), camera=()` | Disables sensitive browser APIs by default |
| `Server` | *(removed)* | Hides the software stack from fingerprinting |

### 4. Minimal Attack Surface
Both containers use **Alpine-based images** — the smallest possible base, with no package manager, no shell utilities, and hundreds fewer CVE-eligible packages compared to Debian-based alternatives. Less software means fewer vulnerabilities.

---

## Quick Start

**Prerequisites:** Docker and Docker Compose v2 installed.

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/secure-docker-webstack.git
   cd secure-docker-webstack
   ```

2. **Set your domain**
   Edit `Caddyfile` and replace `yourdomain.com` with your actual domain. Make sure the domain's DNS A record points to your server's public IP.

3. **Replace the placeholder backend** *(optional)*
   Swap the `nginx:alpine` image in `docker-compose.yml` for your own application image.

4. **Start the stack**
   ```bash
   docker compose up -d
   ```
   Caddy will obtain a TLS certificate automatically on first startup.

5. **Verify**
   ```bash
   # Check both containers are running
   docker compose ps

   # Tail Caddy logs (JSON structured output)
   docker compose logs -f caddy

   # Confirm the backend is NOT reachable from the host
   curl http://localhost         # → connection refused (correct behaviour)
   curl https://yourdomain.com  # → proxied response via Caddy
   ```

---

## Customisation

| Goal | Where to change |
|---|---|
| Use your own app | Replace `image: nginx:alpine` in `docker-compose.yml` |
| Add a staging TLS cert | Add `tls internal` to `Caddyfile` for self-signed local dev |
| Multiple backends | Add extra `reverse_proxy` blocks with path matchers in `Caddyfile` |
| Rate limiting | Add `rate_limit` directive to `Caddyfile` (Caddy plugin) |
| Basic auth | Add `basicauth` block in `Caddyfile` before `reverse_proxy` |

---

## Why This Pattern Matters for Your Projects

Most LAMP/LEMP stacks expose the application directly on port 80/443 with TLS bolted on as an afterthought. This template inverts that assumption:

- A compromised backend container cannot be reached externally — the attacker would first need to compromise Caddy.
- TLS configuration is enforced by infrastructure, not by developers remembering to enable it.
- Security headers ship by default — they don't depend on application code to set them correctly.
- The entire stack is defined in two files, is reproducible, and can be deployed to any Docker host in under two minutes.

---

## License

MIT — free to use, modify, and deploy for any project.
