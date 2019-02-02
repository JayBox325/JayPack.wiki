# Installation 

## Step 0.5: Prepare your work surface

Begin by removing any existing Gulp installs to save any clashes between previous versions of Gulp and Gulp 4. If you are already running Gulp 4, you can skip this step.
```
npm rm --global gulp
```

From here make sure you have the following installed.

* node
* npm
* yarn

All three can be installed via [Homebrew](https://brew.sh/). Then you're ready to globally install the Gulp 4 CLI tools.
```
npm install --global gulp-cli
```

## Step 1: Project setup

Get your local project setup with Yarn.
```
yarn init
```

Install just install all the required project dependencies. This might take a minute...
```
yarn
```

## Step 3: Project config

Before you do anything, you need to decide if you're starting with static HTML or jumping straight into Craft. The configuration for this is set in the `project.config.js` file.

### What's the difference?
If the project is set to `static` then Gulp will generate HTML files in the `/build` directory out of our  Nunjucks files, it will compile out the assets into `/build/assets/` but it will also run a local BrowserSync server for development.

However, If it's set to `craft`. We no longer use BrowserSync (TODO: Setup CraftCMS template change refresh), and our assets are now compiled into `/build/public/assets`.

### Static or Craft BrowserSync config

At the moment, BrowserSync isn't being used for CraftCMS projects, however, that will hopefully change soon. Setup the `port` variable and `siteUrl` variables in `project.config` for BrowserSync to know where you're working.

## Step 4: CraftCMS Config

### Fetch pre-defined plugins

If you are running a CraftCMS project, once you have Craft installed and initialised you need to copy the `composer.json` from wherever I have saved it (This bit is TODO).

### Update .env

Add the following line to your .env file for environment-based site urls.
```
# Site URL setting
SITE_URL="http://local.jaypack.com"
```