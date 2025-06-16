# JWT Buwana Federation & OpenID Architecture

## The Vision: Unified Identity with OpenID

While our JWT login system provides strong single sign-on (SSO) for individual apps, our broader goal is to federate authentication across the entire Buwana app ecosystem. This means:

* One login = access to all connected Buwana apps.
* A unified identity (`sub`) across apps via OpenID.
* Scopes and claims respected by each application as per their needs.

This is achieved by following the **OpenID Connect** (OIDC) standard layered on top of OAuth2. JWT serves as the token format to carry identity claims between parties.

## Core Concepts

* **Authorization Server**: Buwana Auth (gem master!) issues signed JWTs.
* **Resource Servers**: The Buwana apps validate the JWTs and authorize access.
* **JWKS Endpoint**: Serves public keys to verify JWTs.
* **Bearer Token**: A JWT passed in the `Authorization` header, scoped to what data the app can access.
* **Scopes**: Define what data the app can access (`email`, `profile`, `buwana:earthlingEmoji`, etc).
* **sub (Subject)**: A universal, stable identifier for the user across apps (`buwana_{id}` or `open_id`).

## Buwana App JWT Flow

1. **User logs in** via `login-jwt.php`, providing credentials + `client_id`.
2. `login_process_jwt.php` authenticates, then:

   * Fetches `jwt_private_key` from `apps_tb`.
   * Generates a JWT containing claims + scopes.
   * Stores the JWT in session.
3. JWT is used:

   * Automatically in the session for other Buwana apps.
   * Via Bearer token for API requests like `/api/userinfo.php`.
4. Apps verify token using the JWKS endpoint: `.well-known/jwks.php?client_id=...`

## Federation Through OpenID

To fully embrace OIDC federation, we:

* Use a stable `sub` claim across apps.
* Provide OpenID-compliant scopes.
* Implement a `userinfo` endpoint.
* Maintain per-app JWT signing keys (rotatable).
* Serve a JWKS for each app so validation is secure and decentralized.

## File Highlights

* `login_process_jwt.php`: Validates user, issues JWT, supports app-specific keys and scopes.
* `.well-known/jwks.php`: Public key discovery for JWT validation.
* `api/userinfo.php`: Validates Bearer token and returns claims.
* Session logic in `dashboard.php`, `logout.php` supports SSO re-use.

## Remaining Work

* [ ] Implement token refresh logic (expires in 1h currently).
* [ ] Add `/.well-known/openid-configuration` discovery endpoint.
* [ ] Add support for `nonce` and `state` for frontend OIDC compliance.
* [ ] Create admin tool for rotating and managing app keys.
* [ ] Add auditing/logging for token issuance and usage.
* [ ] Write automated test suite for JWT issuance and validation.

By adopting these standards, Buwana becomes a true federated authentication provider. One identity. Many apps. No login fatigue.

And yes... all powered by your enchanted diamond ring. ✨
