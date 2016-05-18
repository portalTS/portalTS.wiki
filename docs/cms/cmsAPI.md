<a name="module_cmsAPI"></a>

## cmsAPI
API for the CMS module. It defines functions for the web pages generation, integrated on the standard model of the web portal.


* [cmsAPI](#module_cmsAPI)
    * [~render(req, res, config)](#module_cmsAPI..render)
    * [~generatePageConfiguration](#module_cmsAPI..generatePageConfiguration) : <code>Object</code>

<a name="module_cmsAPI..render"></a>

### cmsAPI~render(req, res, config)
render - this method automatically generate a web page, using the header and the footer of the CMS, and putting the
chosen content as main content of the page.
The method can use both HTML and other templates.

The configuration must be expressed on the config parameters, that needs the following properties:

1. title, the title of the displayed page;
2. html, the html to display in the page;
3. path, a path to the desired template, relative to the cms/views folder;
4. obj, a javascript object that can be used by the desired template to display data

**Kind**: inner method of <code>[cmsAPI](#module_cmsAPI)</code>  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>express.Request</code> | standard express request object |
| res | <code>express.Response</code> | standard express response object |
| config | <code>generatePageConfiguration</code> | the configuration of the page to display |

<a name="module_cmsAPI..generatePageConfiguration"></a>

### cmsAPI~generatePageConfiguration : <code>Object</code>
Helper object cotaining information about the page to render

**Kind**: inner typedef of <code>[cmsAPI](#module_cmsAPI)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| html | <code>string</code> | the html of the page |
| title | <code>string</code> | the title of the displayed page |
| path | <code>string</code> | the path to the desired template, relative to the cms/views folder |
| obj | <code>any</code> | the object containing the information to generate the selected template |

