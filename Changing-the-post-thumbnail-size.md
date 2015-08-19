To change the size of post-thumbnails, adjust the `postThumbnailWidth`, `postThumbnailHeight` or `postThumbnailCrop` properties of the `Inc\Bambee` class. 

This can be done in the `Lib\CustomBambee` class inside the `__construct`, right before the `parent::__construct()` call.

```php
public function __construct() {
    $this->postThumbnailWidth = 150;
    $this->postThumbnailHeight = 150;
    $this->postThumbnailCrop = false;
    parent::__construct();
}
```

