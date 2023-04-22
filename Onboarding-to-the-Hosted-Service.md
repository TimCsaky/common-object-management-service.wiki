
# Onboarding to the Hosted COMS service

The COMS api is now available as a hosted service for Clients within BC Government.<br />
<small>Note: For more custom features, consider [self-hosting COMS](https://hub.docker.com/r/bcgovimages/common-object-management-service/) in your own infrastructure.</small>

Details of the Hosted COMS service:

- uses the Pathfinder SSO ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service) for authentication.<br />
<small>(read more about [Access Control](#access-control) below.)</small>
- Running on the OpenShift platform in the BCGov Private Cloud PaaS
- Uses a secure and fail-safe Postgres database
- [Access control](https://github.com/bcgov/common-object-management-service/wiki/Permissions#access-model) for your files and metadata
- Strict data Privacy controls enabled (requires READ permission on bucket or object to discover or access the file)

**For basic features see the [General Use](General-Use) page and [Endpoint Notes](Endpoint-Notes).**

### Access Control

To upload files or use the COMS Access Control features of the service, your requests to the COMS API must include an Authorization header containing an OIDC JWT (User ID token).
This JWT must be issued in the Pathfinder SSO ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service). COMS uses this JWT to verify the identity of users as part of the Access Control model. Supported IDP's are currently limited to IDIR and BCeID.

### Contact Us to find out more

COMS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).
Email: <NR.CommonServiceShowcase@gov.bc.ca>
Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
