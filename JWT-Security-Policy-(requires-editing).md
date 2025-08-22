# --- This page requires editing ---
## Security Policy
[RFC7519 - JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519)

**JWT Claims**
Definition | Description | Existing examples | Proposal CH
-- | -- | -- | --
"iss" | (Issuer) |   |  
"sub" | (Subject) | UK: Non Identity Services Providers: Use the Intent/Consent ID for this field.Identity Services Providers: Value at the discretion of the providers. | CH:
"aud" | (Audience) |   |  
"exp" | (Expiration Time) | time according to RFC7519UK: The validity length will be at the discretion of the Banks provided that it does not impact the functionality of the APIs. | time according to RFC7519…
"nbf" | (Not Before) |   |  
"iat" | (Issued At) | time according to RFC7519
"jti" | (JWT ID) |   |  

**JOSE Header (JSON Object Signing and Encryption)**
Definition | Description | Existing examples | Proposal CH
-- | -- | -- | --
“alg” | Algorithmus used to sign and to encrypt | UK: This MUST be an algorithm that support asymmetric encryption. | MUST be an algorithm that support asymmetric encryption.
“kid” |   | UK: This MUST match the certificate id of the certificate. The receiver SHOULD use this value to identify the certificate to be used for verifying the JWS. | MUST match the certificate id of the certificate.
"cty" | Content Type |   |  
"typ" | The media type of the JWT |   | JWT
