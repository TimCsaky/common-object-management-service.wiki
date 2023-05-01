
The COMS API is available as a hosted service for Clients within BC Government.

Note: For more custom feature requirements, consider [self-hosting COMS](https://github.com/bcgov/common-object-management-service/wiki/Self-Hosting-COMS) in your own infrastructure.

Details of the Hosted COMS service:

- Uses the Pathfinder SSO ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service) for authentication.
- Runs on the OpenShift platform in the BCGov Private Cloud PaaS
- Uses a secure and fail-safe Postgres database with Patroni
- [Access control](https://github.com/bcgov/common-object-management-service/wiki/Permissions#access-model) for your files and metadata
- Strict Data Privacy controls enabled (requires READ permission on bucket or object to discover or access the file)

**For basic features, see the [General Use](General-Use) page and [Endpoint Notes](Endpoint-Notes).**

## Contact us to find out more

COMS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).<br />
Email: <NR.CommonServiceShowcase@gov.bc.ca><br />
Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
