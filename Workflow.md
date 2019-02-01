JayPack is built to work in the following process:

1. Design your templates/components in Sketch/Photoshop/Illustrator/etc
2. Build the front end components that make up your templates
3. Integrate the front end components with CraftCMS

## Development Phase One (optional*)

To get started, set up as a `static` project in the `/project.config` file even if we know it will evolve into a CraftCMS project down the line.

This is to allow you to focus solely on the Front End components of a project before any CMSing has started. Things change throughout a project, so it's easier to get the front end components nailed and signed off before any CMSing begins.

This first stage will be completed in Nunjucks files, which has markup almost identical to Twig. So these templates can be copied and pasted straight into our Craft markup down the line.

_* This is marked as optional because you can jump straight into CMSing your project and build the templates in the twig files without this first front end process._

## Development Phase Two

Update the `/project.config` to `craft`, run `npm build` to remove the static project directories and html files then finally install CraftCMS into the `/build` directory.

Once you have this up and running can start structuring your content in the CMS.

## Staging and Live servers

JayPack doesn't have a `local`, `staging` or `production` environment settings (Craft's `.env` file still does, though!). Both `npm start` and `npm run build` have no minification and they both generate sourcemaps for development. However, `npm run package` is your pre-push command that minifies everything and gets your code ready for a deployment to your production environment.