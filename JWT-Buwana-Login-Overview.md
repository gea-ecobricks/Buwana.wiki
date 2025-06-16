## 💎 How It Works (With a Bit of Magic)

Imagine the Buwana JWT login system as a magical diamond ring on your finger — but not just any ring. This one can *only* be crafted by the wise village gem master. That gem master is the Buwana Authentication Server.

Each ring is uniquely cut with a secret pattern, representing your identity and permissions. No one can tamper with it without shattering the diamond — that’s cryptographic security, baby. Now, when you strut into any app in the Buwana village, you flash your diamond ring. That app checks the cut, cross-references it with the public registry of diamonds (our JWKS), and says:

> “Yup, you’re on the list. Come on in!”

So, what’s happening behind the sparkle?

* Your Buwana login produces a secure JWT (your ring).
* It contains encoded info like who you are and what you can access (based on the app's scopes).
* It’s signed with a private key known only to Buwana (💎 the secret pattern!).
* Any Buwana app can verify it using the JWK public key check (the village registry).

## Detailed Breakdown

* **Login Page (`login-jwt.php`)**: Accepts credentials and client ID, validates user, and kicks off the JWT creation process.
* **Login Processor (`login_process_jwt.php`)**: Validates credentials against `users_tb`, fetches app info from `apps_tb`, and signs a JWT using the app's private key. It also updates login stats and connection tracking.
* **JWKS Endpoint (`.well-known/jwks.php`)**: Serves public keys so apps can verify JWTs. It's like the public diamond registry.
* **Validation Script (`processes/validate-test.php`)**: Handy test file to validate tokens against the JWKS.
* **User Info Endpoint (`api/userinfo.php`)**: Takes a Bearer token (the JWT), verifies it, and returns user info according to the scopes requested.
* **Session Storage**: Stores JWT in the session so multiple apps can re-use the login info.

## JWT Session Sharing

If a user logs into one app, the same session allows access to others — because the JWT acts as a reusable key. It’s like having one enchanted ring that opens many doors.

## Files We’ve Added

* `login_process_jwt.php`
* `login-jwt.php`
* `.well-known/jwks.php`
* `processes/validate-test.php`
* `api/userinfo.php`
* Session handling tweaks in `dashboard.php`
* Logout logic updated to clear session vars (`logout.php`)

This setup gives us true Buwana SSO power — magic ring and all. ✨
