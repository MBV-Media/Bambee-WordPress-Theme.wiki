Because the *Bambee-WordPress-Theme* comes with [Bower](http://bower.io/), installing the JavaScript or CSS packages is as easy as possible.

# Finding packages
There are multiple ways of finding Bower packages. Either with the [package directory](http://bower.io/search/) or with the command line utility.

To search for packages on the command line you use the `search` command.
```
$ bower search package-name
```

For example, if you want to search for the [Foundation framework](http://foundation.zurb.com/), you would run
```
$ bower search foundation
```

This command returs a list of available packages with the package-name and the Git endpoint, like in the snippet below:
```
Search results:

    foundation git://github.com/zurb/bower-foundation.git
    angular-foundation git://github.com/pineconellc/angular-foundation-bower.git
    foundation-icon-fonts git://github.com/zurb/foundation-icon-fonts.git
    foundation-icons git://github.com/zurb/foundation-icons.git
    foundation-datepicker git://github.com/najlepsiwebdesigner/foundation-datepicker.git
    foundation-apps git://github.com/zurb/foundation-apps.git
    angular-ui-foundation-pagination git://github.com/fuksito/angular-ui-foundation-pagination.git
```

# Installing packages
To install a new package for your site, make use of the `install` command.
```
$ bower install package-name
```

You should **always** use the `--save` option with the `install` command, to save the package and its installed version to the `bower.json` file.
```
$ bower install --save package-name
```

As well as using the package name, you can also install a package by specifying one of the following:

- A Git endpoint such as `git://github.com/components/jquery.git`
- A path to a local Git repository.
- A shorthand endpoint like `components/jquery`. Bower will assume that GitHub is being used, in which case, the endpoint is the part after github.com in the repository URL.
- A URL to a `zip` or `tar` file. The files contents will be extracted automatically.

You can install a specific version of the package by adding a pound-sign (#) after the package name, followed by the version number.
```
$ bower install package-name#version
```

# Embedding packages

Installed packages are located in the `bower_components` directory.
- bower_components
  - foundation
    - css
    - js
    - scss
    - .bower.json
    - bower.json
    - package.json

You could either make use of them by enqueueing them, one by one, with the *Bambee-WordPress-Theme*s [enqueue properties](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Enqueueing-Scripts-&-Styles), or, even better, by concatenating them into the the `js/vendor.min.js` (for JS) or `css/vendor.min.css` (for CSS) file. 

To do so, you can use the `uglify` (for JS) or `cssmin` (for CSS) method of the `BambeeGrunt` class inside the `Gruntfile.coffee`. 
```
bambeeGrunt.cssmin ([
  'path/to/style.css'
  'path/to/second-style.css'
]), bambeeGrunt.appConfig.dist + '/css/vendor.min.css', 'bower_components/'

bambeeGrunt.uglify ([
  'path/to/script.js'
  'path/to/second-script.js'
]), bambeeGrunt.appConfig.dist + '/js/vendor.min.js', 'bower_components/'
```

For further documentations, have a look at the [BambeeGrunt](https://github.com/MBV-Media/Bambee-WordPress-Theme/blob/master/lib/bambee-grunt/index.js) class.

For further documentation of the [uglify](https://github.com/gruntjs/grunt-contrib-uglify) or [cssmin](https://github.com/gruntjs/grunt-contrib-cssmin) Grunt tasks, visit their GitHub repositories.

***

Inspired by the [Getting started with Bower Guide](http://blog.teamtreehouse.com/getting-started-bower)