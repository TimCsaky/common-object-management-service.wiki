
The COMS api is now available as a hosted service for Clients within BC Government.<br />
<small>Note: For more custom features, consider [self-hosting COMS](https://hub.docker.com/r/bcgovimages/common-object-management-service/) in your own infrastructure.</small>

Details of the Hosted COMS service:

- uses the Pathfinder SSO ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service) for authentication.
- Running on the OpenShift platform in the BCGov Private Cloud PaaS
- Uses a secure and fail-safe Postgres database
- [Access control](https://github.com/bcgov/common-object-management-service/wiki/Permissions#access-model) for your files and metadata
- Strict data Privacy controls enabled (requires READ permission on bucket or object to discover or access the file)

**For basic features see the [General Use](General-Use) page and [Endpoint Notes](Endpoint-Notes).**

### Contact Us to find out more

COMS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).
Email: <NR.CommonServiceShowcase@gov.bc.ca>
Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
