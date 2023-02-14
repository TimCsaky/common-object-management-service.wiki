# Deployment Guide

This page outlines the general deployment decisions you will need to consider before standing up COMS and is mainly intended for a technical audience, and for people who want to have a better understanding of how the system features interact with each other. For instructions on running COMS, please refer to our [Application README](https://github.com/bcgov/common-object-management-service/blob/master/app/README.md).

## Database Modes

COMS is designed to be able to run either with or without a database present. By default, COMS will run in no database mode, unless the `DB_ENABLED` environment variable is set to true.

When running without a database, your infrastructure deployment will be vastly simpler, but you will NOT have access to the following features:

- OIDC based authorization and access control
- Object/User permissions
- User tracking/auditing
- Metadata and tagging discovery searches

If you require any of the above features, you will need to consider running COMS with a database.

## Authentication Modes

COMS provides multiple modes of authentication. This flexibility is intended to makes COMS more *compatible* with your architecture. Depending on the roles you expect COMS to play in your use case, you will need to choose between one of the following four authentication modes:

- [Unauthenticated](#unauthenticated) (`NOAUTH`)
- [Basic](#basic) (`BASICAUTH`)
- [OIDC](#oidc) (`OIDCAUTH`)
- [Full](#full) (`FULLAUTH`)

### Unauthenticated

This mode is generally recommended when you expect to run COMS in a highly secured network environment and do not have concerns about access control to objects as you have another application handling that already.

- Clients do not require an Authorization header
- File access can be granted through a temporary expiring download link
- This mode is suitable for allowing arbitrary file uploads from unauthenticated users
- This mode would suit a workflow where authentication is provided by the client application
- Does not require a database

### Basic

This mode is generally recommended for systems where you expect to use COMS at a service-client level. Basic user/password protection is granted and enforced.

- Clients require a Basic Authorization header ([RFC 7617](https://datatracker.ietf.org/doc/html/rfc7617))
- Provides an "all or nothing" permission model
- Suitable for an admin interface to the object store
- Suitable for service client-level operations where the request is authorized in the scope of the application rather than for a specific user
- Does not require a database

### OIDC

This mode is generally recommended for systems where you expect users to interact with COMS in parallel to your line of business application. You will need to co-tenant and share realms with your application for this to work seamlessly.

- Clients require an OIDC JWT Authorization token header ([RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068))
- In this mode, COMS should be configured to use the same OIDC realm as your client application
- If a user has logged into your application, COMS can also verify the identity of the current user with the same existing JWT (jwt.sub or configured identity key)
- The JWT user subject or any identity key claim (configurable) will serve as the primary identifier for that user entity in the database
- File permissions can be granted and managed for users through the COMS API
- Requires a database

### Full

This mode is generally recommended for systems that need both user level and administrative level access to objects. This grants the full suite of functionality COMS offers, but care must be taken to ensure that access to objects is done securely from your line of business application.

- Both OIDC and [Basic](#basic) and [OIDC](#oidc) authentication modes are simutaneously enabled
- Requires a database

## Privacy Mode (coming soon)

COMS can be configured to run with a stricter content privacy masking.

By default, COMS will run in the standard permissive mode, allowing for greater search and discovery features, unless the `SERVER_PRIVACY_MASK` environment variable is set to true.

When enabled, the COMS API endpoints that search for objects or list objects matching input parameters will not expose metadata or tags related to objects.

Requests to the following endpoints will scope the results to data related to objects that the current user has READ permission for (either through the object, or inherited through the bucket in which the object exists.):

- `GET /object`
- `GET /object/tagging`
- `GET /object/metadata`
- `GET /version/tagging`
- `GET /version/metadata`

In addition, the following two endpoints that search/list all tags (or metadata) that exist in a COMS database will only return the tag/metadata `Key` and not allow you to filter by `Value`:

- `GET /tagging`
- `GET /metadata`

All behaviour affected by this Privacy is ignored when the API request is authenticated using the [Basic](#basic) Authentication.
For more details. Please see the COMS API Spec.

## Local S3 Store

### MinIO

It is possible to set up and connect to a local MinIO store by changing your local.json.

```json
"objectStorage": {
    "accessKeyId": youraccesskey,
    "bucket": yourbucket,
    "endpoint": "http://127.0.0.1:9000",
    "key": yourpathkey,
    "secretAccessKey": yoursecretaccesskey
  }
```
