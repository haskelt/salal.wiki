You can run Salal from the command line like this:

```
python -m salal <action> <build_profile>
```

The `<build_profile>` argument is optional; if omitted, the default build profile is used (i.e, the profile that appears first in your `project_config.json` file.

Here are a few examples:

```
python -m salal build test
python -m salal deploy production
python -m salal clean

```

Note that Salal has one built-in action, which is `build`. You can configure additional custom actions as desired for your workflow. For example, you might want a `deploy` action to push the site to a server, or a `clean` action to delete all the files created by `build` and get the project back to its initial state. Details on how to configure custom actions can be found on the [[Custom actions]] page.
