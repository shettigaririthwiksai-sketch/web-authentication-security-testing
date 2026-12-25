# Authentication & OAuth Foundations
**Unlox Minor Project — Consolidated Report**

**Student name:** [ADD YOUR NAME]  
**Roll number:** [ADD YOUR ROLL NUMBER]  
**Branch / Year:** [ADD BRANCH AND YEAR]  
**Lab used:** [ADD AUTHORIZED LAB]  
**Date of testing:** [ADD DATE]

## 1. Introduction and objectives
Authentication is the process of verifying a user's identity before access is granted. Web applications commonly use login forms, passwords, multi-factor authentication, session cookies, and tokens. This project studies login mechanics, session management, username enumeration, brute-force resilience, password-reset security, and OAuth-based sign-in. All practical work must be performed only in an authorized training environment.

The objectives are to understand login and session mechanisms; identify possible username-enumeration signals; observe rate limiting and account-lockout controls; review password-reset token security; understand OAuth authorization codes, redirect URIs, state, and scope; and analyse authentication traffic using Burp Suite or browser Developer Tools.

## 2. Authentication mechanics and enumeration (Tasks 1–2)
**Environment and method:** [ADD LAB, URL, DATE, AND TOOL]. I observed a login request and its response using [Burp Suite / browser Developer Tools]. The login request used [ADD METHOD AND ENDPOINT]. After successful authentication, the application established a session using [ADD COOKIE / TOKEN / OTHER]. The relevant security attributes observed were [ADD OBSERVATIONS; do not include secret values].

I compared the response for an invalid username with the response for a known test username and incorrect password. The responses [were / were not] distinguishable by [message / status code / response length / timing]. Under the controlled lab test, rate limiting or lockout [was / was not] observed after [ADD NUMBER] attempts. The login flow used [HTTPS / HTTP]; HTTPS protects credentials and session data in transit against network interception.

**Analysis:** Different messages or response characteristics can disclose whether an account exists. Generic authentication errors, rate limiting, monitoring, MFA, and safe lockout or progressive-delay policies can reduce this risk. Authentication confirms identity, while authorization decides which resources that identity may access.

**Evidence:** [ADD SCREENSHOT FILENAMES AND CAPTIONS. Redact credentials and session values.]

## 3. Password-reset review (Task 3)
I initiated the forgot-password process for a lab test account. The reset token appeared [ADD NON-SENSITIVE DESCRIPTION OF LENGTH/RANDOMNESS]. Its expiry behavior was [ADD OBSERVATION], and after a successful reset the previous link [could / could not] be reused. Host-header behavior was [TESTED / NOT SUPPORTED BY THE LAB / NOT TESTED].

A secure reset design should use a cryptographically random, sufficiently long token; store it securely; set a short expiry; make it single-use; invalidate it after use or a password change; send links only over HTTPS using a trusted configured host; avoid revealing whether an account exists; and notify the user after a password change.

**Evidence:** [ADD SCREENSHOT FILENAMES. Completely hide reset links and tokens.]

## 4. OAuth walkthrough (Task 4)
I observed an OAuth sign-in flow using [ADD PROVIDER OR LAB] and [Burp Suite / browser Developer Tools]. The authorization request contained [ADD OBSERVED CONFIGURATION] for `redirect_uri`, `state`, and `scope`. The callback returned [authorization code / other result]. No live authorization code or token is included in this report.

The `redirect_uri` specifies where the provider sends the browser after authorization and must be strictly validated. The `state` value links the response to the login attempt initiated by the client and helps protect against request-forgery and login-CSRF attacks. The `scope` parameter describes the access being requested. In the Authorization Code Flow, the client exchanges the authorization code for tokens. PKCE adds protection against interception of the code, especially for public clients.

**Evidence:** [ADD REDIRECT-CHAIN SCREENSHOT FILENAMES. Hide the authorization code and all tokens.]

## 5. Traditional authentication and OAuth comparison
Traditional first-party authentication usually verifies credentials directly with the application, which then creates its own session. OAuth-based sign-in redirects the user to an authorization server or identity provider and returns an authorization result to the client. OAuth is an authorization framework; OpenID Connect adds an identity layer for authentication. In both approaches, the application must protect sessions, validate inputs, use HTTPS, and enforce authorization checks.

| Area | Traditional login | OAuth-based sign-in |
|---|---|---|
| Credential entry | Usually at the application | At the provider |
| Main flow | App verifies credentials | Redirect, authorization, callback, code exchange |
| Session | App creates its session | App still creates its own session after validating the result |
| Key risks | Weak passwords, enumeration, session flaws | Redirect URI flaws, state/CSRF issues, code/token exposure |
| Important controls | MFA, secure password storage, rate limits, secure cookies | Exact redirect URI validation, state, PKCE, scope minimization, secure token handling |

## 6. Conclusion and further questions
This project demonstrates how web authentication establishes a user's identity and how sessions maintain that identity across requests. It also highlights why generic errors, rate limiting, secure reset tokens, HTTPS, and correct OAuth validation are important. Actual weaknesses must be reported only when supported by the collected lab evidence.

**Three topics to investigate further:**
1. How do session rotation and session invalidation reduce session-fixation and session-hijacking risks?
2. How does PKCE protect an OAuth authorization code, and how should a client validate an ID token when using OpenID Connect?
3. How can applications balance account lockout, rate limiting, and usability without creating denial-of-service opportunities?

## References
- Unlox, *Minor Project: Authentication & OAuth Foundations* (project brief supplied for this assignment).
- PortSwigger Web Security Academy: https://portswigger.net/web-security
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- OAuth 2.0 Security Best Current Practice (RFC 9700): https://www.rfc-editor.org/rfc/rfc9700
