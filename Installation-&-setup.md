### Node Version Manager
To keep your projects self-contained, this project has an .nvmrc file in the root of the project. If you haven't used Node Version Manager before, install it here: https://github.com/nvm-sh/nvm. To use a configured Node version, run `nvm use` after downloading JayPack, but before installing your npm packages below.

### Installation
To install JayPack's dependencies, run `npm i` from your root directory. This will download and install everything it needs inside a `node_modules` directory.

### Setup
The first file to open once you have installed everything is `./project-config`. Here you decide if you want to use static HTML generated from Nunjucks files, or if you will be using a CMS.

> If you are not using JayCraft, you [have some extra steps to make](https://github.com/JayBox325/JayPack/wiki/Non-JayCraft-CMS-Configuration).

At the time of writing the `craft` option isn't necessarily tied to CraftCMS. But it's more of a 'CMS' option so your assets are compiled and saved in the appropriate destination.

The `domain` option is so browsersync can refresh your localhost URL when it detects changes.