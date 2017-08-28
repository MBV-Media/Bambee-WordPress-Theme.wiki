Bambee provides an easy way to add meta boxes to your post edit screens.

```php
$myMetaBox = new MetaBox( 'myMetaBox', __( 'MyMetaBox', TextDomain ) );
$myMetaBox->addMetaKey( new MetaKeyCheckbox( 'myFeature', __( 'MyFeature', TextDomain ) ) );
```

For a list of all predefined meta key types and detailed documentation see the
[Bambee Core API documentation](https://mbv-media.github.io/bambee-core-api/master/MBVMedia/MetaBox.html)

The recomerced place to create your meta boxes is the `::run()`-method inside the `Lib\CustomAdmin`-class

# Restrict to specific post types
By default a meta box will appear in ever post of every post type.
If you want to restrict the appearance to specific post types you
need to add the post type support for every post type the meta box should appear in. 
```php
$myMetaBox = new MetaBox( 'myMetaBox', __( 'MyMetaBox', TextDomain ) );
$myMetaBox->addPostTypeSupport( 'page' );
``` 

# Use a custom meta key template
If you want to change the appearance of a meta key you can set a custom template.
```php
$myMetaKey = new MetaKeyChoice( 'myFeatureCoice', __( 'MyFeatureCoice', TextDomain ), MetaKey::TYPE_ARRAY );
$myMetaKey->setTemplate( new ThemeView( 'path/to/custom-meta-key-template.php' ) );
```

# Create a custom meta key
If none of the predefined meta keys fit your needs you can implement yur own meta key logic by creating a
new class that extends the `MBVMedia\MetaBox\MetaKey`-class.