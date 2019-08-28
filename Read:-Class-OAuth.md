## OAuth

**Roles**
* Third-Party Application: "Client"
* API: "Resource Server"
* Authorization Server
* User: "Resource Owner"

**Creating an app**
* will only redirect users to a registered URI
* HTTP redirect URIs must be protected with TLS security
* service will only redirect to URIs beginning with "https"

**Authorization**
* OAuth 2 provides several "grant types"
   * **Authorization** Code for apps running on a web server, browser-based and mobile apps
   * **Password** for logging in with a username and password
   * **Client** credentials for application access
   * **Implicit** was previously recommended for clients without a secret, but has been superseded by using 
     the Authorization Code grant with no secret.

**Token Exchange**
* grant_type=authorization_code - The grant type for this flow is authorization_code
* code=AUTH_CODE_HERE - This is the code you received in the query string
  redirect_uri=REDIRECT_URI - Must be identical to the redirect URI provided in the original link
* client_id=CLIENT_ID - The client ID you received when you first created the application
* client_secret=CLIENT_SECRET - Since this request is made from server-side code, the secret is included