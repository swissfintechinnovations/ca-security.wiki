![SFTI_Banner](https://user-images.githubusercontent.com/116151702/232762217-ac254483-0d25-4234-857b-376ff8dbb1e7.png)
![ca-security](https://github.com/swissfintechinnovations/ca-security/assets/116151702/72c5a7f2-9d92-40ab-aca7-b39049836153)

***

# Introduction

This is the official SFTI repository for the Common API Security & Consent Management.
The ca-security working group is responsible for the underlying security aspects of the Common API specifications. While the individual Common API specifications focus on their respective business logic, the work of the ca-security group enables Service Users and Service Providers to implement these business APIs in a secure and standardized way.

This repository therefore covers overarching security topics, with a particular focus on access control. Including the following topics:
* Consent Management
* Strong Customer Authentication (SCA)

The following diagram shows the high-level interaction model: a customer uses the app of a service user, which can access a service provider either directly or via an API platform.
```mermaid 
flowchart LR
    customer([Customer])
serviceUser([Service User])
api_platform([Optional: API Platform])
serviceProvider([Service Provider<br/>])

customer -->|uses | serviceUser
serviceUser -->|direct access| serviceProvider
serviceUser -->|access via platform| api_platform
api_platform -->|routed access| serviceProvider
```

This repository builds on established API security standards and recommendations for the financial sector. Secure implementation of Common API use cases is based on core API security principles.
Swiss market–specific requirements are addressed through the FAPI 2.0 Swiss Profile. Together, these elements provide the foundation for secure consent management and strong customer authentication.

```mermaid 
flowchart TB
  subgraph ROW1[" "]
    direction LR
    CM[Consent Management]
    SCA["Strong Customer<br/>Authentication"]
  end

  subgraph ROW2[" "]
    direction LR
    FAPI[FAPI 2.0 Swiss Profile]
    CAP["Common API<br/>Security<br/>Principles"]
  end

  classDef red fill:#d83b35,stroke:#d83b35,color:#ffffff,rx:10,ry:10;
  class CM,SCA,FAPI,CAP red;

  style ROW1 fill:transparent,stroke:transparent;
  style ROW2 fill:transparent,stroke:transparent;
  ```

Please use the menu to the right to navigate through the available content.

# Additional resources
 