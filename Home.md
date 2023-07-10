# Common Object Management Service

A microservice for managing access control to S3 Objects

## Resources

- [Home](Home)
- How to use the API:
  - [Endpoint Notes](Endpoint-Notes)
    - [Bucket](Permissions)
    - [Object](Permissions)
    - [Permissions](Permissions)
    - [Metadata and Tags](Metadata-Tag)
  - bucket management (spaces)
  - limitations
    - no sync
    - single level

- Authentication
  - user jwt pattern
  - additional modes (only if self-hosting)
  - no service accounts except basic auth in self-hosted mode

- [Deployment Guide](Deployment-Guide)
  - CONFIG
  - auth modes
  - bucket creds encryption
  - [Architecture](Architecture)
    - simplified diagram (node, S3, optional DB and OIDC)
    - database (mve to README)
    - code structure (move to READ me)

- The Hosted Service
  - [Hosting Considerations](Hosting-Considerations)
    describe limitations
    link to FAQ
  - [Hosted Service Onboarding](Hosted-Service-Onboarding)
  - [Hosted Service Architecture](Hosted-Architecture)
  - [General Use](General-Use)
  - only OIDC AUth option (refer to deployment guide > auth modes)
  - no service accounts except basic auth in seelf-hosted mode
  - buckets (provision)
  - data security
  - privacy

- [Product Roadmap](Product-Roadmap)

### Contacts

COMS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).

Email: <NR.CommonServiceShowcase@gov.bc.ca>

Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
