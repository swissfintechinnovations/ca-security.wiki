# Overview
Financial-grade API (FAPI) is an API security profile based on the OAuth 2.0 framework suitable for protecting APIs in high-value scenarios. It allows to be restricted for the purpose of its application for accessing the Common APIs in a standardized way. Therefore, Common API pushes a FAPI Swiss Finish definition, which defines among others the following specialities with regard to the Swiss data protection law:

* Security Policy (JWT)
* Discovery Standards
* Requirements for central authorities to manage the back channel authentication (Privat, Public)

This page concludes the specific implementation of FAPI 2.0 for Open Finance use cases in Switzerland.

# FAPI 2.0 requirements
With FAPI the OpenID Foundation standardizes secure access use cases between the 3 parties:
* FI (OAuth terminology: Resource Server)
* FI's customer (OAuth terminology: Resource Owner)
* TPP (OAuth terminology: Client)

Independent of the chosen pattern. The FI has to provide an authorization service with the following capabilities:
* OAuth 2.0 Authorization Framework [[RFC6749](https://datatracker.ietf.org/doc/html/rfc6749)]
* OAuth 2.0 Bearer Tokens [[RFC6750](https://datatracker.ietf.org/doc/html/rfc6750)]
* Proof Key for Code Exchange (PKCE) [[RFC7636](https://datatracker.ietf.org/doc/html/rfc7636)]
* OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens [[RFC8705](https://datatracker.ietf.org/doc/html/rfc8705)]
* OAuth 2.0 Pushed Authorization Requests (PAR) [[RFC9126](https://datatracker.ietf.org/doc/html/rfc9126)]
* OAuth 2.0 Authorization Server Metadata (optional) [[RFC8414](https://datatracker.ietf.org/doc/html/rfc8414)]
* OAuth 2.0 Authorization Server Issuer Identification (optional) [[RFC8414](https://datatracker.ietf.org/doc/html/rfc8414)]

# Swiss specific extensions to the FAPI 2.0 security profile
The following table summarizes topics that will be covered in the FAPI 2.0 Swiss Profile and some hints for the working group what topics have to be covered.

Topic | Subtopic | Description
-- | -- | --
Introduction |   | What exactly is the document to be used for? Proposal: Adopt Consumer Data Right standards Australian
Standards |   | Define basic rules such as URI Structure, HTTP Headers, Payload, Common Field Types, Pagination, ID Permanence, Extensibility. Proposal: Adopt Consumer Data Right standards Australian
Security Profile |   | This information security profile builds upon the foundations of the Financial-grade API 2.0 Baseline & Advanced Profile and other standards relating to Open ID Connect 1.0.
Network Layer Protection |   | TLS, HSTS, DNSSEC, …
Authorization Servers |   |  
  | Distribute discovery metadata | Specified in OIDD, RFC8414
  | Authentication Flows | Support authorization code grantReject password credentials grant or the implicit grantRFC6749If it is desired to provide the authenticated user's identifier to the client in the token response, the authorization server shall support OpenID Connect (OpenID).support signed authorization responses via JWT Secured Authorization Response Mode for OAuth 2.0 (JARM)
  | Client Authentication | client-authenticated pushed authorization requests (I-D.ietf-oauth-par)reject authorization requests sent without I-D.ietf-oauth-par or authorization request parameters sent outside of the PAR request, except for request_uri and client_idreject pushed authorization requests without client authenticationMutual TLS for OAuth Client Authentication as specified in section 2 of RFC8705 or private_key_jwt as specified in section 9 of OpenIDrequire PKCE (RFC7636) with S256 as the code challenge method…
  | Tokens | only issue authorization codes and refresh tokens that are sender-constrainedreturn an iss parameter in the authorization response according to I-D.ietf-oauth-iss-auth-resreject an authorization code (section 1.3.1 of RFC6749 if it has been previously used provide a means for resource servers to verify the validity, integrity, sender-constraining, scope (incl. authorization_details), expiration and revocation status of an access token, either by providing an introspection endpoint (RFC7662), by exposing signature verification keys, or by deployment-specific means.
  | End Points | require that redirect URIs use the https schemerequire the redirect_uri parameter in authorization requests and evaluate only this parameter to ensure authenticity and integrity of the redirect URIreject an authorization code (section 1.3.1 of RFC6749) if it has been previously usedprovide a means for resource servers to verify the validity, integrity, sender-constraining, scope (incl. authorization_details), expiration and revocation status of an access token, either by providing an introspection endpoint [@!RFC7662], by exposing signature verification keys, or by deployment-specific means.support signed request objects according to JAR (I-D.ietf-oauth-jwsreq) at the PAR endpoint (@I-D.ietf-oauth-par)
  |   |  
Clients |   | use the authorization code grant described in (RFC6749)use pushed authorization requests according to (I-D.ietf-oauth-par)support sender-constrained access tokens using Mutual TLS as described in (RFC8705)support client authentication using one of the following methods:Mutual TLS for OAuth Client Authentication as specified in section 2 of (RFC8705)private_key_jwt as specified in section 9 of (OpenID)use PKCE (RFC7636) with S256 as the code challenge methodsend access tokens in the HTTP header as in Section 2.1 of OAuth 2.0 Bearer Token Usage (RFC6750)check the iss parameter in the authorization response according to (I-D.ietf-oauth-iss-auth-res) to prevent Mix-Up attackssign request objects according to JAR (I-D.ietf-oauth-jwsreq) at the PAR endpoint (I-D.ietf-oauth-par)ensure that authorization responses are signed using either (JARM) or via an ID Token as a detached signature (OpenID)verify the respective signatures
  |   |  
Resource Servers |   |  
  | End Points | accept access tokens in the HTTP header as in Section 2.1 of OAuth 2.0 Bearer Token Usage (RFC6750)not accept access tokens in the query parameters stated in Section 2.3 of OAuth 2.0 Bearer Token Usage (RFC6750) verify the validity, integrity, expiration and revocation status of access tokenserify that the scope (incl. authorization_details) of the access token authorizes the access to the resource it is representingverify sender-constraining for access tokensidentify the associated entity to the access tokenOpen question: support which signing mechanisms?
  |   |  
Cryptography and Secrets |   | Define RSA and Elliptic curve keys parameter, define access tokens parameter.