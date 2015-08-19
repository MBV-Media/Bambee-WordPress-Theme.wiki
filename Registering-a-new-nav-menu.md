The *Bambee-WordPress-Theme* registers a `header-menu` and a `footer-menu` nav menu by default.
If you wish to regeister a new, custom nav menu, you can archive that by setting the `additionalMenus` property of the `Inc\Bambee` class.

This can be done in the `Lib\CustomBambee` class inside the `__construct`, right before the `parent::__construct()` call.
```php
public function __construct() {
    $this->additionalMenus = array(
        'sidebar-menu' => __( 'Sidebar Menu' )    
    );
    parent::__construct();
}
```