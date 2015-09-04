The Core data page contains configurable values, that are used on the whole page and rarely to never get changed. It is available from your `wp-admin` area, under the menu point `Core data`.

By default, there are tree core data fields availables:
- address
- email
- phone
- googleTrackingCode

If you want to customize the core data fields, use the `coreDataFields` property of the `Inc\BambeeAdmin` class.
This can be done in the `Lib\CustomAdmin` class inside the `__construct`, right before the `parent::__construct()` call.
```php
public function __construct() {
    $this->coreDataFields = array(
            'service' => array(
                    'type' => 'textarea',
                    'title' => __( 'Service', TextDomain ),
                    'default' => '',
                    'multilang' => true
            )
    );
    parent::__construct();
}
```

The core data can either be accessed through the [coredata shortcode](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Shortcodes#coredata) or the `coreData` property of the `Inc\BambeeWebsite` class.

***

## See also:
- [The Global data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-Global-data-page)