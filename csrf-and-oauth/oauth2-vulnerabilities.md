# OAUTH 2.0 Vulnerabilities

## Introduction to OAUTH 2.0

OAuth 2.0 is an authorization framework that lets users grant third-party apps access to their resources without sharing passwords. "Sign in with Google/Facebook/GitHub" uses OAuth.

### The OAuth flow (Authorization Code grant)

```
1. User clicks "Sign in with Google" on targetapp.com
2. targetapp.com redirects to Google's authorization endpoint:
   https://accounts.google.com/o/oauth2/auth
     ?client_id=TARGET_CLIENT_ID
     &redirect_uri=https://targetapp.com/callback
     &response_type=code
     &scope=email+profile
     &state=RANDOM_STATE_TOKEN

3. User authenticates with Google and approves access
4. Google redirects to targetapp.com/callback?code=AUTH_CODE&state=STATE
5. targetapp.com exchanges the code for an access token:
   POST https://accounts.google.com/o/oauth2/token
     code=AUTH_CODE
     client_id=TARGET_CLIENT_ID
     client_secret=SECRET
     redirect_uri=https://targetapp.com/callback
6. Google returns access_token
7. targetapp.com uses access_token to fetch user's profile from Google API
8. User is logged in
```

The `state` parameter is the CSRF token for OAuth — it must match what was sent in step 2.

---

## OAUTH 2.0 Basic Exploitation

### Missing state parameter — CSRF on OAuth

If the `state` parameter is missing or not validated, the OAuth flow is vulnerable to CSRF.

**Attack: force a victim to link an attacker's account**

```
1. Attacker initiates OAuth flow with targetapp.com using their Google account
2. Before completing, intercept the Google redirect:
   https://targetapp.com/callback?code=ATTACKER_CODE&state=...
3. Drop the redirect — don't complete the flow yet
4. Send this URL to the victim (while they're logged into targetapp.com)
5. Victim visits the URL — their account gets linked to the attacker's Google
6. Attacker can now log in to the victim's targetapp.com account via Google
```

### open redirect_uri

The `redirect_uri` must exactly match the registered URI. If it can be manipulated:

```
# Registered: https://targetapp.com/callback
# Try: https://targetapp.com/callback/../attacker-controlled-path
#      https://targetapp.com/callback?redirect=https://evil.com
#      https://evil.com%23@targetapp.com/callback   (confused parser)
```

If `redirect_uri` can point to an attacker-controlled URL, the `code` gets sent there — and the attacker can exchange it for an access token (account takeover).

---

## Exploiting a Linking OAUTH 2.0 Flow Through CSRF

When OAuth is used to **link** an external account (not log in), CSRF on the linking flow can attach the attacker's external account to the victim's profile.

### The attack

```
1. Go to "Link your Google account" in targetapp.com settings
2. Intercept the OAuth flow initiation
3. Stop before the Google redirect back to targetapp.com
4. Get the CSRF PoC URL: targetapp.com/link-google/callback?code=ATTACKER_CODE
5. Send this to a logged-in victim
6. Victim's browser completes the request — their account is now linked to attacker's Google
7. Attacker logs in via "Sign in with Google" → gets access to victim's account
```

**Why this works:** the linking endpoint trusts whoever arrives with a valid code, without checking that it initiated the flow itself (missing state validation).

---

## Exploiting a Login OAUTH 2.0 Flow Through CSRF

When OAuth is used for **login** (no existing session required from the victim):

```
1. Attacker creates a targetapp.com account
2. Initiates "Sign in with Google" for their own Google account
3. Intercepts the callback URL before completion:
   https://targetapp.com/oauth/callback?code=ATTACKER_CODE&state=STATE
4. Sends this URL to the victim
5. If victim is logged out and visits this URL — they get logged in as the ATTACKER
6. Now attacker controls what the victim sees/does in the app
```

Or in reverse:

```
1. Attacker (as victim) initiates OAuth at targetapp.com
2. Sends the Google authorization URL to the victim
3. Victim logs into Google thinking they're signing in
4. Google redirects back to attacker's controlled callback
5. Attacker receives the victim's OAuth code
6. Attacker exchanges code → gets victim's access token → logs in as victim
```

### Practical checklist for OAuth testing

```
□ Is the state parameter present?
□ Is the state validated server-side?
□ Is redirect_uri validated strictly (exact match)?
□ Can redirect_uri be manipulated to point externally?
□ Are access tokens validated properly?
□ Is the token bound to the correct user/session?
□ Can a code be reused?
□ Is there a PKCE check (for mobile/SPA flows)?
```

---


_@kayShahbaaz (kayn0x)_
