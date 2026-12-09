# Networking, DNS and HTTPS

## IP addresses
- An **IP address** identifies a machine on a network. IPv4 looks like `16.178.129.205`.
- **Public IP:** reachable from the internet. Your Elastic IP is `16.178.129.205`.
- **Private IP:** only inside a private network. `172.31.35.59` (server) and `172.31.37.34`
  (database), in the ranges `10.x`, `172.16–31.x` and `192.168.x`.
- **Loopback** `127.0.0.1` ("localhost") means *this same machine*. The API listens on
  `127.0.0.1:4000`, so only programs on the server (nginx) can reach it.
- `0.0.0.0/0` in a firewall rule means "every IPv4 address". `/0` is a **CIDR** prefix length: how
  many leading bits are fixed (0 = none, so all addresses). `/32` is exactly one address ("My IP").

## Ports and TCP
- A **port** is a numbered door on a machine, so one IP can run many services.

| Port | Service in your deployment |
| --- | --- |
| 22 | SSH (allowed only from your IP; not actually used) |
| 80 | HTTP: Let's Encrypt checks and redirects to HTTPS |
| 443 | HTTPS: the app |
| 4000 | The Node API, **internal only** |
| 5432 | PostgreSQL (RDS), only from the server's security group |
| 587 | SMTP submission with STARTTLS (Office 365) |

- **TCP** is the reliable connection protocol under HTTP, PostgreSQL and SMTP. The "DB reachable" check
  simply opened a TCP connection to port 5432.

## DNS: names to numbers
- **DNS** turns a name (`app.16-178-129-205.sslip.io`) into an IP.
- **Records:** `A` = IPv4 address, `AAAA` = IPv6, `CNAME` = alias of another name.
- **Domain hierarchy:** `sslip.io` is a domain; `app.16-178-129-205.sslip.io` is a name under it.
- **sslip.io** is a free DNS service that answers *any* name containing an IP with that IP:
  `anything.16-178-129-205.sslip.io` → `16.178.129.205`. No account or setup is needed. Its weaknesses:
  no guarantee, it looks odd to users, and some filters flag it.
- **Your own domain** (e.g. `mutualok.example`) costs about $10–15 a year. You'd add `A` records for
  `app` and `admin` pointing at your IP, managed in Route 53 or at the registrar.
- `getent hosts NAME` (Linux) or `nslookup NAME` (Windows) shows what a name resolves to.

## HTTP
- The language of the web: a **request** (method `GET`/`POST`, path `/api/health`, headers) and a
  **response** (status code, headers, body).

| Status | Meaning | Seen when |
| --- | --- | --- |
| 200 | OK | Pages, `/api/health` |
| 301 | Moved permanently | `http://` → `https://` redirect |
| 401 | Not signed in / wrong password | `/api/me` before sign-in, "Invalid password" |
| 403 | Forbidden | nginx without the `X-Origin-Verify` header (CloudFront plan) |
| 404 | Not found | Admin's `/api/health`, scanners, wrong organisation code |
| 444 | (nginx only) Connection closed, no answer | Unknown host names |
| 501 | (SMTP) Command not accepted | Office 365 refusing `you@example.com` |

- **Headers** are extra information. `Cache-Control` says how long to keep a copy;
  `X-Forwarded-For` carries the visitor's IP behind a proxy.

## TLS and HTTPS
- **TLS** encrypts a connection and proves the server's identity. **HTTPS** = HTTP over TLS.
- **Certificate:** a file saying "this public key belongs to `app.16-178-129-205.sslip.io`", signed by
  a **certificate authority (CA)** that browsers trust.
- **Private key:** the secret half (`privkey.pem`). Only the server has it. Whoever has it can
  impersonate the site, so never share it.
- **Chain:** `fullchain.pem` contains your certificate plus the CA's intermediate certificate, so
  browsers can link it to a root they trust.
- **TLS versions:** 1.2 and 1.3 are current. Older ones are disabled (`ssl_protocols TLSv1.2 TLSv1.3`).
- **SNI:** the browser says which name it wants *before* encryption starts, so one IP can serve many
  sites with different certificates. Your default 443 server uses `ssl_reject_handshake on` for
  unknown names.

## Let's Encrypt and ACME
- **Let's Encrypt** is a free, automated CA. Its certificates last about 90 days (yours until
  2027-03-09), so automation is essential.
- **ACME** is the protocol certbot speaks. For the **HTTP-01 challenge**:
  1. certbot asks for a certificate for your names.
  2. Let's Encrypt gives it a random token.
  3. certbot puts the token in `/var/www/certbot/.well-known/acme-challenge/<token>`.
  4. Let's Encrypt fetches `http://app.16-178-129-205.sslip.io/.well-known/acme-challenge/<token>`
     **from the internet**.
  5. If it matches, you control the name, and the certificate is issued.
- That is why **port 80 must be open to the world**, and why the temporary port-80 site came first.
- **Renewal:** the timer runs `certbot renew`, which repeats the challenge when the certificate is
  near expiry.

## Reverse proxy
- A **reverse proxy** sits in front of an app and forwards requests to it. nginx is yours:
  - It ends TLS, so the app speaks plain HTTP on `127.0.0.1`.
  - It serves static files much faster than Node.
  - It adds security headers in one place, and routes paths (`/api` → API).
  - It hides the app. Port 4000 is not reachable from outside.
- The app then sees nginx as the client. `X-Forwarded-For` (visitor IP) and `X-Forwarded-Proto`
  (https) restore the truth. `TRUST_PROXY=1` tells the API to believe exactly one proxy hop.
  - Too low a trust setting: every visitor looks like `127.0.0.1`, and one person's mistakes
    rate-limit everyone.
  - Too high: visitors could forge their IP.

## Origins, cookies and CORS
- **Origin** = scheme + host + port. `https://app.16-178-129-205.sslip.io` and
  `https://admin.16-178-129-205.sslip.io` are **different origins**.
- **Cookies** belong to a host. The admin portal's sign-in cookie is never sent to the builder or the
  forms. That is why the app demands a separate admin address.
- **CORS** controls which *other* origins may call an API from a browser. `CORS_ORIGINS` lists the
  allowed ones.

## Security headers (from `docs/SECURITY.md`)
| Header | What it stops |
| --- | --- |
| `Strict-Transport-Security` (HSTS) | Browser always uses HTTPS for this site for a year, so no downgrade to HTTP |
| `Content-Security-Policy: frame-ancestors 'none'` | Your pages can't be put inside someone else's frame (clickjacking) |
| `X-Frame-Options: DENY` | The same, for older browsers |
| `X-Content-Type-Options: nosniff` | Browser won't guess a file's type (stops "upload a script disguised as an image") |
| `Referrer-Policy: no-referrer` | The page address (with the journey token) is not sent to other sites |
| `Cache-Control` | `no-cache` for `index.html` (fresh after each deploy); `immutable` for hashed assets |

## SMTP (email)
- **SMTP** sends email. Port **587** = "submission": plain at first, then upgraded to encryption with
  **STARTTLS**, then the login.
- `smtp://user:password@host:587` is a URL, so special characters in the user or password must be
  **percent-encoded**: `@` → `%40`. The username `Mutual.OK%40moreyeahs.com` already was. The password
  needed it too.
- Addresses at `example.com` are reserved by RFC 2606 for documentation. Mail servers reject them.
