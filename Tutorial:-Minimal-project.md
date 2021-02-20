This tutorial covers the critical files that are necessary in order for Salal to actually build a site, using one of the `minimal-project` demo provided on Github to illustrate. After completing this tutorial, you will have a basic understanding of how Salal works. You can then use the reference guide to learn more about individual features.

# Getting the demo

1. Go to [https://github.com/haskelt/salal](https://github.com/haskelt/salal). 
2. Click on the 'Code' button, and choose 'Download ZIP.'
3. Extract the zip archive.
4. Navigate to the directory `demos/minimal-project`.

# Exploring the project structure

Every Salal project requires four directories:

**config** - This contains files controlling how the site is built. At a minimum, it must contain a `profiles.json` file defining at least one build profile (more on that below).

**design** - This contains files controlling the look, feel, and behavior of the site as a whole. At a minimum, it must contain a `templates` subdirectory that must hold at least one template. However, even in a very basic site, it will probably also contain another subdirectory `resources` that will hold CSS files, JS files, icons, etc.

**content** - This contains XML source files, one for each page on your site. Each source file must invoke one or more templates, and also provide the necessary parameters for those templates. The parameters are how you specify the unique content of that particular page (text, images, and so on).

**build** - When Salal builds a site, this is where it puts the resulting files. Separate subdirectories are created for each build profile. For example, a profile called 'test' will be built in `build/test', while a profile called 'production' will be built in `build/production'.

# Using build profiles

The original use case for multiple build profiles was to allow building separate versions of a site for local testing and deployment to a server. In that case, the issue was that paths to resource files like CSS and JS needed to be different in each version. In a nutshell, build profiles specify values for one or more variables. Salal then uses that values to either alter how Salal itself operates (system variables), or substitutes the values into some of your site files (project variables). 

```json
{
    "test": {
	"project": {
	    "SITE_TITLE": "PNW Birds"
	}
    }
}
```