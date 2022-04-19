# Endpoint Notes

This page outlines the general usage patterns and organization of the COMS API and is mainly intended for a technical audience, and for people who are planning on implementing and leveraging the API endpoints.

## Table of Contents

- [Object](#object)
- [Permission](#permission)
- [User](#user)

## Object

*Operations directly influencing an S3 Object. Certain operations not available without a database.*

Object operation endpoints directly inflence and manipulate S3 objects and information inherent to them. These set of endpoints serve as the main core of COMS, focusing on CRUD operations for the objects themselves.

- `CREATE /object` and `POST /object/{objId}` accept files with a multipart/form-data body. For the create endpoint, you can specify any arbitrary number of custom-named, unique form keys for each file you want to upload; each file will be uploaded and receive their own object identifier upon completion. (You do not need to use the fieldname "anyKey" - that's just an example!)
- `GET /object/{objId}` is to be used the most as this is the main endpoint for users to directly accessing and downloading objects.
- `HEAD /object/{objId}` should be used for situations where you need to get information about the object, but do not want the binary stream of the object itself.
- `DELETE /object/{objId}` permanently deletes either the object or a specific version of the object. This is a hard delete, so make sure you mean it before calling this endpoint!
- The `GET /object` search and `PATCH /object/{objId}/public` public toggle require a backing database in order to function.

## Permission

*Operations for managing User Access Control to S3 Objects. Not available without a database.*

Permission operation endpoints directly focus on binding users to objects with permissions. All of these endpoints require a database to function. Existing permissions can be searched for using `GET /permission`, and standard create, read and delete operations for permissions exist to allow users to modify access control for specific objects they have management permissions over.

## User

*Operations to list valid queryable users and identity providers. Not available without a database.*

User operation endpoints focus on exposing known tracked users and identity providers. All of these endpoints require a database to function. These endpoints serve as a reference point for finding the right user and identity to manipulate in the Permission endpoints. As COMS is relatively agnostic to how a user logs in (it only cares that you exist), the onus of determining which identity provider a user uses falls onto the line of business to handle, should that be something that needs monitoring.
