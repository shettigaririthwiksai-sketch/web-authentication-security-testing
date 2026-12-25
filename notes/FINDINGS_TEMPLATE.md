# Findings and Evidence Log

> Fill this in only after performing the tests. Never paste passwords, full cookies, access/refresh tokens, OAuth authorization codes, reset tokens, or personal data.

## Test environment
- Lab/application:
- Lab URL:
- Date and time:
- Browser:
- Burp Suite / DevTools version:
- Test account alias (not the real email):

## Task 1 — Authentication mechanics
- Login endpoint and method:
- HTTPS observed? Evidence:
- Session mechanism observed (cookie/token/other):
- Relevant cookie attributes observed (e.g. Secure, HttpOnly, SameSite; values only):
- Invalid username response:
- Valid username + wrong password response:
- Were the responses distinguishable?
- Rate limiting / delay / CAPTCHA / lockout observed:
- Screenshot filenames:
- Observation and interpretation:

## Task 2 — Enumeration and brute-force resilience
- Invalid username response status/length:
- Known test username response status/length:
- Timing comparison method and observation:
- Was a username-validity signal found? Explain:
- Controlled lab-only attempt count:
- Rate limiting / lockout behavior:
- Screenshot filenames:
- Recommended remediation:

## Task 3 — Password reset
- Reset flow used:
- Token appears sufficiently long/random? (Do not include token):
- Expiry observed:
- Reuse after successful reset allowed?:
- Host-header behavior (only if lab supports test):
- Screenshot filenames (token must be fully redacted):
- Secure design recommendations:

## Task 4 — OAuth
- Provider / lab:
- `redirect_uri` purpose and observed configuration:
- `state` present?:
- `scope` values (non-sensitive):
- Callback behavior:
- Authorization code returned? (Do not include code):
- What risk would arise if `state` were missing?:
- Screenshot filenames:
- Notes:

## Task 5 — Consolidated analysis
- Main learning from Tasks 1–2:
- Password reset summary:
- OAuth summary:
- Authentication vs OAuth comparison:
- Three follow-up questions:
  1.
  2.
  3.

## Evidence quality check
- [ ] Screenshots are from the authorized lab.
- [ ] Passwords and all tokens/codes are hidden.
- [ ] Each screenshot has a caption and matching observation.
- [ ] Findings distinguish observed facts from assumptions.
- [ ] No unsupported vulnerability claims are made.
