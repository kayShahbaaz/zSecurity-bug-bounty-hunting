# 2 Hour Live Bug Hunting!

## 2 Hour Live Bug Hunt Introduction

This section is a real-time walkthrough of hunting against a live target — covering the full process from first look to confirmed findings. The goal isn't to follow a script but to demonstrate how an experienced hunter thinks, pivots, and chains findings.

The workflow:
1. Understand what the app does
2. Map the attack surface
3. Test each surface systematically
4. Document every finding immediately

---

## Overview of the Target

Before touching any technical tools, spend time understanding the application as a user:

```
What does this app do?
  → What's the core functionality?
  → What user roles exist (free, premium, admin)?
  → What data does it handle (PII, financial, credentials)?

What tech stack is it?
  → whatweb TARGET_URL
  → Check response headers
  → View page source for framework hints

What are the highest-value targets?
  → Admin functions
  → Payment flows
  → User data endpoints
  → Authentication/session management
```

Then map it:

```bash
# Subdomain enumeration
subfinder -d targetsite.com | tee subdomains.txt
amass enum -passive -d targetsite.com >> subdomains.txt

# Directory discovery on each subdomain
for sub in $(cat subdomains.txt); do
    gobuster dir -u https://$sub -w /usr/share/seclists/Discovery/Web-Content/common.txt \
      -o gobuster_$sub.txt -q &
done

# JavaScript file analysis
katana -u https://targetsite.com -jc | grep "\.js$" | tee js-files.txt
for js in $(cat js-files.txt); do curl -s $js; done | grep -E "(api|key|token|secret|endpoint)"
```

---

## Discovering an Open Redirect Vulnerability

### What is an open redirect?

A redirect that sends users to an arbitrary URL via a parameter:

```
https://targetsite.com/login?next=https://evil.com
```

After logging in, the app redirects to `evil.com`. By itself this is Low/Medium — but it chains powerfully with SSRF and OAuth.

### Finding open redirect candidates

```bash
# URL parameters that look like redirects
?next=
?redirect=
?url=
?return=
?continue=
?returnUrl=
?goto=
?forward=
?destination=
```

### Testing

```
?next=https://evil.com
?next=//evil.com                    # protocol-relative
?next=\/\/evil.com                  # backslash
?next=https://targetsite.com.evil.com   # domain confusion
?next=%0ahttps://evil.com           # newline injection
```

---

## Discovering an XSS in the Response

### XSS via response headers

Some responses reflect input in headers — if that header is rendered as HTML:

```
GET /search?q=test HTTP/1.1

HTTP/1.1 200 OK
X-Search-Term: test          ← reflected in header
```

If the reflected value is also rendered in the HTML body — test for XSS.

### XSS in JSON responses

```
GET /api/search?q=test

{"results": [], "query": "test"}
```

If the JSON is rendered directly in the browser (Content-Type: text/html instead of application/json):

```
?q=<script>alert(1)</script>
```

---

## Discovering an XSS in a HTML Comment

HTML comments are often overlooked as injection points. If user input is reflected inside a comment, it may still be exploitable by breaking out:

```html
<!-- Search query: USER_INPUT -->
```

Test payload:

```
--><script>alert(1)</script><!--
```

Resulting HTML:

```html
<!-- Search query: --><script>alert(1)</script><!-- -->
```

The `-->` closes the comment, allowing the script to execute.

---

## Discovering an XSS in a Date Picker

Date picker inputs are validated client-side (valid date format) but may not be validated server-side. Intercept the request in Burp and change the date value to a payload:

```
Intercepted: date=2024-01-15
Modified:    date=<script>alert(1)</script>
             date=2024"><script>alert(1)</script>
```

The frontend enforces a valid date. Burp bypasses that. The server processes the raw value and may reflect it without sanitizing.

---

## Broken Access Control in Booking Page

A booking confirmation page shows booking details for `booking_id`. Without server-side authorization checks:

```
/booking/confirmation?id=12345     → my booking
/booking/confirmation?id=12344     → someone else's booking?
/booking/confirmation?id=1         → admin's first booking?
```

Test:
1. Create a booking — note the `booking_id`
2. Try incrementing/decrementing the ID
3. If another user's booking details appear — IDOR/broken access control

---

## Analysing Application Files & Finding Sensitive Data

### JavaScript file mining

```bash
# Download all JS files
curl -s https://targetsite.com | grep -Eo 'src="[^"]+\.js"' | sed 's/src="//;s/"//'

# Search for secrets
for js in *.js; do
    echo "=== $js ==="
    grep -E "(api_key|apiKey|secret|password|token|auth|private)" $js
done
```

### Common finds in JS files

```javascript
const API_KEY = "sk-live-abc123...";
const ADMIN_ENDPOINT = "https://internal-api.targetsite.com/v1";
const DEBUG = true;
const AWS_ACCESS_KEY = "AKIA...";
```

---

## Discovering Endpoints Hidden In Code

```bash
# Extract all URLs and endpoints from JS files
cat *.js | grep -Eo '"(/[a-zA-Z0-9/_-]+)"' | sort -u
cat *.js | grep -Eo "'(/[a-zA-Z0-9/_-]+)'" | sort -u

# Or use LinkFinder
python3 linkfinder.py -i https://targetsite.com/app.js -o cli

# Or use waybackurls for historical endpoints
waybackurls targetsite.com | grep "api\|admin\|internal"
```

---

## Discovering an IDOR - Insecure Direct Object Reference

```
# Found endpoint from JS analysis:
GET /api/v1/users/USERID/profile

# Test with my user ID vs other IDs
GET /api/v1/users/42/profile   → my data
GET /api/v1/users/1/profile    → admin data?
GET /api/v1/users/43/profile   → another user?
```

---

## Discovering Hidden Endpoints Using Regex

Burp's search function or grep to find patterns in responses:

```bash
# In Burp — right-click site map → Search → regex patterns:
/api/v[0-9]+/.*
/admin/.*
/internal/.*
/_/.*

# In terminal — search through downloaded HTML/JS
grep -Eo '"/[a-zA-Z0-9/_-]+"' *.html *.js | sort -u | grep -i "admin\|internal\|debug"
```

---

## Discovering a Complex Stored XSS

Some stored XSS vulnerabilities aren't in obvious comment boxes. They're in:

```
PDF report generation → filename → XSS in the generated PDF viewer
Email subject line → rendered in admin panel
User-agent → logged and displayed in analytics dashboard
CSV import → field value → XSS when CSV is previewed
Notification preferences → rendered in email template
```

The complexity: I store the payload in one context and it fires in a completely different context — often the admin panel. This elevates severity (stored XSS in admin panel → admin account takeover).

---

## Discovering Bugs in Hidden Elements

```javascript
// In browser DevTools:
document.querySelectorAll('[hidden], [style*="display:none"], [style*="visibility:hidden"]')
// Shows all hidden elements

// Reveal hidden inputs
document.querySelectorAll('input[type=hidden]').forEach(el => el.type = 'text')
```

Hidden form fields often contain sensitive parameters:
- `role`, `admin`, `price`, `discount` — manipulate to privilege escalate or change prices
- `user_id`, `account_id` — IDOR candidates

---

## Discovering Bugs in Hidden Parameters

Some parameters exist in the app but aren't shown in the UI. Fuzz for them:

```bash
# Arjun — parameter discovery
python3 arjun.py -u https://targetsite.com/api/endpoint

# Or with Burp Intruder:
# Add common parameter names to a request
# Grep for response differences
```

Useful wordlists:

```
/usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt
```

---

_@kayShahbaaz (kayn0x)_
