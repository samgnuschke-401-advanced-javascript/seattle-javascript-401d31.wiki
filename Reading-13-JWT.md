## JsonWebToken

**Are JWT's secure**
* They can be signed, encrypted, or both
* If signed but no encrypted anyone can read the contents of the token
   * Without the key you cant change it though
* JWT is more about validation than encryption



* they are for Authorization and information exchange

**JWT Structure**
1. Header    (x)
2. Payload   (y)
3. Signature (z)
* JWT will look like this       xxxxxxx.yyyyyyyyy.zzzzzzzzzz