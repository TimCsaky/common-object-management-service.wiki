For instructions on running COMS please refer to our [Application README](https://github.com/bcgov/common-object-management-service/blob/master/app/README.md).

## Authentication Modes

The mode you choose will depend on the role COMS will play in your use-case.
This flexibility is intended to makes COMS more *compatible* with your architecture.

The Authentication modes are:

- Unauthenticated
- Basic
- OIDC
- Full (Basic and OIDC)

### Unauthenticated

- Requests to COMS dont include an Authorization header
- File access can be given to a user as an expiring download link
- This mode is suitable for allowing file uploads from unauthenticated users
- This mode would suit a workflow where authentication is provided by the client application
- Doesn't require a COMS database
- Object/User permissions are not supported
- User tracking/auditing is not supported
- Planned metadata/tagging reverse searching is not supported

### Basic

- Client application should includes a BASIC Auth Authorization header with requests to the COMS API
- Provides an 'all or nothing' permission model
- Suitable for an admin interface to the object store
- Suitable for service client-level operations where the request is authorized in the scope of the application rather than for a specific user
- Doesnt require a COMS database

### OIDC

- Request to COMS API should include a Bearer Token type Authorization header.
- In this mode, COMS should be configured to use the same OIDC realm as your client application. 
- If a user has logged into your application COMS can also verify the identity of the current user with the existing JWT (jwt.sub or configured key) in the browser's cookie storage.
- The user's OIDC ID or any key of the JWT (configurable) will become the primary identifyer for that user entity in the COMS database.
- File permissions can be granted to the user through the COMS API

### Full

- Both OIDC and Basic Auth modes enabled
