The Global data page contains configurable values, that are used on the whole page and often get changed. It is available from your `wp-admin` area, under the menu point `Global data`.

If you want to customize the global data fields, use the `globalDataFields` property of the `Inc\BambeeAdmin` class.
This can be done in the `Lib\CustomAdmin` class inside the `__construct`, right before the `parent::__construct()` call.
```php
public function __construct() {
    $this->globalDataFields = array(
            'newsticker' => array(
                    'type' => 'textarea',
                    'title' => __( 'Newsticker', TextDomain ),
                    'default' => '',
                    'multilang' => true
            )
    );
    parent::__construct();
}
```

The global data can either be accessed through the [globaldata shortcode](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Shortcodes#globaldata) or the `globalData` property of the `Inc\BambeeWebsite` class.

***

## See also:
- [The Core data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-Core-data-page)