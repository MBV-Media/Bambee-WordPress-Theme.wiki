# Gulp
If you haven't used [Gulp](http://gulpjs.com/) before, be sure to check out the [Getting Started](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) guide, as it explains how to create a [Gulpfile](https://gulp.readme.io/docs/sample-gulpfile) as well as install and use Gulp plugins. Once you're familiar with that process, you can start developing with this theme.

# Install
The prefered method to install the *Bambee-WordPress-Theme* is to use the [Bambee Yeoman Generator](https://github.com/MBV-Media/generator-bambee). Simply install the generator with `npm install -g generator-bambee`, than go to the `wp-content` directory of your WordPress and run `yo bambee`. 

Like a real gentleman, Yeoman will ask you some questions about the theme you are going to create. Answer them and he will deliver you a ready-to-go *Bambee-WordPress-Theme*.

If you don't use yeoman, you can install it by yourself:
```
$ git clone git@github.com:MBV-Media/Bambee-WordPress-Theme.git
$ cd Bambee-WordPress-Theme
$ npm install
$ bower install
$ cd src
$ composer install
$ cd ..
```


# Develop
To get your developement started, run the `gulp` command.

The default Gulp task can be configured with the following options:
- `--dev` Create source maps for your minified `.css` and `.js` files.
- `--watch` Starts the [watch](https://www.npmjs.com/package/gulp-watch) task and listens for changes in your source files.

Example usage:
```
$ gulp --dev
```

***

## What's next?
- [[CSS directory structure]]
- [[Installing vendor JS and CSS packages]]
- [[Enqueueing Scripts & Styles]]
- [[Changing the featured image size]]
- [[Customizing the comments template(s)]]
- [[Registering a new nav menu]]
- [[Sprites]]
- [[Shortcodes]]
- [[Adding meta boxes to the post edit screens]]
- [[Adding theme options]]
- [[Controlled templates]]
- [[Customizing SCSS- and Coffee- linting]]
- [[Updatung the core]]