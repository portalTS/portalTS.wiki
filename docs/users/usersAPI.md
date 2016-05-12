<a name="module_usersAPI"></a>

## usersAPI

* [usersAPI](#module_usersAPI)
    * [~initConfig(callback:)](#module_usersAPI..initConfig)
    * [~isAuth(req, res, next)](#module_usersAPI..isAuth) ⇒ <code>void</code>
    * [~mustNotLogged(req:, res:, next)](#module_usersAPI..mustNotLogged) ⇒ <code>type</code>
    * [~isAdmin(req:, res:, next)](#module_usersAPI..isAdmin) ⇒ <code>type</code>
    * [~getUserLevels(callback:)](#module_usersAPI..getUserLevels)
    * [~getUserLevelStandard(callback:)](#module_usersAPI..getUserLevelStandard)
    * [~getUserLevelAdmin(callback:)](#module_usersAPI..getUserLevelAdmin)
    * [~setJWTSecret()](#module_usersAPI..setJWTSecret)

<a name="module_usersAPI..initConfig"></a>

### usersAPI~initConfig(callback:)
initConfig - init the users configuration if no data is already stored.
This method should be called in a "lazy" way, when the first configuration is requested

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback: | <code>type</code> | standard callback function, returning error (if any) and the new configuration object |

<a name="module_usersAPI..isAuth"></a>

### usersAPI~isAuth(req, res, next) ⇒ <code>void</code>
isAuth - middleware function that can be used on Express route. It verify that the request
comes from a registered user.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>express.Request</code> | standard express request |
| res | <code>express.Response</code> | standard express response |
| next | <code>type</code> | standard next function |

<a name="module_usersAPI..mustNotLogged"></a>

### usersAPI~mustNotLogged(req:, res:, next) ⇒ <code>type</code>
mustNotLogged - middleware function that can be used on Express route. It verify that the request
comes from a unregistered user.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>type</code> - void  

| Param | Type | Description |
| --- | --- | --- |
| req: | <code>type</code> | express.Request  standard express request |
| res: | <code>type</code> | express.Response standard express response |
| next | <code>type</code> | standard next function |

<a name="module_usersAPI..isAdmin"></a>

### usersAPI~isAdmin(req:, res:, next) ⇒ <code>type</code>
isAdmin - middleware function that can be used on Express route. It verify that the request
comes from a registered user that is also an Administrator.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>type</code> - void  

| Param | Type | Description |
| --- | --- | --- |
| req: | <code>type</code> | express.Request  standard express request |
| res: | <code>type</code> | express.Response standard express response |
| next | <code>type</code> | standard next function |

<a name="module_usersAPI..getUserLevels"></a>

### usersAPI~getUserLevels(callback:)
getUserLevels - this method returns the user levels available

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback: | <code>type</code> | standard callback function, returns error (if any) and an array of userLevel |

<a name="module_usersAPI..getUserLevelStandard"></a>

### usersAPI~getUserLevelStandard(callback:)
getUserLevelStandard - obtain the standard user level

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback: | <code>type</code> | standard callback function, returns error (if any) and the standard userLevel |

<a name="module_usersAPI..getUserLevelAdmin"></a>

### usersAPI~getUserLevelAdmin(callback:)
getUserLevelAdmin - obtain the administration user level

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback: | <code>type</code> | standard callback function, returns error (if any) and the standard userLevel |

<a name="module_usersAPI..setJWTSecret"></a>

### usersAPI~setJWTSecret()
Set a new value for the JWT secret token

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
