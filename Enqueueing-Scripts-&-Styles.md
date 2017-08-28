The *Bambee-WordPress-Theme* ships with a simple way of enqueueing scripts and styles, as well as localizing scripts the WordPress way.

# Enqueueing scripts and styles
The `MBVMedia\BambeeWebsite` class has two methods, `addScript` and `addStyle`, which can be used to enqueue scripts or styles. To enqueue your own scripts or styles, go to the `Lib\CustomWebsite` class, that extends the `MBVMedia\BambeeWebsite` class, and add your scripts and styles you need for your theme, for example in the `Lib\CustomWebsite::run()` method.

# Localizing Scripts
The `MBVMedia\BambeeWebsite` class also offers a method called `addLocalizedScript`, which can be used to add localized scripts.

See the [Bambee Core API documentation](https://mbv-media.github.io/bambee-core-api/master/MBVMedia/BambeeWebsite.html#method_addScript) for further details.