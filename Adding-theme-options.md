This article is still under construction. 

```php
$myFeatureSetting = new Setting(
    'my_feature',
    [
        'default' => true,
    ],
    [
        'label' => __( 'My featrue', TextDomain ),
        'type' => 'checkbox',
    ]
);

$myFeatureSection = new Section( 'my_feature_section', [
    'title' => __( 'Dynamic frontpage', TextDomain ),
    'priority' => 120,
] );

$myFeatureSection->addSetting( $myFeatureSetting );

MBVMedia\Bambee::self()->getThemeCustomizer()->addSection( $myFeatureSection );
```

See the [Bambee Core API documentation](https://mbv-media.github.io/bambee-core-api/master/MBVMedia/ThemeCustomizer.html) for further details.