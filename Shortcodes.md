The *Bambee-WordPress-Theme* ships with a few default shortcodes. If you want to add new ones, do so in the `Inc\CustomWebsite` class, right after the `parent::__construct()` call.

# Default shortcodes
## page-link
The `page-link` shortcode can be used to get a parmalink by the `post_ID`.
```
Have a look at our special offers: [page-link id=42]
```

## coredata
The `coredata` shortcode can be used to get data set on the [Core data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-core-data-page).
```
Call us! [coredata]phone[/coredata]
```

## globaldata
The `globaldata` shortcode can be used to get data set on the [Global data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-global-data-page).
```
[globaldata]newsticker[/globaldata] 
```

## row
The `row` shortcode can be used to generate a Foundation row wrapping the content.
```
[row]Lorem ipsum dolor sit amet...[/row]
```

## col
The `col` shortcode can be used to generate a Foundation column wrapping the content.

Following arguments can be passed to the shortcode:
- small - The column size for small screens
- medium - The column size for medium screens
- large - The column size for large screens
- class - Additional classes for the column
```
[row][col small=12 medium=6 large=4]Lorem ipsum dolor sit amet...[/col][/row]
```