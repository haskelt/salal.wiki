For all but the simplest sites, you will probably want to have one or more external CSS style sheets. There are two ways you can use style sheets in Salal. The first is to load a style sheet via your `page` template; here's an example:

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

This approach works well for styles that will be used on most or all of the pages on your site. 