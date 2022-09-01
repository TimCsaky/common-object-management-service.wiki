# Permissions

This page outlines the general design used for managing User Access Control to S3 Objects. This page is mainly targeted for users and for people who are planning on implementing and leveraging the API endpoints.

## Table of Contents

- [Overview](#overview)
- [Access Model](#access-model)
- [Permission Codes](#permission-codes)
  - [Mode Considerations](#mode-considerations)
- [Public](#public)

## Overview

Permission operation endpoints directly focus on associating users to objects with specific permissions. All of these endpoints require a database to function. Existing permissions can be searched for using `GET /permission`, and standard create, read and delete operations for permissions exist to allow users to modify access control for specific objects they have management permissions over.

## Access Model

COMS uses a Discretionary Access Control (DAC) model for granting access to and sharing objects. This model was chosen in order to maximize the ability for users and clients to be able to choose at will who they wish to share their object with. The primary benefits of the DAC model are:

1. Simplicity - as long as a user has a permission attached to the object, they will be able to access the object resource
1. Flexibility - access control management is decentralized, allowing resource owners to grant and revoke access to their objects at will without the overhead of going through a chain of command.
1. Granularity - the data owner is able to add or remove access permissions based on indidual needs and concerns

The key thing to take from COMS object access control model is that it is decentralized, and the original uploader of the object will have general ownership rights to share and distribute their objects at will. If your use cases require more oversight and classification, you may want to consider implementing a different access control model that better reflects your needs and overlay that over the COMS DAC model.

## Permission Codes

COMS DAC model contains 5 discrete permission codes. Each of the codes represents a different set of permissions and actions that are allowed to be performed on the object. For the most part, the permissions follow general CRUD principles and should be relatively self-explanatory.

| PermCode | Permission | Description |
| --- | --- | --- |
| `CREATE` | Create | Grants object creation permission. Normally only the owner will have this permission assigned. |
| `READ` | Read | Grants object read permission. Ignored when in public mode. |
| `UPDATE` | Update | Grants object update permission. Allows user to upload a new version and/or edit metadata/tags for the object. |
| `DELETE` | Delete | Grants object deletion permission. Allows user to delete objects and versions. |
| `MANAGE` | Manage | Grants object permission management. Allows the user to add/remove these permissions to other users. |

Note that should you have the `MANAGE` permcode, it is possible for you to delete and lock yourself out of your own object if you are not careful! COMS does not provide any safeguards for accidental lockouts when authenticating as a user. In the event this occurs, you must contact the custodian of your COMS instance. They will likely need to authenticate as a basic auth superuser to restore your permissions on the object.

### Mode Considerations

- These permissions will be enforced when your instance of COMS is running in `OIDCAUTH` or `FULLAUTH` modes and requires a database.
- Both `NOAUTH` and `BASICAUTH` modes will ignore permissions as they are not in scope of security enforcement.
- While running in `FULLAUTH` mode, if the client authenticates with a Basic authorization header, permissions will be ignored as basic auth behaves as a system superuser and has "sudo" permissions to the COMS system.

## Public

The simplest way of sharing your objects as a data owner is to set your object as public through the `PATCH /object/:objId/public` endpoint. When an object is marked as public, any anonymous user or entity will be able to read and download that object. In this state, all granular DAC permission codes are effectively ignored for the read object operation, as the public flag will override those permissions.
