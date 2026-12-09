# 04: nginx, HTTPS, and Publishing the Frontends

## Building the frontends ✅
```bash
cd /srv/mutualok/app
npm run build -w @flow/builder && npm run build -w @flow/runtime && npm run build -w @flow/admin
for a in builder runtime admin; do echo "$a: $(find apps/$a/dist -type f ! -name '*.map' | wc -l) files, index.html $( [ -f apps/$a/dist/index.html ] && echo OK || echo MISSING)"; done
```
- Each build runs `vite build`. The runtime build also copies the selfie model files first, and checks
  the size budget afterwards: "Initial JS: 82.2 KB gzip — within the 95 KB budget".
- `find … ! -name '*.map'` counts files that are **not** source maps.
- `[ -f FILE ]` tests whether a file exists.
- Result: builder 89 files, runtime 20, admin 10, all `index.html OK`. ✅

## Installing certbot ✅
```bash
getent hosts app.16-178-129-205.sslip.io admin.16-178-129-205.sslip.io
sudo python3 -m venv /opt/certbot
sudo /opt/certbot/bin/pip install --quiet --upgrade pip certbot
sudo ln -sf /opt/certbot/bin/certbot /usr/bin/certbot
certbot --version
```
| Command | Meaning |
| --- | --- |
| `getent hosts NAME` | Look the name up the way the system does. Both showed `16.178.129.205` ✅ |
| `python3 -m venv /opt/certbot` | A private Python environment just for certbot (Amazon Linux 2023 has no certbot package) |
| `pip install … certbot` | Install certbot into it. You got certbot 4.2.0 |

The "Python 3.9 support will be dropped" and `CryptographyDeprecationWarning` messages are warnings,
not errors. Rebuild the venv with `python3.11` before upgrading certbot.

## Temporary port-80 site, so Let's Encrypt can check ✅
```bash
sudo mkdir -p /var/www/certbot
sudo tee /etc/nginx/conf.d/mutualok.conf >/dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name app.16-178-129-205.sslip.io admin.16-178-129-205.sslip.io;
    server_tokens off;
    location /.well-known/acme-challenge/ { root /var/www/certbot; }
    location / { return 301 https://$host$request_uri; }
}
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 444;
}
EOF
sudo nginx -t && sudo systemctl reload nginx && echo "nginx reloaded"
```
- `nginx -t` **tests** the configuration. Always run it before `reload`.
- `reload` applies the new configuration without dropping connections. `restart` stops and starts.
- `return 444` is nginx's special code: close the connection without answering (for unknown names and
  scanners).

## Getting the certificate ✅
```bash
sudo certbot certonly --webroot -w /var/www/certbot \
  -d app.16-178-129-205.sslip.io -d admin.16-178-129-205.sslip.io \
  --agree-tos --register-unsafely-without-email --non-interactive
```
| Part | Meaning |
| --- | --- |
| `certonly` | Only get the certificate; don't let certbot edit nginx. We write nginx ourselves |
| `--webroot -w /var/www/certbot` | Prove control by putting a file in this folder, which nginx serves at `/.well-known/acme-challenge/` (HTTP-01) |
| `-d … -d …` | One certificate for both names |
| `--register-unsafely-without-email` | No email shared with Let's Encrypt (renewal is automatic anyway) |
| `--non-interactive` | Never stop to ask questions |

Result: saved in `/etc/letsencrypt/live/app.16-178-129-205.sslip.io/` (`fullchain.pem` +
`privkey.pem`), expires 2027-03-09. ✅

## Reusable nginx snippets ✅
`/etc/nginx/mutualok-proxy.conf`: how API requests are passed on
```nginx
proxy_pass http://127.0.0.1:4000;
proxy_http_version 1.1;
proxy_set_header Host $host;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto https;
proxy_read_timeout 60s;
```
| Line | Why |
| --- | --- |
| `proxy_pass http://127.0.0.1:4000` | Hand the request to the API inside the server |
| `Host $host` | Pass the address the visitor used |
| `X-Forwarded-For $remote_addr` | The visitor's real IP. **Replaces** any value the visitor sent, so nobody can fake their IP |
| `X-Forwarded-Proto https` | Tell the API the visitor used HTTPS (so it sets secure cookies) |
| `proxy_read_timeout 60s` | Give slow requests (documents, exports) up to 60 seconds |

`/etc/nginx/mutualok-headers-builder.conf` (and `-noref.conf`, identical except `no-referrer`):
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Content-Security-Policy "frame-ancestors 'none'" always;
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```
These are the headers required by `docs/SECURITY.md` (explained in the learning guide). `always` adds
them even to error responses.

**Why snippets:** in nginx, a `location` that has its own `add_header` loses **all** headers set
higher up. Including the snippet in every location keeps the security headers everywhere.

`/etc/nginx/conf.d/mutualok-types.conf`
```nginx
types { application/javascript mjs; application/wasm wasm; }
```
nginx's list didn't know `.mjs` or `.wasm` (✅ checked). Browsers refuse to run a JavaScript *module*
served with the wrong type. Test result: `content-type: application/javascript`. ✅

## The full site configuration ✅ (`/etc/nginx/conf.d/mutualok.conf`, main parts)
```nginx
server { listen 443 ssl default_server; listen [::]:443 ssl default_server; ssl_reject_handshake on; }

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name app.16-178-129-205.sslip.io;
    ssl_certificate     /etc/letsencrypt/live/app.16-178-129-205.sslip.io/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.16-178-129-205.sslip.io/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    server_tokens off;
    client_max_body_size 32m;
    root /srv/mutualok/web/app;

    location /api/ { include /etc/nginx/mutualok-proxy.conf; }
    location /v1/  { include /etc/nginx/mutualok-proxy.conf; }

    location /f/assets/ { include /etc/nginx/mutualok-headers-noref.conf;
        add_header Cache-Control "public, max-age=31536000, immutable" always; try_files $uri =404; }
    location /f/ { include /etc/nginx/mutualok-headers-noref.conf;
        add_header Cache-Control "no-cache" always; try_files $uri /f/index.html; }
    location /assets/ { include /etc/nginx/mutualok-headers-builder.conf;
        add_header Cache-Control "public, max-age=31536000, immutable" always; try_files $uri =404; }
    location / { include /etc/nginx/mutualok-headers-builder.conf;
        add_header Cache-Control "no-cache" always; try_files $uri /index.html; }
}
# …the admin server is the same shape: root /srv/mutualok/web/admin, location /api/admin/ proxied,
#    /api/ and /v1/ return 404, client_max_body_size 1m, "no-referrer" headers everywhere.
```
| Line | Meaning and reason |
| --- | --- |
| `ssl_reject_handshake on` (default 443) | Someone who connects with an unknown name gets no certificate at all |
| `http2 on` | Faster loading: many files over one connection |
| `ssl_protocols TLSv1.2 TLSv1.3` | Only modern, safe TLS versions |
| `server_tokens off` | Don't reveal the nginx version |
| `client_max_body_size 32m` | Uploads up to 32 MB. The API's largest limit is 30 MB (the sealed-document check) |
| `root /srv/mutualok/web/app` | Where the builder's files are |
| `location /api/` | Longest matching prefix wins: `/api/…` goes to the API |
| `try_files $uri /index.html` | Serve the file if it exists, otherwise `index.html`. **Single-page-app routing**: `/processes/123` is a route inside the app, not a file |
| `try_files $uri =404` (assets) | A missing asset is a real 404, never the HTML page |
| `immutable` for `/assets/` | Vite puts a content hash in every asset name (`index-BoSU9tFQ.js`). A new build means a new name, so old names can be cached for a year |
| `no-cache` for `index.html` | The browser must check for a new version every time, so a deploy is picked up at once |
| `no-referrer` on `/f/` and admin | A journey link contains its token in the address. Never leak it to other sites |

## Automatic renewal ✅
```ini
# /etc/systemd/system/certbot-renew.service
[Service]
Type=oneshot
ExecStart=/opt/certbot/bin/certbot renew --quiet --deploy-hook "systemctl reload nginx"

# /etc/systemd/system/certbot-renew.timer
[Timer]
OnCalendar=*-*-* 03,15:17:00
RandomizedDelaySec=1h
Persistent=true
[Install]
WantedBy=timers.target
```
- **When:** twice a day at about 03:17 and 15:17, plus up to 1 hour of random delay (so the world
  doesn't hit Let's Encrypt at the same second).
- `certbot renew` only renews when the certificate is close to expiry. Then `--deploy-hook` reloads
  nginx to pick up the new files.
- `Persistent=true`: if the server was off at the scheduled time, run at the next boot.
- Check with `systemctl list-timers certbot-renew.timer`. Test with `sudo certbot renew --dry-run`.

## Switching the API to the real addresses ✅
```bash
sudo sed -i \
  -e 's#https://app.pending.invalid#https://app.16-178-129-205.sslip.io#g' \
  -e 's#https://admin.pending.invalid#https://admin.16-178-129-205.sslip.io#g' \
  -e 's#^TRUST_PROXY=.*#TRUST_PROXY=1#' /etc/mutualok/api.env
```
`sed -i` edits the file in place. `s#old#new#g` replaces every match; `#` is used instead of `/`
because the URLs contain `/`. `^TRUST_PROXY=.*` means "the whole line that starts with TRUST_PROXY=".

## Publishing the frontends (with a rollback copy) ✅
```bash
cd /srv/mutualok/app
sudo rm -rf /srv/mutualok/web.new && sudo mkdir -p /srv/mutualok/web.new/app/f /srv/mutualok/web.new/admin
sudo cp -r apps/builder/dist/. /srv/mutualok/web.new/app/
sudo cp -r apps/runtime/dist/. /srv/mutualok/web.new/app/f/
sudo cp -r apps/admin/dist/.   /srv/mutualok/web.new/admin/
sudo find /srv/mutualok/web.new -name '*.map' -delete
sudo rm -rf /srv/mutualok/web.new/app/f/.vite
sudo rm -rf /srv/mutualok/web.old; [ -d /srv/mutualok/web ] && sudo mv /srv/mutualok/web /srv/mutualok/web.old
sudo mv /srv/mutualok/web.new /srv/mutualok/web
sudo nginx -t && sudo systemctl reload nginx && sudo systemctl restart mutualok-api && sleep 6 && systemctl is-active mutualok-api
```
| Idea | Why |
| --- | --- |
| Build into `web.new`, then **swap** | Visitors never see a half-copied site |
| `dist/.` | Copy the folder's *contents*, including hidden files |
| Delete `*.map` | Source maps would publish readable source code |
| Delete `.vite/` | Build bookkeeping (`manifest.json`), not needed by browsers |
| Keep `web.old` | Rollback = swap the folders back |

**Rollback:** `sudo mv /srv/mutualok/web /srv/mutualok/web.bad && sudo mv /srv/mutualok/web.old /srv/mutualok/web`.

## Final tests ✅
```bash
A=https://app.16-178-129-205.sslip.io; B=https://admin.16-178-129-205.sslip.io
curl -s -o /dev/null -w '%{http_code}\n' $A/            # 200
curl -s $A/api/health                                    # {"status":"ok"}
curl -s -o /dev/null -w '%{http_code}\n' $A/f/anything   # 200 (the form app; it then shows its own "not found")
curl -s -o /dev/null -w '%{http_code}\n' $B/            # 200
curl -s -o /dev/null -w '%{http_code}\n' $B/api/health   # 404 (admin may only reach /api/admin)
curl -sI $A/ | grep -iE 'strict-transport|content-security|x-frame|x-content-type|referrer|cache-control'
```
| curl option | Meaning |
| --- | --- |
| `-s` | Silent |
| `-o /dev/null` | Throw away the body |
| `-w '%{http_code}\n'` | Print only the status code |
| `-I` | Ask for headers only (HEAD) |
| `-H "Name: value"` | Send a header (used earlier for the `X-Origin-Verify` test) |
