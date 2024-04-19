Basically, consent management is the explicit expression of the customer's will that something may be carried out. In a sense, consent is an authorization (in which the intentions and consequences are made explicitly clear to the customer). In OpenBanking, where TPPs are in place in addition to FIs, a basic consent is the question to which extent a TPP may access customer data at the FI: Who, wants access to what (to which service / to whoms data) for how long? How to revoke given consent?

In sensitive use cases such as payment initiation, we can speak of an additional consent, i.e., authorization in that the customer explicitly releases the specific payments.

# Overview
Differently to the EU, in Switzerland does not exist a central registration authority that is technically provide key material for secure encrypted communication between TPPs and FIs. Hence, commercial intermediaries or the FIs themselves must provide this role themselves. It is therefore crucial to clearly define corresponding standards that streamline the individual implementation.

This page covers the implementation patterns with respective examples.

# Implementation patterns
This chapter describes the supported implementation patterns for accessing the APIs. The implementation is based on the Common API FAPI 2.0 Swiss Profile.

## Direct implementation
In the direct implementation pattern, the FI and the TPP have a direct relationship and share specific key material and certificates with each other. Therefore, this pattern is useful for use cases between few involved parties (TPPs and FIs).
--> Description and depiction according to previous documentation on FAPI

## Central registration authority
For larger use cases, certificates should be managed and provided by a central registration authority (could also be an FI agreed upon) to avoid point-to-point direct relations and corresponding efforts.
--> Description and depiction according to previous documentation on FAPI
--> Specifics regarding b.Link Consent Management 3.0 as an implementation for this pattern

# Resources
--> Links to RFCs and documentations