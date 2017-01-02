# Gulp
If you haven't used [Gulp](http://gulpjs.com/) before, be sure to check out the [Getting Started](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) guide, as it explains how to create a [Gulpfile](https://gulp.readme.io/docs/sample-gulpfile) as well as install and use Gulp plugins. Once you're familiar with that process, you can start developing with this theme.

# Grunt (pre 2.0.0)
If you haven't used [Grunt](http://gruntjs.com/) before, be sure to check out the [Getting Started](http://gruntjs.com/getting-started) guide, as it explains how to create a [Gruntfile](http://gruntjs.com/sample-gruntfile) as well as install and use Grunt plugins. Once you're familiar with that process, you can start developing with this theme.

# Install
The prefered method to install the *Bambee-WordPress-Theme* is to use the [Bambee Yeoman Generator](https://github.com/MBV-Media/generator-bambee). Simply install the generator with `npm install -g generator-bambee`, than go to the `wp-content` directory of your WordPress and run `yo bambee`. 

Like a real gentleman, Yeoman will ask you some questions about the theme you are going to create. Answer them and he will deliver you a ready-to-go *Bambee-WordPress-Theme*.

If you don't use yeoman, you can install it by yourself:
```
$ git clone git@github.com:MBV-Media/Bambee-WordPress-Theme.git
$ cd Bambee-WordPress-Theme
$ npm install
$ bower install
$ bundle install
$ cd src
$ composer install
$ cd ..
```


# Develop
The get you developement started, run the `grunt` command.

The default Grunt task can be configured with the following options:
- `--devMode` Create source maps for your minified `.css` and `.js` files and start the [watch](https://github.com/gruntjs/grunt-contrib-watch) as the last task and listens for changes in your source files.

Example usage:
```
$ grunt --devMode
```

***

## What's next?
- [Installing new JS and CSS packages](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Installing-new-JS-and-CSS-packages)
- [Enqueueing Scripts & Styles](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Enqueueing-Scripts-&-Styles)
- [css directory structure](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/css-directory-structure)
- [SASS mixin: bambee sprite](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/SASS-mixin:-bambee-sprite)
- [Changing the post thumbnail size](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Changing-the-post-thumbnail-size)
- [Registering a new nav menu](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Registering-a-new-nav-menu)
- [Shortcodes](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Shortcodes)
- [The Core data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/The-Core-data-page)
- [The Global data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-Global-data-page)
- [Customizing the comments template(s)](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Customizing-the-comments-template(s))