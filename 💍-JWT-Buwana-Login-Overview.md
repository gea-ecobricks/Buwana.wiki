## 💎 How It Works (With a Bit of Magic) 💫💍💎✅

Imagine the Buwana JWT login system as a magical diamond ring on your finger.💎

But not just any ring! 🧙‍♂️

This one can only be crafted by the wise village gem master. 🪄 That gem master? It’s the Buwana Authentication Server.

When you first arrive at the gates of the Buwana App Village, a gatekeeper asks for your documents and a secret phrase. If all checks out, you're escorted to the village gem master who sizes you up and crafts — on the spot — a unique diamond ring just for your visit!  This is your JSON Web Token. 💍

Each diamond has an engraving visible to all: your name, village ID, and what areas you're allowed to enter (your permissions). 💎 But here’s the trick — the way the diamond is cut follows a secret magical geometry known only to the gem master. No one else can recreate it. If someone tries to forge or tweak the ring, the signature geometry gets ruined, and the ring loses its magic.  At any point, anyone can consult the gem master and he can confirm with one glance, that yes or no, the ring is legit!

As you wander the village, you flash your diamond ring to any App. They read the engravings and test the cut’s geometry against the village registry of legit cuts (the JSON Web Keys) and say:

> “Yup, the geometry looks legit! Your ring is good.  You may enter.”

So, what’s happening behind the sparkle?

💠 Your Buwana login produces a secure JWT — your diamond ring.

🪪 The ring contains readable info like your name, ID, and access permissions (the claims).

🔐 It’s cryptographically signed with Buwana’s private key — the gem master's secret geometry.

🪞 Any Buwana app can verify the geometry and ring's legitimacy using the public key (JWK) — the registry of cuts.

## Detailed Breakdown

### The Login Comes First

The user's password is the gatekeeper — the first and only real proof that the person trying to log in is who they claim to be. It kicks off the whole JWT magic show. Here's how it fits into the plot:

1. **Credential Verification**

   When a user enters their credential\_key (email, etc.) and password on `login-jwt.php`, that data gets sent to `login_process_jwt.php`.

   This script checks the credential\_key exists and verifies the password against the `password_hash` stored in `users_tb`.

✅ **If the password matches:** We proceed to JWT creation.

❌ **If it doesn’t:** We stop dead and return an error like `invalid_password`.

2. **JWT Creation & Trust**

   Only after password verification succeeds do we generate the JWT (that sparkly, magical, diamond-ring token).

   That token says:

   > “I’m this user. I passed the password test. You can trust me.”

   It's the password verification that gives the JWT credibility — like a royal seal on a decree. Without it, anyone could just claim to be anyone.

3. **Session Trust Chain**

   Once logged in, you store the JWT in the session.

   Any future app in the Buwana network can verify the JWT using the public key.

   They trust the JWT because they trust that the password check happened at Buwana Central.

**TL;DR:**

* The password is what authenticates the user.
* The JWT is the badge that proves it happened.
* Every app that trusts the badge is trusting that the password was legit.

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
