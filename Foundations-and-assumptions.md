# Entities & Roles

![](https://github.com/CommonAPI-Admin/ca-consent/blob/5df0f830a788254dbbf39a1a1d7d47805f4474cb/c01.jpg)

## Overview

1. **Financial Institutions**: Banks, investment firms, and other entities that offer financial services and use APIs to interact with TPPs and other financial entities.

2. **Third-Party Providers (TPPs)**: Entities that consume APIs provided by financial institutions to offer innovative services like payment initiation, account aggregation, and financial planning.

3. **Consumers**: End-users who benefit from the services provided by financial institutions and TPPs through APIs.

4. **Trusted Central Authority (TCA)**: An authoritative entity that oversees and ensures the security, authenticity, and integrity of the entities interacting within the financial ecosystem. **To be discussed**

5. **Registration Authority (RA)**: An entity responsible for the registration and validation of entities (financial institutions and TPPs) before they are allowed to interact with the API ecosystem.


### User-based Security
Authentication and authorization of users against portals are not part of Common API’s standardization focus. 

Possibilities / Variants to Authenticate:

Username & Pwd

2FA, MFA with e.g. PhotoTAN, SMS, Hardware Token, …

Passwordless with e.g. FIDO2

### API Security

API Security consists of:

Security logic only:

* Foundation Standard: OAuth 2.0 / OIDC
* Hardening: FAPI Profile

Security & Business logic:

* Customizing: Common API Profile

As API Security relies on keys / certificates, a trusted Central Authority is needed (for Certification Handling and Request Authority).

#### Foundation: OAuth 2.0 / OIDC
Well known and used: https://oauth.net/2/. Is designed for a wide range of use cases and many security relevant attributes are marked as “could” or “should”.

**Extract from the RFC 6749**
The OAuth 2.0 authorization framework enables a third-party application to obtain limited access to an HTTP service, either on behalf of a resource owner by orchestrating an approval interaction between the resource owner and the HTTP service, or by allowing the third-party application to obtain access on its own behalf.

**List of (FAPI-relevant) OAuth 2.0 extensions**
(… and therefore “hardened” in the FAPI Security Profile)

* OAuth 2.0 Bearer Tokens (RFC6750)
* OAuth 2.0 PKCE (RFC7636)
* OAuth 2.0 Mutual-TLS Client Authentication (RFC8705)
* OAuth 2.0 Pushed Authorization Requests (PAR) (RFC draft ietf-oauth-par)
* OAuth 2.0 Rich Authorization Requests (RAR) (RFC draft ietf-oauth-rar)
* OAuth 2.0 Authorization Server Metadata (RFC8414)

#### Hardening: FAPI Security Profile
FAPI is an initiative of the OpenID foundation which is also responsible for OpenID Connect (OIDC).

FAPI is hardening the basic / regular OAuth standard to be suitable for high-risk use cases : Add restrictions, define “must” fields, parameters - e.g. always https.

Knowledge and protocols that are developed in the context of the FAPI initiative are already included as substandards in OAuth, e.g. OAuth Token Binding.

#### Customizing: Common API Profile 
Customize to CH requirements (define values, add may be more restrictions).

Extend the FAPI profile to specific CH requirements. [FAPI Breakdown](https://c-a-p-s.atlassian.net/wiki/spaces/WORK/pages/1523056641) 

## Trusted Central Authority

### Discussion

To discuss: What role should the central authority have? As less as possible? Variants? 

**Variant A (minimal):**

* RA: Processes & interfaces for registration, due diligence of participants (TPP, FI)
* CA: Directory of confirmed participants incl. their public certificates which can be used for secure communication 

Variant B (Variant A plus …):

* tbd

### RA - Registration Authority

Registration process to onboard new FIs and TPPs:

Due Diligence based on regulations: Who can participate in the CH financial oekosystem? 

Processes to apply for certificates

### CA - Certification Authority

Manage certificates needed for trusted, secure communication between FIs and TPPs:

Certificates creation, signing

Revocation

Provider interfaces for certification lookup.