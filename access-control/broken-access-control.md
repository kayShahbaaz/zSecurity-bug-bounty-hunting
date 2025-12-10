# Broken Access Control Vulnerabilities

## Introduction to Broken Access Control Vulnerabilities

Access control enforces that users can only do what they're permitted to do. Broken access control means those rules aren't properly enforced — a regular user can access admin features, a user can read another user's data, or an unauthenticated visitor can reach authenticated endpoints.

It's the #1 vulnerability category in the OWASP Top 10 as of 2021 and one of the highest-paying bug classes in bug bounty.

### Types

- **Vertical privilege escalation** — regular user accesses admin functionality
- **Horizontal privilege escalation** (IDOR) — user accesses another user's data at the same privilege level
- **Context-dependent** — accessing functionality only available in certain states (e.g. confirmed orders vs pending)

---

## Cookie Manipulation

Cookies carry session data. If authorization decisions are made based on cookie values without server-side validation, I can manipulate them to escalate privileges.

### Viewing cookies in Burp

```
Intercept any request → Headers tab → look for Cookie: header
```

### Common vulnerable patterns

```
Cookie: role=user        → change to: role=admin
Cookie: admin=0          → change to: admin=1
Cookie: user_id=42       → change to: user_id=1
Cookie: auth=dXNlcjpwYXNz  → base64 decode → user:pass → re-encode with admin:pass
```

### Testing in Burp Repeater

```
1. Intercept request with cookie
2. Send to Repeater
3. Modify cookie value
4. Send → check if response changed (admin panel accessible, different data returned)
```

### JWT manipulation

JWTs (JSON Web Tokens) replace traditional cookies in many modern apps:

```
eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoidXNlciJ9.SIGNATURE
```

Three base64 parts: header.payload.signature

```bash
# Decode payload
echo "eyJyb2xlIjoidXNlciJ9" | base64 -d
# {"role":"user"}

# Change to admin
echo -n '{"role":"admin"}' | base64
# eyJyb2xlIjoiYWRtaW4ifQ==

# Craft new JWT with modified payload
# If signature isn't verified: eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoiYWRtaW4ifQ==.ORIGINAL_SIG
```

**alg:none attack** — some implementations accept JWTs with no signature:

```json
{"alg":"none"}
```

```
# Modified JWT with alg:none and admin role, empty signature
eyJhbGciOiJub25lIn0.eyJyb2xlIjoiYWRtaW4ifQ.
```

Use `jwt_tool` on Kali to automate JWT attacks:

```bash
python3 jwt_tool.py TOKEN -T   # tamper mode
python3 jwt_tool.py TOKEN -X a # alg:none attack
```

---

## Accessing Private User Data

### Forced browsing to user-specific resources

```
/profile/42          # my profile
/profile/1           # admin profile?
/profile/43          # another user's profile?

/invoices/INV-2024-042    # my invoice
/invoices/INV-2024-001    # someone else's?

/download?file=user_42_report.pdf
/download?file=user_1_report.pdf
```

### API responses leaking extra data

```bash
# My profile endpoint returns more than the UI shows
GET /api/users/me

# Response:
{
  "id": 42,
  "email": "me@example.com",
  "phone": "555-1234",
  "role": "user",
  "password_hash": "...",    ← shouldn't be exposed
  "admin_notes": "...",      ← internal data
  "credit_card_last4": "4242"
}
```

---

## Discovering IDOR Vulnerabilities (Insecure Direct Object Reference)

IDOR is when an app uses user-controlled input to reference objects (user IDs, order numbers, file names) without verifying the requesting user owns that object.

### Finding IDOR candidates

Look for any parameter that references an object:

```
?id=42
?user_id=42
?order=ORD-2024-042
?invoice_id=1234
?file=report_42.pdf
?account=ACC-0042
```

### Testing methodology

```
1. Find a parameter that references my own object
2. Identify the object ID format (numeric, UUID, hash, etc.)
3. Change it to reference someone else's object
4. Observe the response — does it return the other user's data?
```

### UUID/hash-based IDs

UUIDs look like: `550e8400-e29b-41d4-a716-446655440000` — hard to guess but not impossible if they're sequential or predictable. Test by:
- Creating two accounts
- Observing both IDs
- Testing cross-account access

---

## Privilege Escalation with Burp Repeater

### Vertical escalation — accessing admin endpoints

```
1. Log in as a regular user
2. Browse the app — Burp records all requests in Proxy History
3. Log out
4. Log in as admin (if I have test admin credentials, or after admin account takeover)
5. Identify admin-only endpoints from proxy history
6. Log out of admin
7. Replay admin-only requests with the regular user's session cookie in Burp Repeater
```

If the admin endpoint returns data or performs the action with a regular user's token — vertical privilege escalation confirmed.

### Testing multi-step processes

Some privileged actions require multiple steps (e.g. upgrade to premium → confirm → complete). Test skipping steps:

```
Step 1: /upgrade/initiate
Step 2: /upgrade/confirm (skip to here directly)
Step 3: /upgrade/complete (or directly here)
```

If step 3 can be reached without completing step 1 and 2 — business logic flaw.

---

## Debugging Flows with HTTP TRACE & Gaining Admin Access!

### HTTP TRACE

The TRACE method echoes the full request back to the client — including headers added by proxies. This can expose session cookies in certain configurations.

```bash
# Test if TRACE is enabled
curl -X TRACE http://targetsite.com/

# If enabled, response echoes the request:
# TRACE / HTTP/1.1
# Host: targetsite.com
# Cookie: session=abc123   ← exposed
```

TRACE being enabled is a Low/Info finding on its own, but combined with XSS (Cross-Site Tracing / XST), it can expose HttpOnly cookies via JavaScript — making it a Medium finding.

### Bypassing 403 on admin endpoints

When `/admin` returns 403, try:

```bash
# HTTP method override
POST /admin HTTP/1.1
X-HTTP-Method-Override: GET

# URL variations
/admin/          # trailing slash
/ADMIN           # uppercase
/admin/.         # dot suffix
/%2fadmin        # URL encoded slash
/admin..;/       # path confusion

# Headers that some proxies honor
X-Original-URL: /admin
X-Rewrite-URL: /admin
X-Forwarded-For: 127.0.0.1
X-Custom-IP-Authorization: 127.0.0.1
```

---

_@kayShahbaaz (kayn0x)_
