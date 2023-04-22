### Should I self-host COMS or use the Hosted Service?

Feature Comparison:

| &nbsp; Feature|      &nbsp; Hosted      |  &nbsp; Self-Hosted |
|:----------|:-------------|:------ |
| &nbsp; Keycloak realm | &nbsp; Pathfinder's ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service) | &nbsp; any OIDC realm
| &nbsp; IDP support | &nbsp; `IDIR`<br />&nbsp; `Basic BCeID`<br />&nbsp; `Business BCeID` | &nbsp; configurable
| &nbsp; [BCBox](https://bcbox.nrs.gov.bc.ca/) integration | <ul><li>[x] </li></ul> | <ul><li>[ ] </li></ul>
| &nbsp; Hosting platform | &nbsp; [OpenShift](https://github.com/bcgov/common-object-management-service/wiki/Architecture#infrastructure) | &nbsp; any - deploy with:<br />&nbsp; [source code](https://github.com/bcgov/common-object-management-service/) or [Docker](https://hub.docker.com/r/bcgovimages/common-object-management-service/)
| &nbsp; Database Custodians | &nbsp; us | &nbsp; you
| &nbsp; Object storage custodians | &nbsp; you | &nbsp; you
| &nbsp; Multi-bucket support | <ul><li>[x] </li></ul> | <ul><li>[x] </li></ul>
| &nbsp; Strict [Privacy mode](https://github.com/bcgov/common-object-management-service/wiki/Deployment-Guide#privacy-mode)  | <ul><li>[x] </li></ul> | &nbsp; configurable
| &nbsp; [No-Auth mode](https://github.com/bcgov/common-object-management-service/wiki/Deployment-Guide#unauthenticated)| <ul><li>[ ] </li></ul> | &nbsp; configurable
| &nbsp; Custom configuration options | <ul><li>[ ] </li></ul> | <ul><li>[x] </li></ul>
