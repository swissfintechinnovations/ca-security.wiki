# Introduction
Financial-grade API (FAPI) is an API security profile based on the OAuth 2.0 framework suitable for protecting APIs in medium- and high-value scenarios. 
FAPI 2.0 Security Profile, and the underlying specifications, leave a number of choices open to implementors, deployers and/or ecosystems. Therefore, Common API specifies a Swiss security profile to reduce the number of choices, which may further improve security, or make implementation or interoperability easier.

This document concludes the specific implementation of FAPI 2.0 for Open Finance use cases in Switzerland.

## Notational Conventions
The keywords "shall", "shall not", "should", "should not", "may", and "can" in this document are to be interpreted as described in ISO Directive Part 2 [ISO/IEC Directives, Part 2 - Principles and rules for the structure and drafting of ISO and IEC documents](https://www.iso.org/sites/directives/current/part2/index.xhtml). 

These keywords are not used as dictionary terms such that any occurrence of them shall be interpreted as keywords and are not to be interpreted with their natural language meanings.

## Normative References
- FAPI 2.0 Security Profile - draft, [<https://openid.bitbucket.io/fapi/fapi-2_0-security-profile.html>](https://openid.bitbucket.io/fapi/fapi-2_0-security-profile.html)

# FAPI 2.0 requirements
With FAPI the OpenID Foundation standardizes secure access use cases between the 3 parties:
* FI (OAuth terminology: Resource Server)
* FI's customer (OAuth terminology: Resource Owner)
* TPP (OAuth terminology: Client)

The FI has to provide an authorization service with the following capabilities:
* OAuth 2.0 Authorization Framework [[RFC6749](https://datatracker.ietf.org/doc/html/rfc6749)]
* OAuth 2.0 Bearer Tokens [[RFC6750](https://datatracker.ietf.org/doc/html/rfc6750)]
* Proof Key for Code Exchange (PKCE) [[RFC7636](https://datatracker.ietf.org/doc/html/rfc7636)]
* OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens [[RFC8705](https://datatracker.ietf.org/doc/html/rfc8705)]
* OAuth 2.0 Demonstrating Proof of Possession (DPoP) [[RFC9449](https://openid.bitbucket.io/fapi/fapi-2_0-security-profile.html#RFC9449)]
* OAuth 2.0 Pushed Authorization Requests (PAR) [[RFC9126](https://datatracker.ietf.org/doc/html/rfc9126)]
* OAuth 2.0 Authorization Server Metadata [[RFC8414](https://datatracker.ietf.org/doc/html/rfc8414)]
* OAuth 2.0 Authorization Server Issuer Identification [[RFC8414](https://datatracker.ietf.org/doc/html/rfc8414)]

# FAPI 2.0 Core components
In this section we give a short introduction to FAPI 2.0's core extensions and their purposes.

## Pushed Authorization Requests (PAR)
Pushed Authorization Requests (PAR) improve the security of OAuth and OIDC flows by moving authorization parameters from the front-channel (redirect URL in the browser) to the back-channel (direct machine to machine https calls on the back-end).

See [RFC9126](https://datatracker.ietf.org/doc/html/rfc9126) for more details.

## Demonstrating Proof of Possession (DPoP)
The Demonstration of Proof-of-Possession (DPoP) is a mechanism that supports sender constraint token. It gives you a way to tie an access token to the client who gets it. This means that the access token is no longer a bearer token, the client must provide a proof of possession in order to use the token.

The DPoP mechanism has been designed to be used in scenarios where stronger means of proof of possession cannot be used. For example, when the client is not able to utilize mutual TLS, such as Single Page Applications that do not have a back-end. 

# FAPI 2.0 Additional components

## Grant Management
[Grant Management for OAuth 2.0](https://openid.bitbucket.io/fapi/oauth-v2-grant-management.html) allows the Resource Owner to manage access permissions to their data on a specific Resource Server, which they have created using one or more consent flow

The Resource Owner creates authorisations (implicitly in the consent flow) and can then delete, replace or update them as required in a standardised way. 

## Rich Authorization Requests (RAR) 
OAuth 2.0 Rich Authorization Requests (RAR) [[RFC9396](https://www.rfc-editor.org/rfc/rfc9396.html)] is recommended when the `scope` parameter is not expressive enough to convey the authorization that a client wants to obtain, e.g. restricting the third-party application's access to only credit card transactions for a specific credit card (if several are available). This cannot be restricted with the OAuth 2.0 `scope` parameter.

The standard for Rich Authorization Requests (RAR) was developed based on this consideration. This defines an additional request parameter `authorization_details` by means of which extended information on authorization is transmitted and signed accordingly by the authorization server. The resource server can then use this information to perform a correspondingly fine-grained authorization.

In the context of FAPI 2.0 Swiss Profile the delivery method for RAR shall be PAR.

See [RFC9396](https://datatracker.ietf.org/doc/html/rfc9396) for more details.

&#8505; At the moment, there is no expressed urgent need to develop guidelines or specifications for the use of RAR. 

## FAPI Client Initiated Backchannel Authentication (CIBA)

FAPI Client Initiated Backchannel Authentication is recommended when support is required for decoupled or cross device flows. The RAR parameter `authorization_details` can be used instead of, or in addition to the `scope` parameter.

&#8505; At the moment, there is no expressed urgent need to develop guidelines or specifications for the use of CIBA. If so, it should be included in the context of Strong Customer Authentication. 


# Swiss specific adaptions and extensions to the FAPI 2.0 security profile
The Swiss FAPI 2.0 Security Profile is based on the following standards and technologies:
| Standard / technology                 | RFC | Implementation |
|---------------------------|-------|-----------|
| OAuth 2.0 Authorization Framework	                                                    | [RFC6749](https://datatracker.ietf.org/doc/html/rfc6749) | mandatory       |
| OAuth 2.0 Bearer Token	                                                            | [RFC6750](https://datatracker.ietf.org/doc/html/rfc6750) | mandatory       |
| Proof Key for Code Exchange by OAuth Public Clients (PKCE)                            | [RFC7636](https://datatracker.ietf.org/doc/html/rfc7636) | mandatory       |
| OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens (MTLS) | [RFC8705](https://datatracker.ietf.org/doc/html/rfc8705) | mandatory for SaaS clients   |
| OAuth 2.0 Demonstrating Proof of Possession (DPoP)                                    | [RFC9449](https://datatracker.ietf.org/doc/html/rfc9449) | mandatory for Offline TPPs, consumer devices, and other devices where the use of client certificates (for mTLS) is not a feasible option <br>&#8505; TO BE CHECKED: some of the above mentioned client types are public clients, e.g., Single Page Applications (SPA). FAPI 2.0 excludes public clients: How to cope with this fact? |
| OAuth 2.0 Pushed Authorization Requests (PAR)	                                        | [RFC9126](https://datatracker.ietf.org/doc/html/rfc9126) | mandatory       |
| OAuth 2.0 Authorization Server Metadata	                                            | [RFC8414](https://datatracker.ietf.org/doc/html/rfc8414) | mandatory       |
| OAuth 2.0 Authorization Server Issuer Identification	                                | [RFC9207](https://datatracker.ietf.org/doc/html/rfc9207) | mandatory       |
| OpenID Connect	                                                                    | [OIDC](https://openid.bitbucket.io/connect/openid-connect-core-1_0.html) | optional       |

* [x] check whether or not OIDC should be an optional part of the Swiss profile <br>&#8505; It should be included as optional &#9989;
* [ ] check whether OAuth 2.0 Rich Authorization Requests (RAR) [[RFC9396](https://datatracker.ietf.org/doc/html/rfc9396)] is needed for SCA use cases, e.g., as a "container" for authorization details for CIBA requests <br>&#8505; it should also be allowed for the PAR preceding the authorization flow as an alternative to or as an addition to the standard OAuth2 request parameters (to be clarified).

## Additional Components

The Swiss Security profile supports the following features (depending on the requirements of the API):

| Standard / technology                 | RFC | Implementation |
|---------------------------|-------|-----------|
| Grant Management for OAuth 2.0 | [Grant Management](https://twg.blink.azure.six-group.com/consent-3/swiss-fapi-20-security) | mandatory |
| Rich Authorization Requests | [RFC9396](https://datatracker.ietf.org/doc/html/rfc9396) | optional, standardization by business API owner expected |
| FAPI 2.0 Message Signing | [FAPI Message Signing](https://openid.bitbucket.io/fapi/fapi-2_0-message-signing.html) | optional, standardization by SFTI or business API owner expected |
| FAPI Client Initiated Backchannel Authentication Profile | [FAPI CIBA](https://openid.bitbucket.io/fapi/fapi-ciba.html) | optional |

## Additional Security Requirements

Additionally to the requirements based on the FAPI 2.0 Security Profile from OpenId the following requirements have to be met by Service Users and Service Providers as indicated:

|  Standard / technology | RFC | Implementation | Rationale |
|----------------------- |-----|----------------|-----------|
| HTTP Strict Transport Security (HSTS) | [RFC6797](https://datatracker.ietf.org/doc/html/rfc6797) | mandatory | De-facto standard for websites |
| Domain Name System Security Extensions (DNSSEC) | [RFC4033](https://datatracker.ietf.org/doc/html/rfc4033), [RFC4034](https://datatracker.ietf.org/doc/html/rfc4034), [RFC4035](https://datatracker.ietf.org/doc/html/rfc4035) | mandatory | Broad support by hosters | 
| DNS Certification Authority Authorization (CAA) | [RFC8659](https://datatracker.ietf.org/doc/html/rfc8659) | mandatory | Simple measure to reduce the risk of token spoofing |

### Deviations from the OpenID Security profile

In order to cover specific requirements and circumstances of the Swiss market, requirements from the OpenId Security Profile are adapted or supplemented accordingly.

#### Chapter 5. Profile

| Section | Item | Change |
|----|---|------|
| Network Layer | 5.2.1 | DNSSEC and CAA **shall** both be implemented by Service Providers and Service Users |
| Profile | 5.3.2 | Ecosystems with a hub-and-spoke architecture **may** distribute discovery metadata (such as the authorization endpoint) via a directory. The directory shall be maintained by (or under the supervision of) the Registration Authority of the ecosystem. The directory must meet the network security requirements for Authorization Servers stated in 5.2.1. and 5.2.2 including the deviations defined above. The token endpoint URL on the ecosystem's hub should be static (see Note1). |

Note1: Attacker A4 from the [Attacker Model](https://openid.bitbucket.io/fapi/fapi-2_0-attacker-model.html#name-attacker-at-the-token-endpo) (and consecutively attacker assumption A4 in the [Formal Security Analysis of the OpenID FAPI 2.0](https://eprint.iacr.org/2024/078.pdf)) is not feasible for hub-and-spoke ecosystems with a directory secure network layer.


## Security Considerations
Definition | Description | Existing examples | Proposal CH
-- | -- | -- | --
Trust Decisions |   |   |  
Signing and Encryption of requests/responses |  Requests and responses are digitally signed and/or encrypted.  | FAPI 2.0 Message Signing (draft) | Use [FAPI Message Signing Profile](https://openid.bitbucket.io/fapi/fapi-2_0-message-signing.html)
Cryptography and Secrets | Define list of accepted CAs, define list of accepted TLS cipher suites and signature algorithms, define access token parameter |  |

## Ressources
History of FAPI: https://medium.com/@hidebike712/fapi2-explained-8602e52596e5


------------------------------------
**<s>NOTE</s>**

<s>The following table summarizes topics that will be covered in the FAPI 2.0 Swiss Profile and some hints for the working group what topics have to be covered.</s>


## <s>Swiss specific implementation </s>
<s>
- [ ] TODO: Turn table below and further topics into the FAPI 2.0 Swiss Profile extension.

Topic | Subtopic | Description
-- | -- | --
Introduction |   | What exactly is the document to be used for? Proposal: Adopt Consumer Data Right standards Australian<br>&#8505; add SU and SP benefits too.
Standards |   | * Define basic rules such as URI Structure, HTTP Headers, Payload, Common Field Types, Pagination, ID Permanence, Extensibility. Proposal: Adopt Consumer Data Right standards Australian <br>&#8505; Put in separate part, like an extension to the FAPI profile. 
Security Profile |   | This information security profile builds upon the foundations of the Financial-grade API 2.0 Security Profile ~~Baseline & Advanced Profile~~ and other standards relating to Open ID Connect 1.0. &#9989;
Network Layer Protection |   | TLS, HSTS, DNSSEC, CAA, … Describe, which parts of the FAPI spec are made mandatory, if any (might lead to interoperability  issues) &#9989;
Authorization Servers |   |  
  | Distribute discovery metadata | Specified in OIDD, RFC8414, describe standard way of doing it &#9989;, describe bLink &#9989;
  | Authentication Flows | Support authorization code grant. --> 5.3.2.2 bullet 1. &#9989;<br><br>Reject password credentials grant or the implicit grant. RFC6749 --> response_type is *token*, so 5.3.2.2 bullet 1. prohibits these two flows. &#9989;<br><br>only the authorization code flow and CIBA flows have been through a detailed security analysis &#9989;<br>If it is desired to provide the authenticated user's identifier to the client in the token response, the authorization server shall support OpenID Connect (OpenID).&#9989;<br><br>support signed authorization responses via JWT Secured Authorization Response Mode for OAuth 2.0 (JARM) <br>Mischa: JARM is not supported by the Security Profile, only in FAPI 2.0 Message Signing. So this point should be taken up when message signing is considered. &#10060;
  | Client Authentication | client-authenticated pushed authorization requests (I-D.ietf-oauth-par) &#9989;<br><br>reject authorization requests sent without I-D.ietf-oauth-par (--> 5.3.2.2 bullet 4. &#9989;) or authorization request parameters sent outside of the PAR request, except for `request_uri` and `client_id` &#9989;<br><br>reject pushed authorization requests without client authentication --> 5.3.2.2 bullet 1. &#9989;<br><br>Mutual TLS for OAuth Client Authentication as specified in section 2 of RFC8705 or `private_key_jwt` as specified in section 9 of OpenID --> DPoP not covered &#x2757;<br><br>require PKCE (RFC7636) with `S256` as the code challenge method… &#9989;
  | Tokens | only issue authorization codes and refresh tokens that are sender-constrained<br><br>return an `iss` parameter in the authorization response according to I-D.ietf-oauth-iss-auth-res &#9989;<br><br>reject an authorization code (section 1.3.1 of RFC6749 if it has been previously used &#9989;<br><br>provide a means for resource servers to verify the validity, integrity, sender-constraining, scope (incl. authorization_details), expiration and revocation status of an access token, either by providing an introspection endpoint (RFC7662), by exposing signature verification keys, or by deployment-specific means. --> Not part of FAPI 2.0, would be additional requirement. Proper place? &#x2757;
  | End Points | require that redirect URIs use the https scheme &#9989;<br><br>require the `redirect_uri` parameter in pushed authorization requests and evaluate only this parameter to ensure authenticity and integrity of the redirect URI &#9989; validation is limited: as with PAR unique `redirect_uri`s may be generated by the SU<br><br>reject an authorization code (section 1.3.1 of RFC6749) if it has been previously used &#9989;<br><br>provide a means for resource servers to verify the validity, integrity, sender-constraining, scope (incl. authorization_details), expiration and revocation status of an access token, either by providing an introspection endpoint [@!RFC7662], by exposing signature verification keys, or by deployment-specific means<br>support signed request objects according to JAR (I-D.ietf-oauth-jwsreq) at the PAR endpoint (@I-D.ietf-oauth-par) --> see comment above for tokens &#x2757;
 Clients |   | use the authorization code grant described in (RFC6749)<br>use pushed authorization requests according to (I-D.ietf-oauth-par)<br>support sender-constrained access tokens using Mutual TLS as described in (RFC8705)<br>support client authentication using one of the following methods: Mutual TLS for OAuth Client Authentication as specified in section 2 of (RFC8705)<br>private_key_jwt as specified in section 9 of (OpenID)use PKCE (RFC7636) with `S256` as the code challenge method<br>send access tokens in the HTTP header as in Section 2.1 of OAuth 2.0 Bearer Token Usage (RFC6750)<br>check the `iss` parameter in the authorization response according to (I-D.ietf-oauth-iss-auth-res) to prevent Mix-Up attacks<br>sign request objects according to JAR (I-D.ietf-oauth-jwsreq) at the PAR endpoint (I-D.ietf-oauth-par)<br>ensure that authorization responses are signed using either (JARM) or via an ID Token as a detached signature (OpenID)<br>verify the respective signatures
Resource Servers |   |  
  | End Points | accept access tokens in the HTTP header as in Section 2.1 of OAuth 2.0 Bearer Token Usage (RFC6750)<br>not accept access tokens in the query parameters stated in Section 2.3 of OAuth 2.0 Bearer Token Usage (RFC6750)<br>verify the validity, integrity, expiration and revocation status of access tokens<br>verify that the `scope` (incl. `authorization_details`) of the access token authorizes the access to the resource it is representing<br>verify sender-constraining for access tokens<br>identify the associated entity to the access token<br>[ ] Open question: support which signing mechanisms?
  |   |  
</s>


