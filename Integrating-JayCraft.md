[JayCraft](https://github.com/JayBox325/JayCraft) is a CraftCMS boilerplate built with a lot of project config set up and common plugins already installed.

### Setup
If your project is a CraftCMS site, you will need to configure your Localhost URL in the `./project-config` file so Browsersync can continue to be helpful when things are updated.

To get started with JayCraft within JayPack, create an empty `./build` directory in the root of the project (if you are converting from a static project to a CMS, just empty the current `./build` directory) and setup JayPack with the Composer commend:

```
composer create-project JayBox325/JayCraft .
```

[Install Composer](https://getcomposer.org/download/), if you haven't got it already.



> **⚠ Note that setting up the CraftCMS project with Composer will fail if the `./build` directory is not empty.**