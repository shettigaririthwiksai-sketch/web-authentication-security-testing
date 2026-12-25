# Practical Task Guide

## Before starting
- Use only the assigned lab, your own application, or a target with explicit written permission.
- Record the lab name, base URL, date, browser, Burp version, and relevant lab settings.
- Use test accounts and synthetic data.
- Redact passwords, cookies, bearer tokens, OAuth codes, reset links, and personal information from screenshots.

## Task 1 — Authentication Mechanics Walkthrough
1. Open the authorized lab login page.
2. In Burp Proxy HTTP history or browser Developer Tools → Network, observe a normal login using a test account.
3. Record the request method, endpoint, relevant parameter names, response status, and redirect behavior. Do not record the password value.
4. Inspect the response and subsequent requests to identify whether a session cookie or token is issued.
5. Compare the generic response for an invalid username with the response for a valid username and incorrect password.
6. Make only a small number of controlled failed attempts and record whether throttling, delay, CAPTCHA, or temporary lockout occurs.
7. Check whether the login page and credential submission use HTTPS.
8. Save redacted screenshots and write observations in the findings template.

**Explain:** Authentication verifies identity; authorization determines what an authenticated identity is allowed to access. A session cookie/token helps the application associate later requests with the authenticated session.

## Task 2 — Username Enumeration & Brute-Force Resilience
1. In the lab, select one known test username and one deliberately invalid username.
2. Submit comparable invalid login attempts and compare response wording, status code, response length, and any visible timing difference.
3. If the lab specifically permits it, use Burp Intruder with a very short, controlled list against a lab-only test account. Do not automate attempts against public services.
4. Observe whether rate limiting, progressive delays, CAPTCHA, or account lockout is applied.
5. Record the exact signal, if any, that distinguishes a valid username. If none is observed, state that no signal was observed under the tested conditions.
6. Recommend generic error messages, rate limiting, monitoring, MFA, and carefully designed lockout controls that do not enable denial-of-service against users.

## Task 3 — Password Reset Flow Security Review
1. Use the lab's forgot-password feature with a test account you control.
2. Observe the reset email/link through the lab-provided mechanism. Do not publish the token or full reset URL.
3. Record only non-sensitive properties: approximate token length, whether it appears random, expiry behavior, and whether it is single-use.
4. Complete a reset, then check in the lab whether the same link can be used again.
5. If the lab explicitly supports it, assess whether an altered Host header changes the generated reset-link host. Do not test this on a real third-party service.
6. Recommend cryptographically random, sufficiently long, single-use, short-lived tokens; secure storage; HTTPS; generic responses; and invalidation after use or password change.

## Task 4 — OAuth Login Flow Walkthrough
1. Use a public demo or lab flow with your own test account, or an authorized OAuth test application.
2. Observe the authorization redirect in DevTools or Burp.
3. Identify `redirect_uri`, `state`, and `scope` in the authorization request. Record parameter names and safe, non-secret values only.
4. Follow the redirect to the identity provider, consent step (if present), and callback.
5. Identify where the authorization code is returned. Never publish a live code, access token, refresh token, or ID token.
6. Explain that the client exchanges the authorization code for tokens through the configured token endpoint. For modern applications, Authorization Code Flow with PKCE is recommended for public clients.
7. Explain that `state` helps bind the callback to the initiating browser session and mitigates request-forgery/login-CSRF risks; `redirect_uri` must be strictly validated; `scope` limits requested access.

## Task 5 — Consolidated report
Summarize the verified results from Tasks 1–4, compare traditional first-party login with OAuth-based sign-in, and list three questions for deeper testing. Do not claim a vulnerability unless your evidence demonstrates it.

## Screenshot checklist
- Task 1: login request/response with secrets redacted; session cookie/token metadata; error comparison; HTTPS indication.
- Task 2: username comparison; controlled Intruder configuration/results with credentials hidden; rate-limit observation.
- Task 3: reset flow and token properties with token fully hidden; single-use test outcome.
- Task 4: authorization redirect with `redirect_uri`, `state`, and `scope` labelled; callback with code fully hidden.
