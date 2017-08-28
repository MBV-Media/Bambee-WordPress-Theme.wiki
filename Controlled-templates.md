This article is still under construction.

```php
$myControlledTemplate = new CookieControlledTemplate(
    new ThemeView( 'parth/to/partial.php' ),
    'my_cookie_name',
    '.my-click-selector',
    '.my-container-selector',
    $myInterval
);
$myControlledTemplate->addActions();
```

See the [Bambee Core API documentation](https://mbv-media.github.io/bambee-core-api/master/MBVMedia/ControlledTemplate.html) for further details.