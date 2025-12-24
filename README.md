# zSecurity - Bug Bounty Hunting

Personal study notes for the zSecurity Bug Bounty Hunting course. Covers information disclosure, broken access control, path traversal, CSRF, OAuth 2.0, OS command injection, XSS (all variants), SQL injection, SSRF, XXE, live bug hunting methodology, and how to submit reports.

> These notes are for learning and ethical/authorized security testing only.

---

## Repo Structure

```
zSecurity-bug-bounty-hunting/
│
├── README.md
│
├── introduction/
│   └── introduction.md
│
├── information-disclosure/
│   └── information-disclosure.md
│
├── access-control/
│   ├── broken-access-control.md
│   └── path-traversal.md
│
├── csrf-and-oauth/
│   ├── csrf.md
│   └── oauth2-vulnerabilities.md
│
├── injection/
│   ├── injection-intro.md
│   ├── os-command-injection.md
│   ├── xss-cross-site-scripting.md
│   ├── dom-xss.md
│   ├── xss-bypassing-security.md
│   ├── bypassing-csp.md
│   ├── sql-injection.md
│   ├── blind-sql-injection.md
│   └── time-based-blind-sqli.md
│
├── ssrf-and-xxe/
│   ├── ssrf.md
│   ├── ssrf-advanced.md
│   ├── ssrf-bypassing-security.md
│   ├── blind-ssrf.md
│   └── xxe-injection.md
│
└── live-bug-hunting/
    ├── live-bug-hunt.md
    └── participating-in-programs.md
```

----

## Brief Overview

### Introduction
- [Introduction To Bug Bounty Hunting](./introduction/introduction.md)
  - Course Introduction
  - Introduction to Bug Hunting
  - What is a Website?

---

### Information Disclosure
- [Information Disclosure Vulnerabilities](./information-disclosure/information-disclosure.md)
  - Introduction to Information Disclosure Vulnerabilities
  - Discovering Database Login Credentials
  - Discovering Endpoints & Sensitive Data
  - Introduction to HTTP Status Codes
  - Employing the Hacker / Bug Hunter Mentality to Discover Admin Login Information
  - Manipulating Application Behaviour Through the HTTP POST Method
  - Manipulating Application Behaviour Through the HTTP GET Method
  - Intercepting Requests With Burp Proxy

---

### Access Control
- [Broken Access Control Vulnerabilities](./access-control/broken-access-control.md)
  - Introduction to Broken Access Control Vulnerabilities
  - Cookie Manipulation
  - Accessing Private User Data
  - Discovering IDOR Vulnerabilities
  - Privilege Escalation with Burp Repeater
  - Debugging Flows with HTTP TRACE & Gaining Admin Access

- [Path / Directory Traversal Vulnerabilities](./access-control/path-traversal.md)
  - Introduction to Path Traversal & Basic Discovery
  - Bypassing Absolute Path Restriction
  - Bypassing Hard-coded Extensions
  - Bypassing Filtering
  - Bypassing Hard-coded Paths
  - Bypassing Advanced Filtering
  - Bypassing Extreme Filtering

---

### CSRF & OAuth
- [CSRF - Cross-Site Request Forgery](./csrf-and-oauth/csrf.md)
  - Discovering & Exploiting CSRF Vulnerabilities

- [OAUTH 2.0 Vulnerabilities](./csrf-and-oauth/oauth2-vulnerabilities.md)
  - Introduction to OAUTH 2.0
  - OAUTH 2.0 Basic Exploitation
  - Exploiting a Linking OAUTH 2.0 Flow Through CSRF
  - Exploiting a Login OAUTH 2.0 Flow Through CSRF

---

### Injection
- [Introduction to Injection Vulnerabilities](./injection/injection-intro.md)
  - Introduction to Injection Vulnerabilities

- [OS Command Injection](./injection/os-command-injection.md)
  - Discovering a Basic Command Injection Vulnerability
  - Discovering Blind Command Injection Vulnerabilities
  - Discovering Asynchronous Blind Command Injection Vulnerabilities
  - Using Burp Collaborator to Exploit Asynchronous Blind Command Injection

- [XSS - Cross Site Scripting](./injection/xss-cross-site-scripting.md)
  - Introduction to XSS Vulnerabilities & Its Types
  - Discovering a HTML Injection Vulnerability
  - Discovering Reflected & Stored XSS Vulnerabilities

- [DOM XSS Vulnerabilities](./injection/dom-xss.md)
  - Introduction to DOM XSS Vulnerabilities
  - Discovering a Reflected DOM XSS in a Link
  - Discovering a Reflected XSS in an Image Tag
  - Injecting Javascript Directly in a Page Script
  - Discovering XSS in a Drop-down Menu
  - Discovering XSS in AngularJS Application

- [XSS - Bypassing Security](./injection/xss-bypassing-security.md)
  - Bypassing Single-Quotes Filtering
  - Bypassing Advanced Filtering
  - Bypassing Server-Side Filtering
  - Bypassing Extreme Filtering with Burp Intruder

- [Bypassing Content Security Policy (CSP)](./injection/bypassing-csp.md)
  - Analysing the Target Application
  - Bypassing Basic Filtering
  - Discovering an XSS in a CSP Enabled Application

- [SQL Injection Vulnerabilities](./injection/sql-injection.md)
  - Introduction to SQL Injection Vulnerabilities
  - Discovering SQL Injections
  - Bypassing Admin Login Using Logical Operators
  - Selecting Data From the Database
  - Accessing The Database Admin Records

- [Blind SQL Injections](./injection/blind-sql-injection.md)
  - Discovering Blind SQL Injections
  - Enumerating Table & Column Names
  - Recovering Administrator Password With Burp Intruder
  - Using the Cluster-Bomb Attack to Recover Passwords

- [Time-Based Blind SQL Injection](./injection/time-based-blind-sqli.md)
  - Discovering Time-Based Blind SQLi
  - Extracting Data From the Database Using Time-Based Blind SQLi
  - Getting The Admin Password Using a Time-Based Blind SQLi

---

### SSRF & XXE
- [SSRF - Server-Side Request Forgery](./ssrf-and-xxe/ssrf.md)
  - Introduction to SSRF Vulnerabilities
  - Theory Behind SSRF Vulnerabilities & Their Impact
  - Discovering a Basic SSRF Vulnerability
  - Accessing Private (Admin) Resources Using an SSRF Vulnerability

- [SSRF - Advanced Exploitation](./ssrf-and-xxe/ssrf-advanced.md)
  - Advanced SSRF Discovery
  - Scanning & Mapping Internal Network & Services

- [SSRF - Bypassing Security](./ssrf-and-xxe/ssrf-bypassing-security.md)
  - Bypassing Blacklists
  - Bypassing Whitelists
  - Chaining Open Redirection with SSRF to Bypass Restrictive Filters

- [Blind SSRF Vulnerabilities](./ssrf-and-xxe/blind-ssrf.md)
  - Introduction to Blind SSRF Vulnerabilities
  - Discovering Blind SSRF Vulnerabilities
  - Exploiting Blind SSRF Vulnerabilities
  - Escalating Blind SSRF to a Remote Code Execution (RCE)

- [XXE (XML External Entity) Injection](./ssrf-and-xxe/xxe-injection.md)
  - Introduction to XXE Injection Vulnerabilities
  - What is XML?
  - Exploiting a Basic XXE Injection
  - Discovering an SSRF Through a Blind XXE

---

### Live Bug Hunting
- [2 Hour Live Bug Hunting](./live-bug-hunting/live-bug-hunt.md)
  - 2 Hour Live Bug Hunt Introduction
  - Overview of the Target
  - Discovering an Open Redirect Vulnerability
  - Discovering an XSS in the Response
  - Discovering an XSS in a HTML Comment
  - Discovering an XSS in a Date Picker
  - Broken Access Control in Booking Page
  - Analysing Application Files & Finding Sensitive Data
  - Discovering Endpoints Hidden In Code
  - Discovering an IDOR
  - Discovering Hidden Endpoints Using Regex
  - Discovering a Complex Stored XSS
  - Discovering Bugs in Hidden Elements
  - Discovering Bugs in Hidden Parameters

- [Participating in Bug Bounty Programs](./live-bug-hunting/participating-in-programs.md)
  - Hacker1 Overview
  - Bug-Bounty Overview
  - Submitting a Bug Report

---

_@kayShahbaaz (kayn0x)_
