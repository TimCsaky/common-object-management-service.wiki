# API User Guide

- Authentication
- Endpoint Notes
- API Usage Patterns
- Configuring buckets



## [Authentication](auth)

The method of authentication used when making a request to the COMS API will depend on the [Authentication Modes](Deployment-Guide#authentication-modes) enabled on the COMS API deployment you are using.

**Note: The BC Gov Hosted COMS service currently only allows OIDC Authentication using JWT's issued in the SSO `standard` keycloak realm.**

### OIDC Authentication

With COMS running in this mode, all requests to the COMS API must be authenticated using a **User ID token** (JWT) issued by an OIDC authentication realm. The JWT should be added in an Authorization header (type `Bearer` token).

COMS can only authenticate using JWT's issued by one OIDC realm that must be configured when COMS is deployed. JWT's are typically issued to an application and saved to a user's browser when he/she signs-in to a website through the [Authorization Code Flow](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth). Both the website (client app) and the instance of COMS must be configured to use the same OIDC authentication realm in order for the JWT to be valid.

When COMS receives the request, it will validate the JWT (by calling the OIDC realm's token endpoint). The JWT is a reliable way of verifying the the user's identity on which the COMS permission model is based.

### Basic Auth

If 'Basic Auth Mode' is enabled in your COMS instance, requests to the COMS API can be authenticated using an HTTP Authorization header (type `Basic`) containing a username and password configured in COMS.

This mode offers a more direct access like a 'service account' authorized in the scope of the application rather than for a specific user and by-passes the COMS object/bucket permission model.

### Unauthenticated Mode

This mode configuration is generally recommended when you expect to run COMS in a highly secured network environment and do not have concerns about access control to objects as you have another application handling that already.


## [Configuring Buckets](config-buckets)

- COMS can be configured with a 'default' bucket.
- Additional Buckets must be 'registered' using the [createBucket]() endpoint.
- Permissions can be granted at the bucket and object level
- When a 'bucket' is regsitered it is 'mounted' at the path within the bucket specified in the `key`
- include a note about hierarchy


## API Usage Patterns

The following steps describe how a document management interface in your application could potentially leverage COMS:

### Uploading a file

1. `User A` logs in to your application via an OIDC Authentication realm; the user's JWT is stored in the browser's cache.
2. The user fills in a web form on your website attaching a document from their computer (a common user experience).
3. When the user submits this web form, the client application sends a HTTP multipart/form-data POST to the [Create Object](https://coms.api.gov.bc.ca/api/v1/docs#tag/Object/operation/createObjects) endpoint (attaching the User A's JWT in an Authorization header).
4. COMS will do the following
    - Inspect the JWT and create a user record in the COMS database
    - Pass the file to an S3 bucket
    - Grant all PERMISSIONS to that user

#### Sharing a file

5. Client application can do the following:
    - Call the COMS [User Search](https://coms.api.gov.bc.ca/api/v1/docs#tag/User/operation/searchUsers) endpoint to return a list of matching users in the COMS database.
    - Call the [Add Permission](https://coms.api.gov.bc.ca/api/v1/docs#tag/Permission/operation/objectAddPermissions) endpoint to grant a Government employee READ permission on the file.

#### Downloading a file

6. `User B` logs in to the client application.
7. Client application makes request to [Read Object](https://coms.api.gov.bc.ca/api/v1/docs#tag/Object/operation/readObject) endpoint (with User B's JWT in an Authorization header)
    - COMS will verify User B using the JWT and look up permissions for the file in the COMS database
    - COMS will then respond with a redirect to a pre-signed url to the source object in the storage server or allow direct download via proxy

For full implementation details of the COMS API, visit the [BCBox](https://github.com/bcgov/bcbox) repository.
