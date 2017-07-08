# Once you've cloned the project's repository, follow these steps:

* `cd web/themes`
* `mkdir custom`
* `git clone git@github.com:thinkshout/thinkbase.git project_name` (replacing the "project_name" with your own theme directory name).
* `rm -rf web/themes/custom/project_name/.git` (this removes the `.git` file, thus severing the remote GitHub connection from the thinkbase repo so it can be tied to the project's remote GitHub connection).
* Rename any instances of "thinkbase" with your project's theme name, files and content within files.
* Carefully inspect each file, remove any unnecessary files or code, and edit items like descriptions and such. 
  * For example: regions are specified in the `thinkbase.info.yml` file. These regions will likely be different from project to project.

# Set your custom theme as the default theme:

* `drush uli` to login to your Drupal project.
* Go to the `/admin/appearance` path.
* Find your theme and click on "Set as default".
* Make sure to commit any configuration changes that may have taken place after setting the theme as default.
  * Namely the `config/core.extension.yml` and `config/system.theme.yml` files. 