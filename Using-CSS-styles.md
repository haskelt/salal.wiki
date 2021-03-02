For all but the simplest sites, you will probably want to have one or more external CSS style sheets. To make your style sheets available to your web pages, you should put them in the `design/resources` directory (see [[Resources]] for more details about this directory). For example, suppose you had a style sheet `design/resources/css/style.css`. You could then load that style sheet via a page template, like this:

```
<!doctype html>
<html lang=en>

  <head>
    <meta charset=utf-8>
    <title>{{this.title}}</title>
    <link rel="stylesheet" href="/css/style.css" type="text/css" />
  </head>
  
  <body>
      {{ this.content }}
  </body>

</html>
```

If you need to customize your styles on a per-page basis, one approach is to use an attribute on the page element to indicate what style sheet to use for that page. For example, you could have this in your source file:

```
<page style="blogpost">
```

Then in your template you could do this:

```
<!doctype html>
<html lang=en>

  <head>
    <meta charset=utf-8>
    <title>{{this.title}}</title>
    <link rel="stylesheet" href="/css/{{this.style}}.css" type="text/css" />
  </head>
  
  <body>
      {{ this.content }}
  </body>

</html>
```

In some cases, you may have styling that is associated with a particular bit of functionality, like navigation menus or expandable accordions. In that case, you may want to bundle together the corresponding templates, CSS, and (perhaps) JavaScript, and keep them separate from the code for the rest of the site. [[Modules]] provide a way to do this, and give you an additional option for how to link a stylesheet to a page. 