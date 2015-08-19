The *Bambee-WordPress-Theme* ships with a simple way of enqueueing scripts and styles the WordPress way.

The `Inc\BambeeWebsite` class has two properties, `scripts` and `styles`, wich contain arrays with scripts or styles to enqueue. To enqueue your own scripts or styles, go to the `__contruct` of the `Lib\CustomWebsite` class, that extends the `Inc\BambeeWebsite` class, and add your styles and scripts to the belonging properties before the `parent::__construct()` call.

The `Lib\CustomWebsite` class already provides examples for the usage of the `scripts` and `styles` properties.
```php
public function __construct() {
    # Enqueue additional scripts
    $this->scripts = array(
            array(
                    'handle' => 'vendor-js',
                    'src' => ThemeUrl . '/js/vendor.min.js',
                    'deps' => array( 'jquery' )
            ),
            array(
                    'handle' => 'main-js',
                    'src' => ThemeUrl . '/js/main.min.js',
                    'deps' => array( 'jquery' )
            )
    );

    # Enqueue additional styles
    $this->styles = array(
            array(
                    'handle' => 'vendor-css',
                    'src' => ThemeUrl . '/css/vendor.min.css'
            ),
            array(
                    'handle' => 'main-css',
                    'src' => ThemeUrl . '/css/main.min.css'
            )
    );
    parent::__construct();
}
```