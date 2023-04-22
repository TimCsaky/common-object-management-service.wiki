
The COMS api is now available as a hosted service.<br />
<small>Note: For more custom features, consider [self-hosting COMS](https://hub.docker.com/r/bcgovimages/common-object-management-service/) in your own infrastructure.</small>

Details of the Hosted COMS service:

- Available as a REST api (https://coms.api.gov.bc.ca)
- Works with various s3-compatible object-storage service providors (eg: Dell ECS, AWS and Minio)
- uses the Pathfinder SSO ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service) for authentication.<br />
<small>(read more about [Access Control](#access-control) below.)</small>
- Running on the OpenShift platform in the BCGov Private Cloud PaaS
- Uses a secure and fail-safe Postgres database
- [Access control](https://github.com/bcgov/common-object-management-service/wiki/Permissions#access-model) for your files and metadata
- Strict data privacy control enabled (requires READ permission on bucket or object to discover or access the file)
- Integration with [BCBox](https://bcgov.github.io/common-service-showcase/services/coms.html) allowing users to find their files in a we

### Access Control

To upload files or use the COMS Access Control features of the service, your requests to the COMS API must include an Authorization header containing an OIDC JWT (User ID token).
This JWT must be issued in the Pathfinder SSO ['Standard Realm'](https://github.com/bcgov/sso-keycloak/wiki#standard-service). COMS uses this JWT to verify the identity of users as part of the Access Control model. Supported IDP's are currently limited to IDIR and BCeID.

### Use cases

- BCeID (Basic or Business) users of your web application submitting documents to BC Govt. staff
- An API for a document management interface in your application
- Uploading a file and making it publicly available to download in a browser

### Example patterns for integration

A possible use for COMS could be to implement a document management feature in your website (client application). The following steps describe how that might work.

#### submitting a file

- `User A` logs in to your application via the Pathfinder SSO's standard realm; the user's JWT is stored in the browser's cache
- The user fills in a web form on your website attaching a document from their computer (a common user experience)
- When the user submits this web form, the client application sends a HTTP request to the COMS api - a multipart/form-data POST to the [Create Object](https://coms-dev.api.gov.bc.ca/api/v1/docs#tag/Object/operation/createObjects) endpoint (attaching the User A's JWT in an Authorization header)
- COMS will do the following
  - inspect the JWT and create a user record in the COMS database
  - pass the file to an S3 bucket
  - grant all PERMISSIONS to that user

#### sharing a file

- a client application can call the COMS [User Search](https://coms-dev.api.gov.bc.ca/api/v1/docs#tag/User/operation/searchUsers) endpoint to return a list of matching users in the COMS database
- the client application makes a request to the [Add Permission](https://coms-dev.api.gov.bc.ca/api/v1/docs#tag/Permission/operation/objectAddPermissions) endpoint to grant a Government employee READ permission on the file.

#### Goverment employee downloads file

- `User B` logs in to the client application
- Client application makes request to [Read Object](https://coms-dev.api.gov.bc.ca/api/v1/docs#tag/Object/operation/readObject) (attaching the User B's JWT in an Authorization header)
- COMS will verify...


