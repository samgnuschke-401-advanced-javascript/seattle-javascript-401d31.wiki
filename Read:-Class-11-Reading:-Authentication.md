### Basic access authentication

** Basic access authentication**
* method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request
* in the form of Authorization: Basic <credentials>

** Security**
* BA mechanism provides no confidentiality protection for the transmitted credentials
* encoded with Base64 in transit, but not encrypted or hashed
* typically used in conjunction with HTTPS to provide confidentiality

** Protocol**
* Server Side
* must respond appropriately to unauthenticated requests
* To unauthenticated requests, the server should return a response whose header contains a HTTP 401 error.
* Client Side
* When the user agent wants to send authentication credentials to the server, it may use the Authorization field
* username and password are combined with a single colon (:)
* 
