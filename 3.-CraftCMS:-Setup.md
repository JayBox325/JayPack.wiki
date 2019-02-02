## Step 1: Setup a local database & MAMP instance
Before you begin, setup a new MAMP host and MySQL database and make a note of the database name, user and password. You'll need these shortly.

## Step 2: Download CraftCMS
Download Craft via Composer from inside the `/build` directory.
```
composer create-project craftcms/craft /build
```

However, Craft downloads everything inside a nested `/craft` directory within our build directory, which isn't what we want so you need to do the following steps to move Craft back into the build directory.

1 Rename the `/craft` directory to `/_craft`
2 Move the contents of `/_craft` into the `/build` directory.

> **NOTE:** We had to rename the `/craft` folder above because one of the files we downloaded via Composer has the same name and they conflict.

## Step 3: Setup and configure CraftCMS
From inside the `/build` directory run the CraftCMS setup wizard.
```
./craft setup
```

Run through the database setup (this is where you'll need the database details). Following that, you'll be asked to install Craft.

Here you'll setup login details for the admin and the site URL (which should match your MAMP host).

Rename the `/web` directory to `/public` so all our assets are in the same place.

## Step 4: Update .env

If you setup Craft using `./craft setup`, then your `.env` file will be missing the environment-based Site Url variable. Add the following:
```
# Site URL setting
SITE_URL="http://local.jaypack.com"

## Step 5: Fetch Composer with JayCraft

TODO: It'd be nice to have a preset `composer.json` file with all the commonly used Plugins setup ready to go.