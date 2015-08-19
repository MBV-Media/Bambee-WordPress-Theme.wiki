The sub-direcotries inside the `css` directory has a very modular approach, seperating the stylesheets, thanks to SASS `@import`, into induvidual files.

- css
  - admin - CSS only for wp-admin area. Same structure as the css directory
  - modules - Common modules
    - _all.scss - Imports all modules
    - _colors.scss - Predefined color variables. Add more if needed.
    - _bambee-sprite.scss - Mixin for easy sprite usage. See [SASS mixin: bambee-sprite](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/sass-mixin-:-bambee-sprite)
  - partials - Partials, here lives most of the CSS
    - _base.scss - Imports for all mixins + global project variables
  - vendor - CSS from other projects
    - _foundation-settings.scss - Configuration variables for the Foundation framework
  - main.scss - Primary file, imports partials and vendors


As you can see this divides the site into three basic types of files. Modules, partials, and vendored stylesheets.

- The `modules` directory is reserved for Sass code that doesn't cause Sass to actually output CSS. Things like mixin declarations, functions, and variables.

- The `partials` directory is where the meat of my CSS is constructed. A lot of folks like to break their stylesheets into header, content, sidebar, and footer components (and a few others).

- The `vendor` directory is for third-party CSS. This is handy when using prepackaged components developed by other people (or for your own components that are maintained in another project) wich **can't** get installed via Bower.

***

The `css` directory structure is highly inspired by [How to structure a sass project](http://thesassway.com/beginner/how-to-structure-a-sass-project).