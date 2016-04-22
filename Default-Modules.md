# Database Module
The Database module defines and manages the connection to the MongoDB database. Despite its simplicity, this module is fundamental and it is used by higher-level modules for the communication with the database. 

# Users Management Module
The User Management module implements a complete user management and authentication system, including user registration, login, and administration pages for users management; it also implements role and group concepts, thus introducing the concept of authorization.
In fact, in the portal, any user has a role and can belong to zero or more groups: this lets any module to restrict the access depending on group, or role membership. 

For example, only administrator users can access administration pages, and only registered users can access a particular section of the portal.

# Persistence API Module
The Persistence API Module defines and implements a simple and flexible interface to store, retrieve and manage heterogeneous data on the MongoDB database.

The Persistence API defines entities and collections. An entity is a data stored with some additional metadata, like creation, update time or the creator user. A collection is a set of entities, each of which must belong only to one collection.

The Persistence API defines a CRUD (Create-Read-Update-Delete) access to any collection for both external and internal applications, through a RESTFul Web Service or an internal API, that can be directly used by other modules without any overhead. It is possible to use any fully-featured MongoDB query to retrieve entities complying the chosen conditions.
The Persistence API relies on the User Management Module to ensure security and user authentication on the stored data. By default, an entity is accessible only by the creator user, but its read and write access policy can be changed, using a groups-based policy. The creator user, in fact, can authorize a group to read or write an entity. Moreover, the user can grant public read or write access to the entity.

For example, an entity created by the user A can be viewed by anyone, but only the “registered users” group can modify it.
Collections can be created or deleted only by administrator users, but can be viewed by anyone.
The Persistence API Module is fundamental since it allows to store and retrieve persistence data without any effort, enabling a ready-to-use persistence layer. Moreover, this layer is integrated with an AngularJS library that implements all the methods necessary to give a quicker and simpler access to the persistent data.
