# Endpoint Notes

This page outlines the general usage patterns and organization of the COMS API. This article is intended for a technical audience, and for people who are planning on using the API endpoints.

## Table of Contents

- [Bucket](#bucket)
- [Object](#object)
  - [Metadata](#metadata)
  - [Tag](#tag)
  - [Version](#tag)
- [Permission](#permission)
- [User](#user)

## Bucket

*Operations for managing S3 Bucket(s). Certain operations not available without a database.*

Bucket operation endpoints focus on registering and tracking user-defined S3 bucket endpoints. These set of endpoints offer the usual CRUD operations for bucket resource management.

- `CREATE /bucket` and `PATCH /bucket/{bucketId}` will pre-emptively check to see if the proposed credential changes represent a network-accessible bucket. These endpoints will yield an error if it is unable to validate the bucket.

## Object

*Operations directly influencing an S3 Object. Certain operations not available without a database.*

Object operation endpoints directly influence and manipulate S3 objects and information inherent to them. These set of endpoints serve as the main core of COMS, focusing on CRUD operations for the objects themselves.

- `CREATE /object` and `POST /object/{objectId}` accept files with a multipart/form-data body. For the create endpoint, you can specify any arbitrary number of custom-named, unique form keys for each file you want to upload; each file will be uploaded and receive their own object identifier upon completion. (You do not need to use the fieldname "anyKey" - that's just an example!).
- `GET /object/{objectId}` is to be used the most as this is the main endpoint for users to directly accessing and downloading objects.
- `HEAD /object/{objectId}` should be used for situations where you need to get information about the object, but do not want the binary stream of the object itself.
- `DELETE /object/{objectId}` deletes either the object or a specific version of the object. COMS follows the S3 standard for [deleting versioned objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html)
  - If versioning is enabled, calling `/object/{objectId}` is a soft-delete, adding a 'delete-marker' version. To restore this object, remove the delete-marker with `/object/{objectId}?versionId={VersionId of delete-marker}`. To hard-delete a versioned object, you must delete the last version `/object/{objectId}?versionId={last version}`.
  - calling in the Delete endpoint on a bucket without versioning is a hard-delete.
- The `GET /object` search and `PATCH /object/{objectId}/public` public toggle require a backing database in order to function.

### [Metadata](Metadata-Tag)

*Operations for managing Metadata belonging to an S3 Object.*

Metadata operation endpoints directly focus on the manipulation of metadata of S3 Objects. Each endpoint will create a copy of the object with the modified metadata attached.

More details found here: [Metadata and Tags](Metadata-Tag)

### [Tag](Metadata-Tag)

*Operations for managing Tags belonging to an S3 Object.*

Tag operation endpoints directly focus on the manipulation of tags of S3 Objects. Unlike Metadata, Tags can be modified without the need to create new versions of the object.

More details found here: [Metadata and Tags](Metadata-Tag)

### Version

*Operations to list object versions. Not available without a database.*

Version specific operations focus on listing and discovering versioning information known by COMS. While the majority of version-specific operations are available as query parameters in the Objects endpoints, the `GET /object/{objectId}/version` endpoint focuses on letting users discover and list what versions are available to work with.

## [Permission](Permissions)

*Operations for managing User Access Control to S3 Objects. Not available without a database.*

Permission operation endpoints directly focus on associating users to objects with specific permissions. All of these endpoints require a database to function. Existing permissions can be searched for using `GET /permission`, and standard create, read and delete operations for permissions exist to allow users to modify access control for specific objects they have management permissions over.

More details found here: [Permissions](Permissions)

## User

*Operations to list valid queryable users and identity providers. Not available without a database.*

User operation endpoints focus on exposing known tracked users and identity providers. All of these endpoints require a database to function. These endpoints serve as a reference point for finding the right user and identity to manipulate in the Permission endpoints. As COMS is relatively agnostic to how a user logs in (it only cares that you exist), the onus of determining which identity provider a user uses falls onto the line of business to handle, should that be something that needs monitoring.
