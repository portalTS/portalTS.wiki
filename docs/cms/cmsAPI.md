<a name="render"></a>

## render(config:generatePageConfiguration)
render - this method automatically generate a web page, using the header and the footer of the CMS, and putting the
chosen content as main content of the page.
The method can use both HTML and other templates.

The configuration must be expressed on the config parameters, that needs the following properties:
- title, the title of the displayed page;
- html, the html to display in the page;
- path, a path to the desired template, relative to the cms/views folder;
- obj, a javascript object that can be used by the desired template to display data

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| req:express.Request | <code>type</code> | standard express request object |
| res:express.Response | <code>type</code> | standard express response object |
| config:generatePageConfiguration | <code>type</code> | the configuration of the page to display |

