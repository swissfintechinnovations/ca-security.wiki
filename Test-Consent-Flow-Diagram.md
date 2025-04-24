# Consent Flow Diagram
This is a test to see if MerMaid diagrams are displayed correctly.
Start of diagram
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

  box SIX
    participant BL as bLink
  end

  box Service Provider
    participant RS as Resource-Server
    participant AS as Auth-Server
   end

note over User, BL : Preparation
rect rgba(200, 150, 150, .15)
User ->> UA: Login to Client

UA ->> CL: Login to Client
activate CL
CL -->> UA: Return start page
deactivate CL

User ->> UA: Open provider<br>selection page
UA ->> CL: Open provider<br>selection page
activate CL
CL ->> BL: Get list of<br>active providers
activate BL
BL -->> CL: Return list of<br>active providers
deactivate BL
CL -->> UA: Return provider<br>selection page showing<br>active providers
deactivate CL

User ->> UA: Select a provider<br>to connect to
UA ->> CL: Select a provider<br>to connect to
activate CL
CL ->> BL: Get provider details
activate BL
BL -->>CL: Return provider details
deactivate BL
end


note over CL, AS: Pushed Authorization<br>Request

rect rgba(200, 200, 150, .2)
CL ->> CL: Prepare pushed<br>authorization request<br>(PAR)
CL ->> BL: Post PAR
activate BL
BL ->> AS: Post PAR
activate AS
AS ->> AS: Authenticate bLink
AS ->>+BL: Get client details
BL -->>-AS: Return client details

AS ->> AS: Validate PAR
AS ->> AS: Generate requestUri<br>and store PAR
AS -->> BL: Return requestUri
deactivate AS

BL -->> CL: Return requestUri
deactivate BL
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
RS ->> BL: Get Client details
activate BL
BL -->> RS: Return details of Client
deactivate BL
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
CL ->> BL: Get tokens
activate BL
BL ->> AS: Get tokens
activate AS
AS ->> AS: Verify authCode, requestUri,<br>codeVerifier and clientId
AS ->> AS: Generate refresh and<br>access tokens
AS -->> BL: Return tokens
deactivate AS
BL -->> CL: Return tokens
deactivate BL
CL ->> CL: Store tokens
end
CL -->> UA: Return status page<br>showing result/status<br>of consent flow
deactivate CL

```
End of diagram

