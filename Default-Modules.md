The default modules are a set of modules that comes with the portal. They provide base features, that can be used by your own module.


# Database Module
The Database module defines and manages the connection to the MongoDB database. Despite its simplicity, this module is fundamental and it is used by higher-level modules for the communication with the database.

# Configurations Module
The Configuration module exposes a simple API to save and retrieve configurations. This module is used by other modules to save preferences and similar.
The configurations are saved in the database, adding the possibility to scale up the entire portal.

# Logger Module
The Logger module defines an API for logging. It is based on the NodeJS library [Winston](https://github.com/winstonjs/winston) and it uses multi-transport by default. In details, logs are written inside the 'build/logs/' folder, in a file named 'log.txt'. Logs are also saved in a separate MongoDB database ('portallogs' by default).
The Logger module also implements an Administration interface, where it is possible to visualize the logs saved in the db, filtering them by level, message and time intervals.

# Users Management Module
The User Management module implements a complete user management and authentication system, including user registration, login, and administration pages for users management; it also implements role and group concepts, thus introducing the concept of authorization.
In fact, in the portal, any user has a role and can belong to zero or more groups: this lets any module to restrict the access depending on group, or role membership.

For example, only administrator users can access administration pages, and only registered users can access a particular section of the portal.

# Persistence API Module
The Persistence API Module defines and implements a simple and flexible interface to store, retrieve and manage heterogeneous data on the MongoDB database.

The Persistence API defines documents and collections. A document is a data stored with some additional metadata, like creation, update time or the creator user. A collection is a set of documents, each of which must belong only to one collection.

The Persistence API defines a CRUD (Create-Read-Update-Delete) access to any collection for both external and internal applications, through a RESTFul Web Service or an internal API, that can be directly used by other modules without any overhead. It is possible to use any fully-featured MongoDB query to retrieve documents complying the chosen conditions.
The Persistence API relies on the User Management Module to ensure security and user authentication on the stored data. By default, a document is accessible only by the creator user, but its read and write access policy can be changed, using a groups-based policy. The creator user, in fact, can authorize a group to read or write a document. Moreover, the user can grant public read or write access to the document.

For example, a document created by the user A can be viewed by anyone, but only the “registered users” group can modify it.
Collections can be created or deleted only by administrator users, but can be viewed by anyone.
The Persistence API Module is fundamental since it allows to store and retrieve persistence data without any effort, enabling a ready-to-use persistence layer, similar to a Backend-As-A-Service. Moreover, this layer is integrated with an AngularJS library that implements all the methods necessary to give a quicker and simpler access to the persistent data.

# Repository Module
The Repository Module allows Administrators to upload files up to 5MB that will be directly saved in the MongoDB Database.
The files can be retrieved as standard static files and they can be accessed by anyone, without any restrictions.
The files are stored in a classical folder-tree schema, supporting nested folders. These files are intended to be static resources, like images or css files, to be used inside web pages.

# CMS Module
The CMS Module defines the registration, login and logout user pages, using the interface exposed by the User Management Module.

Moreover, it defines a menu and web pages.

The web page can be used to display some simple HTML pages, containing information like institute information, help pages and so on. Each web page can be edit through the administration interface, and each page can be accessed only by a particular set of user groups. In this way, it is possible to restrict the access of a particular page, for example a help page, only to the correct users.

The menu is formed by a set of menu item. Each menu item can link to a CMS web page, or to external pages (for example, served by another module). As for web pages, each menu item can be viewed and accessed only by a restricted set of user groups.

The CMS module exposes also an API to include the menu inside other web pages served by other modules. This is extremely important, since it allows a consistence interface through the all web portal.
From an implementation point of view, the CMS module uses the Persistence API Module to save and retrieve web pages and menu items. In particular, the Web Service API is used from the Administration UI, that is implemented as an AngularJS application. The internal API is used to generate the menu and the page content for the standard user interface.


# Mail Module
The Mail Module is a simple module that exposes a simple API to send emails.
It is used by other modules, like the User Management Module, to send welcome email or lost-password email.


# Theme Module
The Theme Module simple exposes to other modules a template, to ensure consistency against the whole web portal. Moreover, using a shared theme module, the personalization process of the web portal is simpler and easier.

# Root Module
The Root module performs a redirect from the root of the web portal to a chosen path. It is possible to modify its configuration using the Administration interface.

# 404 Module
The 404 module setups the Express framework in order to manage error pages for 404 or 500. It also print a pretty stack trace.

# Admin Module
The Admin module manage the Administration interface. It collects information about the installed modules, and provide a uniformed access to the different Administration pages defined in the different modules.


# Installer Module
The Installer module is created to automatically setup a decent installation of PortalTS. It will help you to create the first administrator user, and it automatically generates the basic menus and cms pages.
