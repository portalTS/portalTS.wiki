**PortalTS** is a new Web Portal developed in Typescript using the NodeJS and Express frameworks.

PortalTS is based on reusable and independent modules that can be combined to reduce development time. According to the NodeJS philosophy, each module should be as simple as possible and implements a single functionality. Modules can export a functionality that can be used by other modules, enforcing code reusability.

PortalTS loads modules on the bootstrap phase, using a configuration file to ensure modules loading order.
To be loaded in PortalTS, a module must implement a particular interface. Since PortalTS and any module are developed in Typescript, module error loading caused by typos and other typical Javascript errors, such as undefined functions or undefined function arguments, is dramatically reduced improving software reliability and stability.


1. [Portal Architecture and Module Definition](https://github.com/portalTS/portalTS/wiki/Portal-Architecture-and-Module-Definition)
2. [Default Modules](https://github.com/portalTS/portalTS/wiki/Default-Modules)
3. [Installation Guide](https://github.com/portalTS/portalTS/wiki/Installation-Guide)
4. [Configuration - TODO]()
5. Modules API:
   * [CMS](https://github.com/portalTS/portalTS/wiki/cmsAPI)
   * [Configurations](https://github.com/portalTS/portalTS/wiki/configurationsAPI)
   * [Logger](https://github.com/portalTS/portalTS/wiki/loggerAPI)
   * [Mailer](https://github.com/portalTS/portalTS/wiki/mailerAPI)
   * [Persistence](https://github.com/portalTS/portalTS/wiki/persistenceAPI)
   * [Users](https://github.com/portalTS/portalTS/wiki/usersAPI)
6. [Tutorials]()
   * [Create a new portalTS module - a todoApp](https://github.com/portalTS/portalTS/wiki/todoApp)
