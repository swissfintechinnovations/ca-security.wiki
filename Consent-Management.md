# Overview
Basically, consent management is the explicit expression of the customer's will that something may be carried out in their name. In a sense, consent is an authorization (in which the intentions and consequences are made explicitly clear to the customer). In OpenBanking, where TPPs are in place in addition to FIs, a basic consent is the question to which extent a TPP may access customer data at the FI: Who is allowed to access what (service / data) for how long? How to revoke a given consent?

In sensitive use cases such as payment initiation, we can speak of an additional transaction consent for a one-time access, i.e., authorization in that the customer explicitly confirms the specific payment.

The following figure gives a highlevel-overview of establishing the linking between a TPP and an FI as it is done in the EU and many other countries across the world.

![image](https://github.com/user-attachments/assets/ae4c38b4-1e99-4b42-a3fc-362886489e64)

Before a TPP can participate in the PSD2 ecosystem, it must be registered by a competent authority. After successful registration, it receives an eIDAS (Electronic Identification, Authentication and Trust Services) certificate that must be used for the interaction with FIs

In contrast to the EU, Switzerland does not provide a central registration authority providing key material for secure encrypted communication between TPPs and FIs. Hence, commercial intermediaries or the FIs themselves must provide this role themselves. It is therefore crucial to clearly define corresponding standards that streamline the individual implementation.

This page covers the implementation patterns with respective examples.

# Detailed initial consent flow
Using FAPI 2.0, the consent flow can be handled via the integral authorization code flow. This means that the customer agrees to a well-defined scope (intention, consequences) and confirms this via the strong customer authentication mechanisms. Important is that the FI and/or TPP explicitly express the scope of the consent.

Initially, a pure OAuth 2.0 authorization code flow is used for the basic consent, i.e., the user allows the TPP to handle the user’s data at the FI within a specific scope (read, write, …). For the more fine-grained authorization of more critical transactions, e.g., payment initiation, FAPI’s concept of pushed authorization requests (PAR) is used to let the user directly authorize specific requests. 

Initial consent flow and transaction authorization flow with FAPI:

![](https://github.com/CommonAPI-Admin/ca-consent/blob/615fc559d7d97693e674e89a9b164b45a8c5fa12/Consent_Img02.jpg)

1. Strong customer authentication on the portal of a TPP.
1. The customer wants to connect his FI with the TPP and initiates the consent flow.
1. The TPP authenticates itself to the FI (AS) via MTLS or DPoP and triggers a pushed authorization request (PAR).
1. The customer follows the link from the TPP (PAR) and authenticates to the FI (AS) (front channel).
1. The FI asks the customer if access shall be granted to the TPP.
1. The customer confirms and the FI provides the customer with an authorization code (front channel).
1. The customer is redirected to the TPP and provides the authorization code to the TPP, which in turn exchanges the authorization code to tokens (back channel) for later use.
1. The TPP manages the tokens for later API access to the FI. The established link between the TPP and the FI can be displayed in the TPP's portal.

# Grant Management
With the above described Consent Management, coarse-grained authorization for accessing the APIs is defined. However, fine-grained access control to specific functionalities and data cannot be defined. Neither is it possible to manage already given consent. Therefore, the OpenID Foundation's FAPI Working Group specified [Grant Management for OAuth 2.0](https://openid.net/specs/fapi-grant-management.html).

Grant Management allows to define fine-grained access control for TPPs and efficient management of existing grants.

Following diagram provides a high-level overview of an authorization flow with **grant_management_action=create** to request the return of a grant_id:

![image](https://github.com/user-attachments/assets/c405cd44-1665-4f8b-9bf6-2816ed575feb)

To support this flow, the Grant Management Specification introduces the token response parameter grant_id. See [5.4. Token Response](https://openid.net/specs/fapi-grant-management.html#name-token-response).

The Authorization Server (AS) will return a grant_id if it supports any of the grant management actions create, query, revoke, update, replace.
Here is an example response:

![image](https://github.com/user-attachments/assets/cb7201bb-f641-46e7-a8be-6cdee5baafb8)

# Implementation patterns
This chapter describes the supported implementation patterns for accessing the APIs. The implementation is based on the Common API [FAPI 2.0 Swiss Profile](https://github.com/swissfintechinnovations/ca-security/wiki/FAPI-2.0-Swiss-Profile).

## Direct implementation
In the direct implementation pattern, the FI takes additionally the role of the Trusted Central Authority. As such, the FI and the TPP have a direct relationship and share specific key material and certificates with each other. Therefore, this pattern is useful for use cases between few involved parties (TPPs and FIs) or if the FI wants to manage API access on its own.
- [ ] TODO: Example flow

## Central registration authority
For large-scale use cases (many TTPs accessing many FIs), certificates should be managed and provided by a central registration authority (could also be an FI agreed upon) to avoid point-to-point direct relations and corresponding efforts in managing the key material.
- [ ] TODO: Specifics regarding b.Link Consent Management 3.0 as an implementation for this pattern

# Resources
- [ ] TODO: Links to RFCs and documentations