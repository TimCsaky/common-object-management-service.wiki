# Common Object Management Service

A microservice for managing access control to S3 Objects

## Resources

- [Home](Home)

- API Usage Guide
  - [Authentication](Authentication)
  - [Endpoint Notes](Endpoint-Notes)
    - [Permissions](Permissions)
    - [Metadata and Tags](Metadata-Tag)
  - [Managing buckets](Buckets)
  - [Use-Case Examples](Use-Case-Examples)

- Deployment-Guide - install COMS in your own environment for extra features
  - [Architecture](Architecture) - How the API works
    - [Database](Database)
    - [Code Design](Code)
  - [Configuration Options](Configuration)
    - [Object Storage](Configuration#os)
    - [Authentication Modes](Configuration#auth) - keycloak or basic
    - [Bucket Credentials Encryption](Configuration#encrypt)
    - [Privacy Controls](Configuration#privacy)

- The Hosted Service
  - [Hosting Considerations](Hosting-Considerations)
  - [Hosted Service Architecture](Hosted-Architecture)
  - [Hosted Service Onboarding](Hosted-Service-Onboarding)
    - [User Authentication]()
      - only OIDC AUth option (refer to deployment guide > auth modes)
      - no service accounts except basic auth in seelf-hosted mode
    - buckets (provision)
    - data security (ref: bucket creds encryption)
    - privacy (privacy mpde)
    - dev > dev etc

      describe limitations
      link to FAQ

- [Product Roadmap](Product-Roadmap)

### Contacts

COMS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).

Email: <NR.CommonServiceShowcase@gov.bc.ca>

Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
