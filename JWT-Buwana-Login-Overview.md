## 💎 How It Works (With a Bit of Magic)

Imagine the Buwana JWT login system as a magical diamond ring on your finger — but not just any ring. This one can *only* be crafted by the wise village gem master. That gem master is the Buwana Authentication Server.

When you enter the Buwana App Village you must first pass by the gate keeper.  He inspects your documents and you whisper the secret words in his ear.  If your doc and words are right, you pass! Through the gate, you are taken directly to the village gem master.  He sizes you up and makes you then and there a magic ring.   Each ring is uniquely cut with a secret pattern, representing your identity and village permissions. No one can tamper with it without shattering the diamond — that’s cryptographic security, baby. Now, as you walk out of his shop and strut around the village square, you can enter any App you want. You flash your diamond ring. That app checks the cut, cross-references it with the public registry of diamonds (our JWKS), and says:

> “Yup, you’re on the list. Come on in!”

So, what’s happening behind the sparkle?

* Your Buwana login produces a secure JWT (your ring).
* It contains encoded info like who you are (your name and id number) and what you can access (based on the app's scopes).
* It’s signed with a private key known only to Buwana (💎 the secret pattern!).
* Any Buwana app can verify it using the village registry (the JWK public key check API).


## Detailed Breakdown

### The Login Comes First

The user's password is the gatekeeper — the first and only real proof that the person trying to log in is who they claim to be. It kicks off the whole JWT magic show. Here's how it fits into the plot:
1. Credential Verification

    When a user enters their credential_key (email, etc.) and password on login-jwt.php, that data gets sent to login_process_jwt.php.

    This script checks the credential_key exists and verifies the password against the password_hash stored in users_tb.

✅ If the password matches:
We proceed to JWT creation.

❌ If it doesn’t:
We stop dead and return an error like invalid_password.
2. JWT Creation & Trust

    Only after password verification succeeds do we generate the JWT (that sparkly, magical, diamond-ring token).

    That token says:

        “I’m this user. I passed the password test. You can trust me.”

It's the password verification that gives the JWT credibility — like a royal seal on a decree. Without it, anyone could just claim to be anyone.
3. Session Trust Chain

    Once logged in, you store the JWT in the session.

    Any future app in the Buwana network can verify the JWT using the public key.

    They trust the JWT because they trust that the password check happened at Buwana Central.

TL;DR:

    The password is what authenticates the user.
    The JWT is the badge that proves it happened.
    Every app that trusts the badge is trusting that the password was legit.

Without that password check? The JWT is just a pretty rock with no sparkle 💀.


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
