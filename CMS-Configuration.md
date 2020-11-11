If you combining JayPack with a CMS, there are some extra bits of config you need to setup

### SVG symbols dist
JayPack takes your SVGs from `./src/assets/svg` and creates an SVG Symbols file. This is configured to work with a static Nunjucks or JayCraft site out the box, so once you have set up your `distRoot` in the `./project-config` file, you will need to confirm that your SVG Symbols are being generated in a useful location.

By default they are generated as follows:
- CraftCMS -> `./build/templates/_includes/svg-symbols.twig`
- Nunjucks - > `./_src/html/_includes/svg-symbols.njk`

This file is then includes in the appropriate `_base` file. Confirm this is being output to fit your project structure in `./_gulp/path.config.js` on line ~64.