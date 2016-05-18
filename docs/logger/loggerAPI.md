<a name="module_loggerAPI"></a>

## loggerAPI
API for the logger.
Helper functions to perform logging.


* [loggerAPI](#module_loggerAPI)
    * [~debug(str, [meta])](#module_loggerAPI..debug) ⇒ <code>void</code>
    * [~info(str, [meta])](#module_loggerAPI..info) ⇒ <code>void</code>
    * [~warn(str, [meta])](#module_loggerAPI..warn) ⇒ <code>void</code>
    * [~error(str, [meta])](#module_loggerAPI..error) ⇒ <code>void</code>
    * [~log(level, str)](#module_loggerAPI..log) ⇒ <code>void</code>

<a name="module_loggerAPI..debug"></a>

### loggerAPI~debug(str, [meta]) ⇒ <code>void</code>
debug - put a debug log

**Kind**: inner method of <code>[loggerAPI](#module_loggerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>any</code> | the object to print |
| [meta] | <code>any</code> | metadata to add (optional) |

<a name="module_loggerAPI..info"></a>

### loggerAPI~info(str, [meta]) ⇒ <code>void</code>
info - put an info log

**Kind**: inner method of <code>[loggerAPI](#module_loggerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>any</code> | the object to print |
| [meta] | <code>any</code> | metadata to add (optional) |

<a name="module_loggerAPI..warn"></a>

### loggerAPI~warn(str, [meta]) ⇒ <code>void</code>
warn - put a warn log

**Kind**: inner method of <code>[loggerAPI](#module_loggerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>any</code> | the object to print |
| [meta] | <code>any</code> | metadata to add (optional) |

<a name="module_loggerAPI..error"></a>

### loggerAPI~error(str, [meta]) ⇒ <code>void</code>
error - put an error log

**Kind**: inner method of <code>[loggerAPI](#module_loggerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>any</code> | the object to print |
| [meta] | <code>any</code> | metadata to add (optional) |

<a name="module_loggerAPI..log"></a>

### loggerAPI~log(level, str) ⇒ <code>void</code>
log - put a generic log with the specified level

**Kind**: inner method of <code>[loggerAPI](#module_loggerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| level | <code>string</code> | the level of the log |
| str | <code>any</code> | the object to print |

