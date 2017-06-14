The sub-direcotries inside the `css` directory has a very modular approach, seperating the stylesheets, thanks to SASS `@import`, into induvidual files.

- css
  - modules - Common modules (the recommended place for variable and mixin definitions)
    - _colors.scss - Predefined color variables. Add more if needed.
  - partials - Partials, here lives most of the CSS
  - vendor - CSS from other projects that is not available via npm or bower
    - _foundation-settings.scss - Configuration variables for the Foundation framework
  - main.scss - Primary file, imports modules, partials and vendors


As you can see this divides the site into three basic types of files. Modules, partials, and vendored stylesheets.

- The `modules` directory is reserved for Sass code that doesn't cause Sass to actually output CSS. Things like mixin declarations, functions, and variables.

- The `partials` directory is where the meat of my CSS is constructed. A lot of folks like to break their stylesheets into header, content, sidebar, and footer components (and a few others).

- The `vendor` directory is for third-party CSS. This is handy when using prepackaged components developed by other people (or for your own components that are maintained in another project) wich **can't** get installed via Bower or npm.

***

The `css` directory structure is highly inspired by [How to structure a sass project](http://thesassway.com/beginner/how-to-structure-a-sass-project).