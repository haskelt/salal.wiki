For non-HTML content that is used by multiple pages, the best approach is to put it in the [[Resources]] directory. For content specific to a particular page, you may prefer to have it in the same directory as the page itself. By default, Salal will copy any files it finds in a content directory over to the corresponding build directory. For example, suppose you had a content directory `my_page` that looked like this:

```
content
|____my_page
     |____index.xml
     |____image.png
     |____config.json
     |____report.pdf
```

then if you did a build using a profile `test`, you would get the following in your build directory

```
build
|____test
     |____my_page
          |____index.html
          |____image.png
          |____config.json
          |____report.pdf
```

If you want more control over what does and doesn't get copied over, Salal provides two system variables for that purpose, `content_whitelist` and `content_blacklist`. If you use either of them, you should provide an array of regular expressions to source file paths against. For example, let's suppose you defined a blacklist like this:

```
"content_blacklist": [ "\\.pdf$", "\\.json" ]
```

That would prevent PDF and JSON files from getting copied to the build directory, but would allow the PNG to get copied. For the whitelist approach, imagine you did this:

```
"content_whitelist": [ "\\.xml", "\\.pdf$", "\\.json" ]
```

This would build HTML files from XML source files, and also copy PDF and JSON files to the build directory. The PNG would not get copied. Note that XML source files are not treated specially here; if you want to build HTML files from them, you need to include them in the whitelist.