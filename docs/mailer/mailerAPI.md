<a name="module_mailerAPI"></a>

## mailerAPI
API for the mailer module.


* [mailerAPI](#module_mailerAPI)
    * [~sendMail(options, callback)](#module_mailerAPI..sendMail)
    * [~mailCallback](#module_mailerAPI..mailCallback) : <code>function</code>

<a name="module_mailerAPI..sendMail"></a>

### mailerAPI~sendMail(options, callback)
sendMail - send a new email using the defined transport layer with the options
specified in the options argument.

**Kind**: inner method of <code>[mailerAPI](#module_mailerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>mailOptions</code> | The options, containing sender, receivers, messages |
| callback | <code>mailCallback</code> | Standard callback function. err is null if everythink is ok |

<a name="module_mailerAPI..mailCallback"></a>

### mailerAPI~mailCallback : <code>function</code>
Callback returning an error and the info after an email is sent

**Kind**: inner typedef of <code>[mailerAPI](#module_mailerAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>any</code> | the error, if any |
| info | <code>any</code> | the info |

