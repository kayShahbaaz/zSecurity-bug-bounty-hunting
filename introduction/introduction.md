# Introduction To Bug Bounty Hunting

## Course Introduction

Bug bounty hunting is finding security vulnerabilities in real applications and getting paid for it. Companies run bug bounty programs — they invite researchers to test their systems and reward valid findings with cash, recognition, or both.

The difference between this and a standard web hacking course: everything here is done against real targets on real platforms. The methodology, mindset, and tools are geared toward finding bugs that actually get paid out — not just exploiting deliberately broken lab apps.

---

## Introduction to Bug Hunting

### What makes bug bounty different from a pentest

A pentest has a defined scope, timeline, and deliverable. Bug bounty is open-ended — I can test when I want, as long as I want, and only get paid if I find something valid.

This changes the approach:
- **Depth over breadth** — focus heavily on a specific target rather than scanning everything
- **Creativity matters** — the easy bugs are already found. Real payouts come from chaining low-severity issues, finding edge cases, and thinking differently
- **Read the program policy** — scope, excluded endpoints, and severity ratings all affect whether a report gets paid

### The bug bounty workflow

```
1. Choose a program (HackerOne, Bugcrowd, Intigriti, etc.)
2. Read the scope and policy carefully
3. Enumerate the target — map all endpoints, parameters, functionality
4. Test systematically — check each vulnerability class
5. Confirm and document the finding
6. Write a clear, reproducible report
7. Submit and respond to triage
```

### Severity ratings (CVSS-based)

| Severity | CVSS | Payout range (varies by program) |
|---|---|---|
| Critical | 9.0–10.0 | $5,000–$50,000+ |
| High | 7.0–8.9 | $1,000–$10,000 |
| Medium | 4.0–6.9 | $200–$1,000 |
| Low | 0.1–3.9 | $50–$200 |
| Info | 0 | Usually $0 |

---

## What is a Website?

A website is a collection of files and logic served over HTTP/HTTPS. Understanding the stack is the foundation for finding bugs in it.

### The request-response cycle

```
Browser → HTTP Request → Web Server → Backend Code → Database
                                             ↓
Browser ← HTTP Response ← Web Server ← Backend Code
```

Every step in this chain is a potential vulnerability surface.

### What I control as an attacker

- URL parameters
- POST body data
- HTTP headers (User-Agent, Referer, X-Forwarded-For, Cookie, Origin)
- File uploads (filename, content, MIME type)
- WebSocket messages
- JSON/XML request bodies
- GraphQL queries

Every piece of user-controlled input is an injection point. The question for each: does the server process this unsafely?

### HTTP methods

| Method | Use | Notes |
|---|---|---|
| GET | Retrieve data | Parameters in URL |
| POST | Send data | Parameters in body |
| PUT | Replace resource | Often used in REST APIs |
| PATCH | Partial update | REST APIs |
| DELETE | Remove resource | REST APIs |
| OPTIONS | List allowed methods | Can reveal attack surface |
| TRACE | Debug — echoes request | Can expose cookies (XST attack) |

---


_@kayShahbaaz (kayn0x)_
