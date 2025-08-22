# Consent Flow Diagram bLink Consent 3.0
This page shows the Consent 3.0 flow diagram as defined and agreed on the bLink Technical Working Group.

It is here for information only.
```mermaid

sequenceDiagram
  autonumber

   box Resource Owner
     actor User
     participant UA as User Agent
   end

  box Service User
    participant CL as Client
  end

  box Service Provider
    participant RS as Resource-Server
    participant AS as Auth-Server
   end

note over User, CL : Preparation
rect rgba(200, 150, 150, .15)
User ->> UA: Login to Client

UA ->> CL: Login to Client
activate CL
CL -->> UA: Return start page
deactivate CL

User ->> UA: Open provider<br>selection page
UA ->> CL: Open provider<br>selection page
activate CL
CL -->> UA: Return provider<br>selection page showing<br>active providers
deactivate CL

User ->> UA: Select a provider<br>to connect to
UA ->> CL: Select a provider<br>to connect to
activate CL
end

note over CL, AS: Pushed Authorization<br>Request

rect rgba(200, 200, 150, .2)
CL ->> CL: Prepare pushed authorization request (PAR)
CL ->> AS: Post PAR
activate AS
AS ->> AS: Authenticate Client
AS ->> AS: Validate PAR
AS ->> AS: Generate requestUri<br>and store PAR

AS -->> CL: Return requestUri
deactivate AS
end


note over User, AS: OAuth 2.0 Authorization<br>Code Grant flow

rect rgba(150, 150, 200, .15)



CL -->>UA: Initiate authorization<br>code grant flow<br>using requestUri
deactivate CL
UA ->> AS: Redirect to Auth-Server
activate AS
AS ->> AS: Validate authorization request
alt User not logged in
  AS -->> UA: Login page
  User ->> UA: Enter credentials
  UA ->> AS: Login to auth server
  AS ->> AS: Create restricted user session<br>(limited to giving consent)
end

AS -->> UA: Redirect to consent page
deactivate AS
UA ->> RS: Open consent page
activate RS
RS ->> AS: Get PAR using clientId<br>and requestUri values
activate AS
AS -->> RS: Return PAR
deactivate AS
alt PAR contains grantId
  RS ->> AS: Get existing consent<br>using grantId
  activate AS
  AS -->> RS: Return consent
  deactivate AS
  RS ->> RS: Prefill consent page<br>with existing consent
end
RS -->> UA: Return consent page
deactivate RS
User ->> UA: User configures<br>and submits consent
UA ->> RS: Submit consent
activate RS
RS ->> AS: Store consent
activate AS
AS ->> AS: Add or update consent<br>store for User
AS -->> RS: Return consent info<br>for signing
deactivate AS
RS -->> UA: Return page for signing consent
deactivate RS
User ->> UA: Sign consent
UA ->> RS: Sign consent
activate RS
RS ->> AS: Store signature<br>with consent
activate AS
AS -->> RS: Return status
deactivate AS
RS ->> AS: Request authorization<br>code
activate AS
AS ->> AS: Generate authorization code
AS -->> RS: Return authorization<br>code
deactivate AS
RS -->> UA: Return redirect
deactivate RS
UA ->> CL: Redirect to Client
activate CL
CL ->> CL: Get PAR (using state param)<br>and prepare token request,<br>include codeVerifier from PAR
CL ->> AS: Get tokens
activate AS
AS ->> AS: Authenticate Client
AS ->> AS: Verify authCode, requestUri,<br>codeVerifier and clientId
AS ->> AS: Generate refresh and<br>access tokens
AS -->> CL: Return tokens
deactivate AS
CL ->> CL: Store tokens
end
CL -->> UA: Return status page<br>showing result/status<br>of consent flow
deactivate CL
```
End of diagram

## Preparation

The user wants to connect resources that he has at the SP to the Client application.

1. The user opens the browser
5. User navigates to consent page of the service user.
8. The Client returns page with list of SPs to choose from to user
10. The user submits the SP of his choice to the Client

At this point, the Client has the information required to initiate the Pushed Authorization Request flow followed by the OAuth 2.0 Authorization Code Grant flow.

## Pushed Authorization Request
### Request Parameters

| Parameter               | Value  | Mandatory | Max len | Description                                                                                                                         | Consent 2.0 Comparison                                                                                                                                                                |
|-------------------------|--------|-----------|---------|-------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| version                 | 1)     | yes       | 3       | Positive integer. Used to distinguish different versions of the PAR object. This is a *bLink* specific parameter.                     | New in Consent 3.0                                                                                                                                                                    |
| client_id	              | 2)     | yes       | 30      | "client_id" according to RFC6749 section 4.1.1                                                                                         | Same                                                                                                                                                                                  |
| response_type           | 'code' | yes       | 16      | Static value `code` according to RFC6749 section 4.1.1                                                                      | Same                                                                                                                                                                                  |
| redirect_uri            | 3)     | yes       | tbd     | "redirect_uri" according to RFC6749 section 4.1.1. Strict checking against registered uris in directory may be relaxed for PAR since SU is authenticated by bLink (client certificates).                                                                                    | Same in authorization request, but strict redirect_uri checking against registered URIs in directory may be relaxed for PAR since SU is authenticated by bLink (client certificates). |
| scope	                  | 2)     | yes       | tbd     | "scope" according to RFC6749 section 4.1.1, but always required for bLink.                                                             | Same                                                                                                                                                                                  |
| state	                  | 2)     | yes       | tbd     | "state" according to RFC6749 section 4.1.1, but always required for bLink.                                                             | Same                                                                                                                                                                                  |
| code_challenge          | 4)     | yes       | 43      | "code_challenge" according to RFC7636 section 4.3                                                                                      | New in Consent 3.0                                                                                                                                                                    |
| code_challenge_method	  | 4)     | yes       | tbd     | "code_challenge_method" according to RFC7636 section 4.3                                                                               | New in Consent 3.0                                                                                                                                                                    |
| username                | 2)     | yes       | 64      | The username of the currently logged-in user. This is a *bLink* specific parameter.                                                   | Same in authorization request. Username validation is no longer necessary as PAR protects the parameter from being tampered with.                                                     |
| provider_id             | 2)     | yes       | 30      | The ID of the service provider to which the pushed authorization request is to be forwarded to. This is a bLink specific parameter. | Same                                                                                                                                                                                  |
| grant_management_action | 5)     | yes       | 16      | One of `create`, `merge`, `replace`, according to ["Grant Management for OAuth 2.0 (Draft)" section 5.2](https://openid.net/specs/oauth-v2-grant-management-ID1.html#name-authorization-request)                                            | New in Consent 3.0                                                                                                                                                                    |
| grant_id                | 6)     | no        | 36      | "grant_id" according to ["Grant Management for OAuth 2.0 (Draft)" section 5.2](https://openid.net/specs/oauth-v2-grant-management-ID1.html#name-authorization-request)                                                          | New in Consent 3.0                                                                                                                                                                    |

**Values**

1\)  Used to distinguish different versions of the PAR object.

2\) According RFC6749 section 4.1.1.

3\) Strict redirect_uri checking against registered uris in directory may be relaxed for PAR since SU is authenticated by bLink (client certificates).

4\) PKCE challenge params. PKCE code verifier and code_challenge must be calculated according to RFC 7636 Section 4, challenge method has to be set to S256.

5\) One of `create`, `merge`, `replace`.

6\) Depends on Authorization Server implementation, preferably UUIDv4; mandatory if grant_management_action is merge or replace.

**Flow steps**

13. Prepare PAR consisting of required and optional parameters (as described above).

14. Client posts the PAR.

*Example request:*

```
POST /oauth/push-auth-endpoint/v3/par
host: api-cert.six-group.com

response_type=code
&client_id=654321
&redirect_uri=httpsapi-cert.example-bank.com/oauth/authresponse
&scope="urn:sfti:xs2a:ais urn:sfti:xs2a:pss:write"
&state=d60dbae3-b1b2-419c-bc72-1054fab294ec
&code_challenge=JPaMZZhWRl4uceYCpN4QV9RFOHV4tlrD-lCUqDUsEh4
&code_challenge_method=S256
&provider_id=99999
&username=john.doe@acme.com
&grant_management_action=create
&consent_name="My multi-banking consent"
```

15. SP authenticates Client, validates the authorization requests parameters (validate all mandatory parameters for existence, correctness and length limitations, any optional parameters just for length limitations), and forwards request to SP PAR endpoint.

17. Auth Server uses clientId from request to get Client details from bLink.

18. bLink returns Client details.

19. SP validates authorization request parameters (alternatively the validation may occur in the OAuth Authorization Code Grant flow).

20. Auth Server generates a requestUri pointing to the stored PAR

21. Auth Server returns the requestUri to bLink.

*Example response:*

```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
"request_uri" : "urn:ietf:params:oauth:request_uri:OsL1Z3VqIxAT9R77wB7KCw.5-cQUNt9DygE4XxnYjysnw",
"expires_in" : 60
}
```

22. bLink returns requestUri to Client to be used in the authorization request


#### Grant Management

:warning: To be completed.

### OAuth 2.0 Authorization Code Grant flow

23. SU starts standard OAuth 2.0 authorization code grant flow (`response_type=code`) by redirecting to the Auth Server of the SP with the clientId, requestUri and the providerId as parameters.\

*Example request:*

```
HTTP/1.1 302 Found
location: https://secure.fi.example.com/oauth/authorize?client_id=654321&request_uri=urn%3Aietf%3Aparams%3Aoauth%3Arequest_uri%3AOsL1Z3VqIxAT9R77wB7KCw.5-cQUNt9DygE4XxnYjysnw&provider_id=99999
```

24. UserAgent redirects to Auth Server

25. Auth Server of SP
    * validates the (existence of) client_id and request_uri,
    * executes any other actions required to verify correctness of request (e.g. validates the PAR if this was not done in the Pushed Authorization Request phase),
    * optionally: uses the provider_id in multi-tenant environments to determine the corresponding tenant for login and consent,
    * redirects to consent page (either directly if already logged in, or otherwise through a detour with the login page).

26. If user is not already logged in: logs in to SP application. A restricted session is created, which allows only functions required in the context of consent giving.

30. Auth Server redirects to consent page

31. UserAgent redirects to consent page

32. Using the clientId from the authorization request the SP retrieves the SU information from bLink API directory.

*Example:*

```
GET /api/bankingservices/b-link-consent-3/platform/v3/directory/clients/654321
host: api-cert.six-group.com
```

33. bLink returns SU details.

34. Resource Server uses clientId and requestUri from the authorization request to fetch the PAR from the Auth Server. This information is used to render the consent page (scope, username, consentName, grantId, ...) and for redirecting back to the Client (redirectUri, state).

35. Auth Server returns PAR to Resource Server.

36. If the PAR contains a grantId: The Resource Server queries the consent from the Auth Server.

37. Auth Server returns consent to Resource Server.

38. Prefill the consent page with the data from the PAR. In addition, the form is filled with the data from the existing grant, if any. Basically, this step decides whether a new consent should be created or an existing one should be updated (CREATE vs. MERGE), where as Consent 2.0 supports CREATE only.

*Open questions PAR*
* Should the redirect_uri be checked against the directory value strictly? See "Pushed Authorization Requests parameters", value 3).

39. User gets consent page prefilled with SU information, the SU username. The user defines consent (e.g. for access to account and payments).

40. User defines consent.

41. User commits consent to Auth Server.

42. SP application stores SU, consent and (if supported by SP) the SU username (preferably as a hashed value) in the user's profile.

43. Auth Servers add or updates consent.

44. Auth Server returns consent info for signing.

45. Resource Server returns page for signing consent.

46. User signs the consent, the SU and optionally the SU username according to the policies of the SP (e.g. using 2nd factor, similar to signing new creditors in e-Banking).

47. User submits signed consent.

48. Store signature.

49. Return status.

50. Retrieve an authorization code from the Auth Server.

51. Generate authorization code.

52. Return authorization code.

53. Resource Server to redirect back to Client using redirectUri and state parameter from PAR along with the authorization code received from the Auth Server. Resource Server finally terminates the restricted session.

54. Redirect to Client.