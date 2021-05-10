Under construction


If you need to reference a system variable that is more than one level under `system` in your profiles file, you can use the dot notation illustrated above with {{paths.theme_root}}. That reference corresponds to the `theme_root` variable shown below:

```
{
    "common" : {
	"system" : {
	    "paths": {
		"theme_root": "C:/Users/Plato/Documents/Courses/course_site_theme/"
	    }
        }
    }
}
```




