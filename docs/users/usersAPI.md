<a name="module_usersAPI"></a>

## usersAPI
API for the users module.


* [usersAPI](#module_usersAPI)
    * [~isAuth(req, res, next)](#module_usersAPI..isAuth) ⇒ <code>void</code>
    * [~isAdminSync(role)](#module_usersAPI..isAdminSync) ⇒ <code>boolean</code>
    * [~mustNotLogged(req, res, next)](#module_usersAPI..mustNotLogged) ⇒ <code>void</code>
    * [~isAdmin(req, res, next)](#module_usersAPI..isAdmin) ⇒ <code>void</code>
    * [~getUserLevels(callback)](#module_usersAPI..getUserLevels)
    * [~getUserLevelStandard(callback)](#module_usersAPI..getUserLevelStandard)
    * [~getUserLevelAdmin(callback)](#module_usersAPI..getUserLevelAdmin)
    * [~getLoginFailureRedirect()](#module_usersAPI..getLoginFailureRedirect) ⇒ <code>string</code>
    * [~setLoginFailureRedirect(path)](#module_usersAPI..setLoginFailureRedirect) ⇒ <code>void</code>
    * [~getLoginSuccessRedirect()](#module_usersAPI..getLoginSuccessRedirect) ⇒ <code>string</code>
    * [~setLoginSuccessRedirect(path)](#module_usersAPI..setLoginSuccessRedirect) ⇒ <code>void</code>
    * [~getSignupFailureRedirect()](#module_usersAPI..getSignupFailureRedirect) ⇒ <code>string</code>
    * [~setSignupFailureRedirect(path)](#module_usersAPI..setSignupFailureRedirect) ⇒ <code>void</code>
    * [~getSignupSuccessRedirect()](#module_usersAPI..getSignupSuccessRedirect) ⇒ <code>string</code>
    * [~setSignupSuccessRedirect(path)](#module_usersAPI..setSignupSuccessRedirect) ⇒ <code>void</code>
    * [~getForgotPasswordRedirect()](#module_usersAPI..getForgotPasswordRedirect) ⇒ <code>string</code>
    * [~setForgotPasswordRedirect(path)](#module_usersAPI..setForgotPasswordRedirect) ⇒ <code>void</code>
    * [~getChangePasswordRedirect()](#module_usersAPI..getChangePasswordRedirect) ⇒ <code>string</code>
    * [~setChangePasswordRedirect(path)](#module_usersAPI..setChangePasswordRedirect) ⇒ <code>void</code>
    * [~getJWTSecret()](#module_usersAPI..getJWTSecret) ⇒ <code>string</code>
    * [~setJWTSecret(secret)](#module_usersAPI..setJWTSecret) ⇒ <code>void</code>
    * [~getUserModel()](#module_usersAPI..getUserModel) ⇒
    * [~getUserLib()](#module_usersAPI..getUserLib) ⇒
    * [~getGroupLib()](#module_usersAPI..getGroupLib) ⇒
    * [~userLevel](#module_usersAPI..userLevel) : <code>Object</code>
    * [~userLevelsCallback](#module_usersAPI..userLevelsCallback) : <code>function</code>
    * [~userLevelCallback](#module_usersAPI..userLevelCallback) : <code>function</code>

<a name="module_usersAPI..isAuth"></a>

### usersAPI~isAuth(req, res, next) ⇒ <code>void</code>
isAuth - middleware function that can be used on Express route. It verifies that the request
comes from a registered user.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>express.Request</code> | standard express request |
| res | <code>express.Response</code> | standard express response |
| next | <code>function</code> | standard next function |

<a name="module_usersAPI..isAdminSync"></a>

### usersAPI~isAdminSync(role) ⇒ <code>boolean</code>
isAdminSync - function to check if the role value is an admin or not.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>boolean</code> - true if the user is an admin, false otherwise  

| Param | Type | Description |
| --- | --- | --- |
| role | <code>number</code> | the role level |

<a name="module_usersAPI..mustNotLogged"></a>

### usersAPI~mustNotLogged(req, res, next) ⇒ <code>void</code>
mustNotLogged - middleware function that can be used on Express route. It verify that the request
comes from a unregistered user.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>express.Request</code> | standard express request |
| res | <code>express.Response</code> | standard express response |
| next | <code>function</code> | standard next function |

<a name="module_usersAPI..isAdmin"></a>

### usersAPI~isAdmin(req, res, next) ⇒ <code>void</code>
isAdmin - middleware function that can be used on Express route. It verify that the request
comes from a registered user that is also an Administrator.

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>express.Request</code> | standard express request |
| res | <code>express.Response</code> | standard express response |
| next | <code>function</code> | standard next function |

<a name="module_usersAPI..getUserLevels"></a>

### usersAPI~getUserLevels(callback)
getUserLevels - this method returns the user levels available

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>levelsCallback</code> | standard callback function, returns error (if any) and an array of userLevel |

<a name="module_usersAPI..getUserLevelStandard"></a>

### usersAPI~getUserLevelStandard(callback)
getUserLevelStandard - obtain the standard user level

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>userLevelCallback</code> | standard callback function, returns error (if any) and the standard userLevel |

<a name="module_usersAPI..getUserLevelAdmin"></a>

### usersAPI~getUserLevelAdmin(callback)
getUserLevelAdmin - obtain the administration user level

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>userLevelCallback</code> | standard callback function, returns error (if any) and the standard userLevel |

<a name="module_usersAPI..getLoginFailureRedirect"></a>

### usersAPI~getLoginFailureRedirect() ⇒ <code>string</code>
getLoginFailureRedirect - get the login failure redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the path  
<a name="module_usersAPI..setLoginFailureRedirect"></a>

### usersAPI~setLoginFailureRedirect(path) ⇒ <code>void</code>
setLoginFailureRedirect - set the login failure redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | the new path |

<a name="module_usersAPI..getLoginSuccessRedirect"></a>

### usersAPI~getLoginSuccessRedirect() ⇒ <code>string</code>
getLoginSuccessRedirect - get the login success redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the path  
<a name="module_usersAPI..setLoginSuccessRedirect"></a>

### usersAPI~setLoginSuccessRedirect(path) ⇒ <code>void</code>
setLoginSuccessRedirect - set the login suceess redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | the new path |

<a name="module_usersAPI..getSignupFailureRedirect"></a>

### usersAPI~getSignupFailureRedirect() ⇒ <code>string</code>
getSignupFailureRedirect - get the signup failure redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the path  
<a name="module_usersAPI..setSignupFailureRedirect"></a>

### usersAPI~setSignupFailureRedirect(path) ⇒ <code>void</code>
setSignupFailureRedirect - set the signup failure redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | the new path |

<a name="module_usersAPI..getSignupSuccessRedirect"></a>

### usersAPI~getSignupSuccessRedirect() ⇒ <code>string</code>
getSignupSucessRedirect - get the signup success redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the path  
<a name="module_usersAPI..setSignupSuccessRedirect"></a>

### usersAPI~setSignupSuccessRedirect(path) ⇒ <code>void</code>
setSignupSuccessRedirect - set the signup success redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | the new path |

<a name="module_usersAPI..getForgotPasswordRedirect"></a>

### usersAPI~getForgotPasswordRedirect() ⇒ <code>string</code>
getForgotPasswordRedirect - get the forgot password redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the path  
<a name="module_usersAPI..setForgotPasswordRedirect"></a>

### usersAPI~setForgotPasswordRedirect(path) ⇒ <code>void</code>
setForgotPasswordRedirect - set the forgot password redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | the new path |

<a name="module_usersAPI..getChangePasswordRedirect"></a>

### usersAPI~getChangePasswordRedirect() ⇒ <code>string</code>
getChangePasswordRedirect - get the change password redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the path  
<a name="module_usersAPI..setChangePasswordRedirect"></a>

### usersAPI~setChangePasswordRedirect(path) ⇒ <code>void</code>
setChangePasswordRedirect - set the change password redirect path

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | the new path |

<a name="module_usersAPI..getJWTSecret"></a>

### usersAPI~getJWTSecret() ⇒ <code>string</code>
getJWTSecret - get the JWT (JSON Web Token) secret

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: <code>string</code> - the JWT secret  
<a name="module_usersAPI..setJWTSecret"></a>

### usersAPI~setJWTSecret(secret) ⇒ <code>void</code>
setJWTSecret - Set a new value for the JWT secret token

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| secret | <code>string</code> | the JWT secret |

<a name="module_usersAPI..getUserModel"></a>

### usersAPI~getUserModel() ⇒
getUserModel - returns the user model

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: the user model interface  
<a name="module_usersAPI..getUserLib"></a>

### usersAPI~getUserLib() ⇒
getUserLib - returns the user library

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: the user library  
<a name="module_usersAPI..getGroupLib"></a>

### usersAPI~getGroupLib() ⇒
getGroupLib - returns the group library

**Kind**: inner method of <code>[usersAPI](#module_usersAPI)</code>  
**Returns**: the group library  
<a name="module_usersAPI..userLevel"></a>

### usersAPI~userLevel : <code>Object</code>
Helper object containing information about an user level.

**Kind**: inner typedef of <code>[usersAPI](#module_usersAPI)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the level |
| val | <code>number</code> | the value of the level |

<a name="module_usersAPI..userLevelsCallback"></a>

### usersAPI~userLevelsCallback : <code>function</code>
**Kind**: inner typedef of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type |
| --- | --- |
| err | <code>any</code> | 
| levels | <code>Array.&lt;userLevel&gt;</code> | 

<a name="module_usersAPI..userLevelCallback"></a>

### usersAPI~userLevelCallback : <code>function</code>
**Kind**: inner typedef of <code>[usersAPI](#module_usersAPI)</code>  

| Param | Type |
| --- | --- |
| err | <code>any</code> | 
| levels | <code>userLevel</code> | 

