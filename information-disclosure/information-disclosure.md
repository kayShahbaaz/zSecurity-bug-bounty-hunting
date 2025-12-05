# Information Disclosure Vulnerabilities

## Introduction to Information Disclosure Vulnerabilities

Information disclosure happens when an application reveals data it shouldn't — credentials, internal paths, API keys, user data, server configuration, source code. In bug bounty, this ranges from informational (low payout) to critical (if it leaks credentials or PII).

Common sources:
- Error messages with stack traces
- Debug endpoints left enabled
- Backup files (`config.php.bak`, `.git` exposure)
- API responses returning more fields than needed
- HTTP headers revealing software versions
- Comments in HTML/JS source

---

## Discovering Database Login Credentials

### Config file exposure

```bash
# Common config file paths to check
/config.php
/wp-config.php
/config/database.yml
/.env
/application.properties
/web.config
/settings.py
/database.php
```

If any of these are accessible, they often contain plaintext database credentials.

### .env file exposure

`.env` files are used by Laravel, Node.js, and other frameworks for environment variables. They should never be web-accessible.

```
http://targetsite.com/.env

# Contents might show:
DB_HOST=localhost
DB_DATABASE=production_db
DB_USERNAME=app_user
DB_PASSWORD=SuperSecret123
AWS_SECRET_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
STRIPE_SECRET=sk_live_...
```

Finding a `.env` file with credentials is typically a High/Critical finding.

### .git exposure

```bash
# Test if .git is exposed
curl http://targetsite.com/.git/config

# If accessible, dump the entire repo
git-dumper http://targetsite.com/.git/ ./source

# Read config files from source code
cat ./source/config/database.php
cat ./source/.env
```

### Backup files

```bash
# Common backup file patterns
config.php.bak
config.php.old
config.php~
config.php.swp    # vim swap file
wp-config.php.bak
```

---

## Discovering Endpoints & Sensitive Data

### Forced browsing

Manually navigate to common paths:

```bash
/admin
/admin/login
/api
/api/v1
/api/v2
/swagger
/swagger-ui.html
/api-docs
/graphql
/debug
/test
/backup
/logs
/.well-known/
```

### JavaScript file analysis

JavaScript files often contain hardcoded API keys, internal endpoint URLs, and sensitive logic.

```bash
# Download and search all JS files
curl http://targetsite.com/app.js | grep -E "(api|key|token|secret|password|endpoint)"

# Beautify minified JS
sudo apt install node-js-beautify
js-beautify app.min.js > app.js
```

### API responses

Test API endpoints for over-returning data:

```bash
# Request your own profile
GET /api/v1/user/profile

# Response might include fields not shown in the UI:
{
  "id": 42,
  "email": "me@example.com",
  "role": "user",
  "internal_notes": "VIP customer",
  "password_hash": "$2y$...",    ← this shouldn't be here
  "api_key": "sk_live_..."       ← neither should this
}
```

---

## Introduction to HTTP Status Codes

HTTP status codes tell me how the server responded. In bug hunting, unusual status codes reveal information about the application's internals.

| Code | Meaning | Bug hunting significance |
|---|---|---|
| 200 | OK | Normal response |
| 201 | Created | Resource was created (useful for testing IDOR) |
| 301/302 | Redirect | Open redirect candidate |
| 400 | Bad Request | Input validation present |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Authenticated but not authorized — try bypassing |
| 404 | Not Found | Endpoint doesn't exist |
| 405 | Method Not Allowed | Try other HTTP methods |
| 422 | Unprocessable Entity | Validation error — test edge cases |
| 429 | Rate Limited | Check if bypassable |
| 500 | Server Error | Application error — potential info disclosure in body |
| 503 | Service Unavailable | Can reveal infrastructure details |

A 403 on `/admin` doesn't mean it's unreachable — it means I'm not authorized yet. That's a bypass challenge, not a dead end.

---

## Employing the Hacker / Bug Hunter Mentality to Discover Admin Login Information

### Think like an attacker, not a user

Users follow the happy path. Attackers probe every edge:

- What happens if I change a parameter from `1` to `2`? Or `0`? Or `-1`? Or `null`? Or a string?
- What endpoints does this app have that aren't linked from the UI?
- What does the app do when I send a request it doesn't expect?
- Are there admin features that assume I'll never find them?

### Finding admin panels

```bash
# Directory brute force
gobuster dir -u http://targetsite.com \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,html,aspx

# Common admin paths
/admin /administrator /wp-admin /cpanel /phpmyadmin
/manage /management /backend /cms /portal /dashboard
```

### Default credentials

If an admin panel is found:

```
admin:admin
admin:password
admin:123456
admin:admin123
root:root
test:test
```

Also check: the company name, product name, domain name as passwords.

### Google dorking for exposed admin panels

```
site:targetcompany.com inurl:admin
site:targetcompany.com inurl:login
site:targetcompany.com filetype:env
site:targetcompany.com filetype:sql
```

---

## Manipulating Application Behaviour Through the HTTP POST Method

POST requests carry data in the body — login forms, profile updates, file uploads. Modifying the POST body lets me test how the server validates (or fails to validate) input.

### Using Burp Suite to modify POST requests

```
1. Intercept a POST request
2. Send to Repeater (Ctrl+R)
3. Modify any field in the body
4. Send and observe the response
```

### Parameter tampering examples

```
# Original POST body
username=alice&role=user&id=42

# Tampered
username=alice&role=admin&id=1
```

If the server trusts client-supplied `role` or `id` without server-side validation — privilege escalation or IDOR.

---

## Manipulating Application Behaviour Through the HTTP GET Method

GET parameters in URLs are the most visible attack surface. Every `?param=value` is a test opportunity.

### Common manipulations

```
# Original
/profile?id=42

# IDOR test
/profile?id=1    # another user's profile?
/profile?id=43

# SQLi test
/search?q=test'
/items?id=1 AND 1=1

# XSS test
/search?q=<script>alert(1)</script>

# Path traversal
/file?name=../../../../etc/passwd

# SSRF test
/fetch?url=http://169.254.169.254/
```

---

## Intercepting Requests With Burp Proxy

Burp Suite is the essential tool for web bug hunting. Every request goes through it.

### Setup

```
1. Burp Suite → Proxy → Options → 127.0.0.1:8080
2. Browser proxy settings → Manual → 127.0.0.1:8080
3. Visit http://burpsuite → install CA certificate
   (Allows Burp to intercept HTTPS)
```

### Key Burp tools

| Tool | Use |
|---|---|
| Proxy | Intercept and modify requests in real-time |
| Repeater | Resend and modify a single request repeatedly |
| Intruder | Automated fuzzing — inject payloads into parameters |
| Scanner | Automated vulnerability detection |
| Collaborator | Out-of-band interaction detection (DNS/HTTP callbacks) |
| Decoder | Encode/decode Base64, URL, HTML, hex |
| Comparer | Diff two requests or responses |

### Burp Repeater workflow

```
Intercept request → Right-click → Send to Repeater
Repeater tab → modify parameter → Send → read response
Iterate until I find unexpected behavior
```

---


_@kayShahbaaz (kayn0x)_
