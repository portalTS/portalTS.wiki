<a name="module_configurationsAPI"></a>

## configurationsAPI
API for the configurations module.
The Configurations Module allows to save and retrieve configurations stored in the database.


* [configurationsAPI](#module_configurationsAPI)
    * [~getConfiguration(name, callback)](#module_configurationsAPI..getConfiguration)
    * [~saveConfigruation(name, config, callback)](#module_configurationsAPI..saveConfigruation)
    * [~removeConfiguration(name, callback)](#module_configurationsAPI..removeConfiguration)
    * [~configurationCallback](#module_configurationsAPI..configurationCallback) : <code>function</code>
    * [~errorCallback](#module_configurationsAPI..errorCallback) : <code>function</code>

<a name="module_configurationsAPI..getConfiguration"></a>

### configurationsAPI~getConfiguration(name, callback)
getConfiguration - returns a configuration object with the selected name

**Kind**: inner method of <code>[configurationsAPI](#module_configurationsAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the configuration object |
| callback | <code>configurationCallback</code> | standard callback function with error (if any) and the configuration object |

<a name="module_configurationsAPI..saveConfigruation"></a>

### configurationsAPI~saveConfigruation(name, config, callback)
saveConfigruation - save or update a configuration object with the selected name

**Kind**: inner method of <code>[configurationsAPI](#module_configurationsAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the configuration object |
| config | <code>any</code> | the configuration object |
| callback | <code>errorCallback</code> | standard callback function with error (if any) |

<a name="module_configurationsAPI..removeConfiguration"></a>

### configurationsAPI~removeConfiguration(name, callback)
removeConfiguration - removes (if exsists) the configuration object with the selected name

**Kind**: inner method of <code>[configurationsAPI](#module_configurationsAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the configuration object |
| callback | <code>errorCallback</code> | standard callback function with error (if any) |

<a name="module_configurationsAPI..configurationCallback"></a>

### configurationsAPI~configurationCallback : <code>function</code>
Callback returning an error and the configuration object

**Kind**: inner typedef of <code>[configurationsAPI](#module_configurationsAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |
| config | <code>any</code> | the configuration object |

<a name="module_configurationsAPI..errorCallback"></a>

### configurationsAPI~errorCallback : <code>function</code>
Callback returning an error if any

**Kind**: inner typedef of <code>[configurationsAPI](#module_configurationsAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |

