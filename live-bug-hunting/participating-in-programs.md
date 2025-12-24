# Participating in Bug Bounty Programs

## Hacker1 Overview

HackerOne is one of the largest bug bounty platforms. Companies host their programs there and I submit findings through the platform.

### Getting started

```
1. Create account at hackerone.com
2. Complete your profile — photo, bio, skills
3. Browse programs: hackerone.com/programs
```

### Program types

| Type | Description |
|---|---|
| Public | Open to all — anyone can submit |
| Private | Invitation only — earn invites by reputation |
| VDP (Vulnerability Disclosure) | No cash reward, just recognition/thanks |
| Live hacking events | Time-limited group hunts, big payouts |

### Filtering programs

```
Sort by: Signal (quality of reports they respond to)
Filter by: Asset type (web, mobile, API)
Filter by: Bounty range
Look for: Response efficiency (how fast they triage)
```

New hunters should start with programs that have:
- Clear scope
- Good response times
- Recent activity (recent resolved reports)
- Not too competitive (massive companies have thousands of hunters on them)

---

## Bug-Bounty Overview

### Other major platforms

| Platform | Notes |
|---|---|
| HackerOne | Largest, most programs, good for beginners |
| Bugcrowd | Second largest, strong enterprise clients |
| Intigriti | European-focused, growing fast |
| Synack | Vetted researchers only, high payouts |
| YesWeHack | European platform |
| Open Bug Bounty | No platform fees, direct payouts |

### Private programs

Many companies run private programs not listed on public platforms. Find them by:
- Checking company security pages (`company.com/security`)
- Twitter/LinkedIn posts from security teams
- `responsiblevdisclosure.com` directory

### Scope

The scope document defines what I can and cannot test:

```
In scope:
  *.targetsite.com (all subdomains)
  api.targetsite.com
  iOS app (com.targetsite.app)

Out of scope:
  staging.targetsite.com
  legacy.targetsite.com
  Third-party software
  Denial of Service
  Physical attacks
```

> Testing out-of-scope targets can get my account banned and expose me to legal risk. Always read the scope carefully.

### What makes a good target for a beginner

```
✓ Clear, broad scope (*.company.com)
✓ Active — recent "resolved" reports in public activity
✓ Reasonable response time (< 3 days average)
✓ Pays for medium+ severity
✗ Avoid: scope limited to one domain, very old last activity, no cash bounty
```

---

## Submitting a Bug Report

A good report gets triaged quickly, rated accurately, and paid. A bad report gets closed as informational or duplicate.

### Report structure

**Title** — one sentence that describes the vulnerability precisely:

```
Good:  Stored XSS in user profile bio field leads to session cookie theft
Good:  IDOR in /api/v1/users/{id}/profile allows reading any user's private data
Bad:   XSS found
Bad:   Security issue on your website
```

**Severity** — your assessment with justification:

```
Severity: High
CVSS: 8.1
Justification: This vulnerability allows an unauthenticated attacker to read any user's private 
profile data including email, phone, and address by changing the user ID parameter.
```

**Description** — explain what the vulnerability is and why it's a security issue:

```
The /api/v1/users/{id}/profile endpoint does not verify that the authenticated user 
is requesting their own profile. By changing the numeric ID parameter, I was able 
to read private profile data belonging to other users.
```

**Steps to reproduce** — exact, numbered, reproducible:

```
1. Log in as user A (test1@example.com / password123)
2. Navigate to your profile page
3. Open Burp Suite and intercept the following request:
   GET /api/v1/users/42/profile HTTP/1.1
   Host: targetsite.com
   Cookie: session=USER_A_SESSION_COOKIE
4. Change the user ID from 42 to 1
5. Forward the request
6. Observe the response contains user ID 1's private data (admin's profile)
```

**Impact** — what can an attacker do with this?

```
An attacker with a valid account can enumerate all user IDs and extract private profile 
data for every user on the platform, including email addresses, phone numbers, and 
physical addresses. This constitutes a mass data breach.
```

**Supporting evidence** — screenshots, video, Burp request/response:

```
Attach:
- Screenshot of the modified request in Burp
- Screenshot of the response showing another user's data
- Screen recording if the flow is complex
```

### What makes reports get rejected

```
✗ Not reproducible — unclear steps, missing auth details
✗ Out of scope — tested a domain not in scope
✗ Duplicate — same bug reported by someone else already
✗ Informational — real but no security impact
✗ Not a vulnerability — expected behavior misunderstood
✗ Missing evidence — no proof it works
```

### After submitting

```
Triage → program validates the report
Accepted → moved to "triaged" state
Patched → fix deployed
Closed + bounty paid → money arrives (usually days to weeks after patch)
```

If the triage team misunderstands the impact — respond professionally with additional clarification. Never be aggressive. The relationship with the program matters for repeat payouts.

---


_@kayShahbaaz (kayn0x)_
