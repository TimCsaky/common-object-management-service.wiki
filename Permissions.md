# Permissions

This page outlines the general design used for managing User Access Control to S3 Objects. This page is mainly targeted for users and for people who are planning on implementing and leveraging COMS.

## Table of Contents

- [Overview](#overview)
- [Access Model](#access-model)
  - [Endpoints](#endpoints)
- [Permission Codes](#permission-codes)
  - [Resource Inheritance](#resource-inheritance)
  - [Overrides](#overrides)
  - [Mode Considerations](#mode-considerations)
- [Public](#public)

## Overview

When COMS is operating in either OIDCAUTH or FULLAUTH mode with a database, it will enforce access control and permissions to bucket and object resources. This is one of the core features offered by COMS, centered on leveraging your specified identity authentication provider. While the permission concepts were designed to hopefully be self-documenting and self-evident in nature, there are several nuances to how COMS leverages these permissions that we will discuss in further depth below.

## Access Model

COMS leverages what is known as a Discretional Access Control (DAC) model for granting access to and sharing buckets and objects. This model was chosen in order to maximize the ability for users and clients to be able to choose at will who they wish to share their resources with. The primary benefits of the DAC model are:

1. Simplicity - as long as a user has a permission attached to the resource, they will be able to access the resource.
1. Flexibility - access control management is decentralized, allowing resource owners to grant and revoke access to their objects at will without the overhead of going through a chain of command.
1. Granularity - the data owner is able to add or remove access permissions based on individual needs and concerns.

The key thing to take from COMS access control model is that it is decentralized, and the original creator of the resource will have general ownership rights to share and distribute their objects at will. If your use cases require more oversight and classification, you may want to consider implementing a different access control model that better reflects your needs and overlay that over the COMS DAC model.

### Endpoints

There are a suite of endpoints under the `/permission` path available for users to be able to interact with the COMS permission system. These endpoints directly focus on the following goals:

- List and search for all resources that a user has explicit or implicit permissions to
- Create, update and delete permission bindings for users to bucket and/or object resource

Permission operation endpoints directly focus on associating users to objects with specific permissions. All of these endpoints require a database to function. Existing permissions can be searched for using `GET /permission`, and standard create, read and delete operations for permissions exist to allow users to modify access control for specific objects they have management permissions over.

While any authorized user will be able to query for the current permission states to determine whether they have access to certain resources, only users that have the `MANAGE` permission for their associated resources will be able to modify, grant and revoke permissions to their specific resource at their discretion.

## Permission Codes

COMS DAC model contains 5 discrete permission codes. Each of the codes represents a different set of permissions and actions that are allowed to be performed on the resource. For the most part, the permissions follow general CRUD principles and should be relatively self-explanatory.

| PermCode | Permission | Description |
| --- | --- | --- |
| `CREATE` | Create | Grants resource creation permission. Normally only the owner will have this permission assigned. |
| `READ` | Read | Grants resource read permission. Ignored when in public mode for only objects. |
| `UPDATE` | Update | Grants resource update permission. Allows user to upload a new version and/or edit metadata/tags for the object, or to edit bucket details. |
| `DELETE` | Delete | Grants resource deletion permission. Allows user to delete objects and versions. |
| `MANAGE` | Manage | Grants resource permission management. Allows the user to add/remove these permissions to other users. |

Note that should you have the `MANAGE` permcode, it is possible for you to delete and lock yourself out of your own resources if you are not careful! COMS does not provide any safeguards for accidental lockouts when authenticating as a user. In the event this occurs, you must contact the custodian of your COMS instance. They will likely need to authenticate as a basic auth superuser to restore your permissions on the affected resources.

### Resource Inheritance

As of COMS v0.4.0, there is now a multi-leveled permission system relating to both buckets as well as objects. While the original core concepts of the DAC model still apply, there are a few key points of note:

- General permission grants and revocations focus on binding a user to a specific resource with a specific permission code.
- Logically, objects reside in specific buckets. As such, permissions are now computed based on whether you have permissions in either the bucket or the object, depending on which resource you are trying to access.

### Mode Considerations

- These permissions will be enforced when your instance of COMS is running in `OIDCAUTH` or `FULLAUTH` modes and requires a database.
- Both `NOAUTH` and `BASICAUTH` modes will ignore permissions as they are not in scope of security enforcement.
- While running in `FULLAUTH` mode, if the client authenticates with a Basic authorization header, permissions will be ignored as basic auth behaves as a system superuser and has "sudo" permissions to the COMS system.

## Public

The simplest way of sharing your objects as a data owner is to set your object as public through the `PATCH /object/:objId/public` endpoint. When an object is marked as public, any anonymous user or entity will be able to read and download that object. In this state, all granular DAC permission codes are effectively ignored for the read object operation, as the public flag will override those permissions.
