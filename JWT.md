## JWT = JSON Web Token
JWTs are signed using a secret with the HMAC algorith OR by using a public/private key pair using RSA or ECDSA.

#### Why use web tokens?
Authorization is the most common use case for using JWT. When a user is signing up they receive a token that they will use each subsequent time that the sign in for as long as it is valid. 

JWT provides a secure way of exchanging information. By signing a documents header and payload you can be certain the content hasn't been tampered with. 

### Structure of the JWT token
The JWT token consists of three parts: Header, payload, signature
and looks like the following

`xxx.yyy.xxx`

* header: consists of token type and the signing algo.
```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

* payload: contains the claims. "Claims are statements about an entity and additional data". types of claims include, registered, public and private.
```
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

* signature: the signature is sort of like a combination of everything. It takes the encoded header, the encoded payload, a secret and the algo specified in the header. 
