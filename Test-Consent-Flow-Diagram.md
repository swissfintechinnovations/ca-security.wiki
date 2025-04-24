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

