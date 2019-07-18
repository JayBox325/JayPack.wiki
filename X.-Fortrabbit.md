This is a little guide on Fortrabbit and deploying up to a server.

## Account

1. Setup Fortrabbit account for client
2. Setup Company in Fortrabbit with billing information
3. Invite developer to client account

## App Setup

1. Create a new app on the client account (using free to being with)
2. Update the 'root path' config to `htdocs/public` to match with JayCraft or leave root Craft directory as `htdocs/web` as this is how Craft is set up out the box
3. Add `DEFAULT_SITE_URL` to the Fortrabbit environment config to match local dev setup
4. Add `DB_TABLE_PREFIX` to the Fortrabbit environment config to match local dev setup

## Upload Code

1. Setup a new git repo within the local project's `/build` directory with `git init`
2. Add Fortrabbit project production remote to the `/build` repo using `git add remote production --project git label--`
3. Push build directory contents to production remote, this will then install Craft and required components with composer

## Database

1. Log into the app DB server via SequelPro using the config on the app dashboard
2. Download a dump of the latest local dev project's database
3. Push local database dump to Fortrabbit app

## Live

1. Update domain on Fortrabbit
2. Update DNS details on domain registrar

Check the site at your app url.
