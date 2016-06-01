# Personalize the look and feel (a.k.a. the theme) of PortalTS
This tutorial describes how to completely modify the theme of portalTS, starting from a free Bootstrap template.

## Requirements
You need to have a working portalTS instance. You can follow the installation guide [here](Installation-Guide.md).

## Introduction
As you know, portalTS comes with a basic Bootstrap template for the different web portal pages. For sure, you want to personalize this theme, in order to meet your (or your boss :-P) requirements.
The personalization process is extremely easy, and can be performed using only the Administration UI, interacting with the CMS and Repository modules.

Just to clarify:
* The Repository module allows you to save small files (<5MB) in the database, in order to distribute them across different front-end nodes of your portalTS installation. This module is perfect to serve static resources, like images, css or javascript files. Since files are saved in the database, it is very easy to updated them or add new files without performing any deploy.
* The CMS module allows you to manage the different pages and menus, but also allows you to completely modify the templates of web pages. You can modify header, menu and footer templates, but also the login, signup, forgot password and change password pages.

In this tutorial you will use these two modules to drastically change the web portal templates. As basic template, we will use the [this](http://html5layouts.com/ravalic/) Bootstrap theme, that is free and also very nice :).

## Basic page template
In portalTS, each portal page is formed by 4 parts:

| |
|:-------:|
|  Header |
|   Menu  |
| Content |
|  Footer |


The **Header** section must contain the `html`, `head` and `body` tags, including the all necessary `css` files.
The **Menu** section must contain the menu of the page (usually the `nav` tag).
The **Content** section will be added automatically by portalTS, based on the viewed page (can be a CMS page or a template).
Finally, the **Footer** section must contain the page footer, include the `javascript` resources and the closing tags for `body` and `html`.

## Studying the original template
Let's now download the bootstrap template from [here](http://html5layouts.com/ravalic/). As usual, there are a bunch of folders, for css, javascript and image files. For the moment, just open the `index.html` file.
Inside the `index.html` file, you can easily find the `header` tag, containing the header section, with the logo and the menu. You can think the `header` section as the **Menu** section of a portalTS page. Everything before the `header` tag is the **Header** section of a portalTS page.
Finally, you can search in `index.html` for a `div` with the class `footer` (spoiler: is at the end of the page!:)). From here to the end of the page, there is the equivalent of the **Footer** section of a portalTS page.


## Uploading the new theme resources
The next phase is to upload on our portalTS installation the necessary resources to reproduce the theme in the portal. We will use the Repository module to perform this task.
Open the Administration interface of portalTS and select the Repository tab. Using the `+` button, create a new folder. In the file list, you can see a new folder, named "New Folder". Point the mouse over the folder name, and just click over the text in order to modify the folder name. Type 'theme' and then press enter (or click the 'Save' button). The folder will be renamed. We will use this folder to store  static resources of the theme. Click on the table row to open the folder.
In this new folder, create new four subfolders, and rename them respectively 'css', 'fonts', 'images' and 'js', in order to have the same directory structure as in the downloaded theme.
For each created folder, you have to upload the content of the respectively folder of the downloaded theme. Open the 'css' folder on the Repository interface, select the content of the 'css' folder of the downloaded theme, and drag and drop them in the Repository interface, as in the Google Drive interface. The files will be uploaded in the server. Repeat this procedure for the other folders.

Finally, upload also the 'style.css' file in the 'theme' folder (not in a subfolder!), in order to have the complete structure of the theme folder.

You can notice that, for each uploaded file, you have two buttons. With the second button (the trash button) you can delete the uploaded resource. The first button allows you to copy in your clipboard the generated url of the file. Click the link button for the 'style.css' file, open a new tab, write the base portalTS url (http://localhost:8080) and then past the url of the file. The complete url will be http://localhost:8080/repository/files/theme/style.css. You can notice that, starting from the 'files' folder, the url respects the folder structure that we have defined in the Repository module. In the same way, if you write http://localhost:8080/repository/files/theme/images/bg.png on your browser you can reach the background image used in the theme. Pay attention on these urls, because we need them in the next phase, when we will modify the templates.

## Modify the templates
Open the Administration UI of portalTS in a new tab, in order to have two different pages opened on the Administration UI. In the new one, click on the CMS tab, and then select the Templates sub-tab.

### Editing the Header template
Click on the 'edit' button of the **Header** template. You will see a code like the following:

```html
<% include ../../theme/views/header %>
```

just delete it.
Copy the first part of the `index.html` file, until the `header` tag. The new code will look like this:

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>Ravalic - Free HTML5 Template</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

	<link href="css/bootstrap.min.css" rel="stylesheet">
	<link rel="stylesheet" href="style.css" type="text/css">
	<link href="css/lightbox.css" rel="stylesheet">
	<link href='http://fonts.googleapis.com/css?family=Poppins:400,600,700,500,300' rel='stylesheet' type='text/css'>
	<link href='http://fonts.googleapis.com/css?family=Roboto:400,900italic,900,700italic,700,400italic,500,500italic,300,100italic,100,300italic' rel='stylesheet' type='text/css'>

    <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
    <!--[if lt IE 9]>
      <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
      <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
    <![endif]-->


</head>
<body>
```

The first think to do it to modify the `title` tag. Now you have the static text 'Ravalic - Free HTML5 Template', but we want a dynamic title, based (for example) on the title of the CMS page. Here is the new `title` tag:

```html
<title><%= title %></title>
```

Now we are using the `ejs` template system (if you don't know it, [here](http://ejs.co/) is the extremely easy documentation of this template engine). In this case, we just print the value of a variable, called `title`, inside the html `title` tag. portalTS automatically fill the `title` variable with the correct value for the viewed page.

Let's look at the `link` tags. We have three references at three css files. Of course the urls are now wrong, and we need to update them in order to use the new uploaded resources in the Repository module. We can simply put `/repository/files/theme/` in front of the urls. Thus, `css/bootstrap.min.css`, will became `/repository/files/theme/css/bootstrap.min.css`.

Now, save the template, and open in a new tab the home page of your portal. You can see that, for the moment, it looks like as before but, if you open the source code of the page, you can see the header template on top of it.

### Editing the footer template
Let's now modify the footer template. Open it and, as before, remove all the content. Open the `index.html` file, and copy to the template the last part of the page, including the 'footer' `div`.  Remember to update the local file references in order to be prefixed with `/repository/files/theme/`. The final footer template should look like this:

```html
<div class="container-fluid footer">
    <div class="row">
        <div class="col-md-12">
            <p>Copyright &copy; Ravalic 2015 By <a href="http://www.html5layouts.com">HTML5 Layouts</a> | <a href="http://vectortoons.com/">Get Vector Graphics</a></p>
        </div>
    </div>
</div>

<!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
<!-- Include all compiled plugins (below), or include individual files as needed -->
<script src="/repository/files/theme/js/bootstrap.min.js"></script>
<script type="text/javascript" src="/repository/files/theme/js/jquery.countTo.js"></script>
<script type="text/javascript" src="/repository/files/theme/js/jquery.waypoints.min.js"></script>
<script src="https://maps.googleapis.com/maps/api/js"></script>
<script src="/repository/files/theme/js/lightbox.min.js"></script>
<script>
  function initialize() {
    var mapCanvas = document.getElementById('map-canvas');
    var mapOptions = {
      center: new google.maps.LatLng(26.802100, 75.822739),
      zoom: 8,
      mapTypeId: google.maps.MapTypeId.ROADMAP
    }
    var map = new google.maps.Map(mapCanvas, mapOptions)
  }
  google.maps.event.addDomListener(window, 'load', initialize);
</script>
<script>
$(document).ready(function () {
    $(document).on("scroll", onScroll);

    $('a[href^="#"]').on('click', function (e) {
        e.preventDefault();
        $(document).off("scroll");

        $('a').each(function () {
            $(this).removeClass('active');
        })
        $(this).addClass('active');

        var target = this.hash;
        $target = $(target);
        $('html, body').stop().animate({
            'scrollTop': $target.offset().top
        }, 500, 'swing', function () {
            window.location.hash = target;
            $(document).on("scroll", onScroll);
        });
    });
});

function onScroll(event){
    var scrollPosition = $(document).scrollTop();
    $('nav a').each(function () {
        var currentLink = $(this);
        var refElement = $(currentLink.attr("href"));
        if (refElement.position().top <= scrollPosition && refElement.position().top + refElement.height() > scrollPosition) {
            $('nav ul li a').removeClass("active");
            currentLink.addClass("active");
        }
        else{
            currentLink.removeClass("active");
        }
    });
}
</script>
<script type="text/javascript">
jQuery(function ($) {
  // custom formatting example
  $('.timer').data('countToOptions', {
    formatter: function (value, options) {
      return value.toFixed(options.decimals).replace(/\B(?=(?:\d{3})+(?!\d))/g, ',');
    }
  });

  // start all the timers
  $('#starts').waypoint(function() {
$('.timer').each(count);
});

  function count(options) {
    var $this = $(this);
    options = $.extend({}, options || {}, $this.data('countToOptions') || {});
    $this.countTo(options);
  }
});
</script>
</body>
</html>

```


Now, if you refresh the home page of portalTS, you can see a new footer at the end of it. Of course, you can modify it as you prefer, and also perform some clean up of the code, removing the Google Maps part of the script.

### Editing the menu template
Ok, now we can move on the most difficult part of the template: the menu.
Open the menu template in order to see the original template code. Take some moments to study it, because it contains some more `ejs` templates stuff, in order to dynamically generate the menu. Here is the code:

```html
<nav class="navbar navbar-default navbar-fixed-top">
    <div class="container">
<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
    <span class="glyphicon glyphicon-menu-hamburger" aria-hidden="true"></span>
</button>

<div class="navbar-header">
    <a class="navbar-brand" href="#">
        <img alt="Brand" src="/theme/imgs/logo.png" style="height:40px; margin-top: -10px;">
    </a>
</div>
<div class="navbar-collapse collapse">
    <ul class="nav navbar-nav navbar-right">
        <% for (var i = 0; i<menus.length; i++) {%>
            <li>
                <a class="mdl-navigation__link" href="<%=menus[i].url%>">
                    <%= menus[i].title %>
                </a>
            </li>
            <% } %>
    </ul>
</div>
</div>
</nav>
<main class="mdl-layout__content" >
    <div class="page-content" style="margin-top:70px">
```

The most important part of the code is the `ul` tag, with a for-loop inside. The loop iterates on the `menus` arrays, containing the different menu elements. Each element has two properties, `title` and `url`, necessary to display the correct menu item name and url. As for the `title` variable, the `menus` arrays is populated by portalTS based on the user performing the request, in order to retrieve only the correct menu items. You can modify the template as you prefer, but you must always display the all menu items.

In this case, we need to modify the template in order to include the `header` tag of the `index.html` file. Remember to modify the html in order to include a loop over menu items, and display them correctly. Here is the new template:

```html
<header class="header">
	<div class="container">
		<div class="row">
			<div class="col-md-4 ">
				<div class="navbar-header">
					    <button type="button" class="navbar-toggle menu-button" data-toggle="collapse" data-target="#myNavbar">
					        <span class="glyphicon glyphicon-align-justify"></span>
					    </button>
      					<a class="navbar-brand logo" href="#">Ravalic</a>
    			</div>
			</div>
			<div class="col-md-8">
				<nav class="collapse navbar-collapse" id="myNavbar" role="navigation">
					<ul class="nav navbar-nav navbar-right menu">
                        <% for (var i = 0; i<menus.length; i++) {%>
                            <li><a href="<%= menus[i].url %>"><%= menus[i].title %></a></li>
                        <% } %>
					</ul>
				</nav>
			</div>
		</div>
	</div>
</header>
```

Refresh the home page of your portal. You can see now the new menu header on the page!


## Conclusion
With this tutorial you learnt how to modify the look and feel of the portal, starting from a free Bootstrap theme. As homework, you can play modifying the login template, paying attention to `ejs` parts of the template.


## Deep learning
### Q: Why did you remove the original code of the **Header** and **Footer**?
**A**: The original templates simply include the *header* and *footer* templates defined in the Theme module. The Theme module defines the templates for the Administration UI and for the Web Pages. For the latter, only very simple Bootstrap templates are used. It is easier to override them, using new **Header** and **Footer** templates that include asset files from the Repository module.
Using the Repository module allows also you to perform more simple updates of the entire portalTS version, since the number of files modified is kept as low as possible.
