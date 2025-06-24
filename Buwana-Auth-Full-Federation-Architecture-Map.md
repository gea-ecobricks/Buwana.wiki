<html><head></head><body><h1>Buwana Full Federation Architecture Map</h1>
<hr>
<h2>1. Actors &amp; Apps</h2>

Actor | Role
-- | --
Earthcal (public client) | Frontend-only browser-based PKCE app
GoBrik / internal Buwana apps (confidential clients) | Backend-server apps using client_secret
Buwana Authorization Server | Central SSO, OIDC, OAuth2 server


<hr>
<h2>5. Login Flow Summary (PKCE)</h2>
<ol>
<li>
<p>Earthcal calls <code>createJWTloginURL()</code> generating PKCE challenge, state, nonce</p>
</li>
<li>
<p>User redirected to <code>buwana.ecobricks.org/auth/authorize</code></p>
</li>
<li>
<p>If not logged in, redirected to <code>/en/login.php</code></p>
</li>
<li>
<p>Credentials validated, returns to <code>/auth/authorize</code></p>
</li>
<li>
<p>Authorization code issued, redirect back to Earthcal <code>/auth/callback</code></p>
</li>
<li>
<p>Code exchanged at <code>/auth/token</code> (PKCE verified)</p>
</li>
<li>
<p>ID token + Access token issued</p>
</li>
<li>
<p>Earthcal validates ID token using JWKS</p>
</li>
<li>
<p>Optional call to <code>/auth/userinfo</code> for full profile</p>
</li>
</ol>
<hr>
<h2>6. Security Layers</h2>
<ul>
<li>
<p>CSRF protection via <code>state</code> parameter</p>
</li>
<li>
<p>Replay protection via <code>nonce</code></p>
</li>
<li>
<p>PKCE protection for public clients</p>
</li>
<li>
<p>JWT RS256 signing (per-app keys)</p>
</li>
<li>
<p>Public keys exposed via JWKS</p>
</li>
<li>
<p>Full server-side token validation</p>
</li>
</ul>
<hr>
<h2>7. Multi-Language Support</h2>
<ul>
<li>
<p><code>/en/login.php</code></p>
</li>
<li>
<p><code>/fr/login.php</code></p>
</li>
<li>
<p><code>/id/login.php</code></p>
</li>
<li>
<p><code>/es/login.php</code></p>
</li>
<li>
<p><code>/de/login.php</code></p>
</li>
<li>
<p><code>/zh/login.php</code></p>
</li>
<li>
<p><code>/ar/login.php</code></p>
</li>
</ul>
<hr>
<h2>Summary</h2>
<p>Buwana now operates as a fully standards-compliant OAuth 2.1 + OpenID Connect federation platform, capable of securely onboarding multiple apps and serving both public browser-based and confidential server-side clients.</p></body></html>