For non-HTML content that is used by multiple pages, the best approach is to put it in the [[Resources]] directory. For content specific to a particular page, you may prefer to have it in the same directory as the page itself. For example, you might want to end up with something like this:

```
site_root
|____my_page
     |____index.html
     |____image1.png
     |____image2.png
     |____report.pdf
```

To reduce the chance that you accidentally put files up on your live site that you didn't intend to be there, Salal takes a "whitelist" approach to what file types to copy from the content directory to the build directory. The whitelist is provided as a system variable called `content_file_types`. 

```
"common" : {
    "system" : {
        "content_file_types": [ "xml", "png", "jpg", "svg", "docx", "pdf", "sav" ]
    }
}
```
