Yes. Class 07 is the natural next step after the Basic Authentication work you just completed in Class 06. The central topic changes from sending username/password credentials to using Bearer Authorization with JSON Web Tokens (JWTs).
Main takeaway from Class 07
In Class 06, the user proved their identity with a username and password. In Class 07, after the user has been authenticated, the server can issue a token. The client can then present that token on later requests instead of repeatedly sending the username and password.
Conceptually:
CLASS 06
username + password
       ↓
Basic Authentication
       ↓
Server verifies identity


CLASS 07
Server verifies identity
       ↓
Server creates JWT
       ↓
Client receives token
       ↓
Client sends token on future requests
       ↓
Bearer Authentication
       ↓
Server verifies token
What is a JWT?
JWT = JSON Web Token.
It is a compact way of transmitting information—called claims—between parties. JWTs are particularly useful for authentication because the server can sign a token after authenticating a user, and later verify that token.
A JWT has three parts:
HEADER.PAYLOAD.SIGNATURE
You'll commonly see one looking something like:
xxxxx.yyyyy.zzzzz
The header contains information about the token and signing algorithm.
The payload contains the claims. That answers one of your reading questions:
Claims are stored in the payload portion of a JWT.
Claims can contain information associated with the token, such as a user identifier and expiration-related information.
The signature allows the receiver to verify that the signed content hasn't been altered.
A JWT being readable does NOT mean it's insecure
This is probably the most important conceptual point in the reading.
The payload of an ordinary signed JWT can be decoded. Therefore, you should not treat the payload as encrypted secret storage.
The security property provided by the signature is different:
Can someone READ the payload?
          ↓
        Yes

Can someone MODIFY it and still
produce a valid signature without
the signing secret/key?
          ↓
        No
So think tamper detection/authenticity, not secrecy.
That's why sensitive secrets such as passwords should not simply be placed in a JWT payload.
The shared secret/signing key
For symmetric JWT signing, the sender signs using a secret, and the receiver needs that same secret to verify the signature.
Conceptually:
header + payload + secret/key
              ↓
         signature
The important point is that the secret itself is not sent inside the JWT.
A nontechnical analogy would be a tamper-evident seal. You may be able to read what's printed on the package, but the special seal allows the recipient to determine whether somebody altered it after it was issued.
Why use JWTs?
The reading emphasizes that JWTs are compact and self-contained.
Compact means they're small enough to conveniently travel with HTTP requests.
Self-contained means the token can carry the claims needed for the receiver to make certain authorization/authentication decisions, rather than requiring the client to resend the original login credentials each time.
That's particularly useful for APIs.
Bearer Authorization
After receiving a JWT, the client commonly sends it in an HTTP Authorization header:
Authorization: Bearer <token>
Compare that directly with what you learned yesterday:
CLASS 06

Authorization: Basic <credentials>


CLASS 07

Authorization: Bearer <token>
That's a distinction worth memorizing.
Class 06 → Class 07 connection
This is probably the easiest way for you to organize the two classes mentally:
Class 06
Class 07
Basic Authentication
Bearer Authorization
Username + password
JWT
Base64 credentials
Encoded/signed token
bcrypt verifies password
JWT verification verifies token
/signin establishes identity
Token represents authenticated session/claims
Don't confuse Base64 with encryption
Don't confuse JWT encoding with encryption

And one distinction is especially important:
bcrypt
PASSWORD STORAGE / VERIFICATION

Base64
ENCODING

JWT
SIGNED TOKEN / CLAIMS

HTTPS
PROTECTS DATA IN TRANSIT
The reading questions in short-answer form
If you're preparing your Read 07 notes, these are the essential answers:
What is a JWT?
 A compact token format for securely transmitting claims between parties, typically protected against tampering with a digital signature.
When should we use JWTs?
 Commonly for authorization/authentication flows and exchanging signed information between parties.
Where are claims?
 The payload.
If JWT payloads can be decoded, how are they secure?
 Their security does not depend on hiding the payload. The signature allows verification that the signed contents haven't been altered.
What must sender and receiver know?
 With symmetric signing, the shared signing secret.
Why use JWTs?
 They provide a compact, self-contained way of carrying signed claims between systems.
Three JWT components?
Header
Payload
Signature
If I had to give you one sentence to remember Class 07, it would be:
Class 06 authenticates the user's credentials; Class 07 lets an authenticated user carry a signed JWT and present it as a Bearer token on subsequent requests.
That connection is going to make the upcoming lab much easier to understand because you're building directly on what we just did with basic-auth.
