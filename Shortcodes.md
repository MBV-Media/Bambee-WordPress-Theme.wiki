# Default shortcodes
The *Bambee-WordPress-Theme* ships with a few default shortcodes.

## aspect-ratio
The aspect-ratio shortocde creates an element with responsive aspect ratio. It's content will keep the ratio on resize.

```
[aspect-ratio ration="16:9"]<video src="myVideo.mp4"></video>[/aspect-ratio]
```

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

# Add custom shortcodes
1. Create a new class, named by the shortcode you want to add, in the _src/lib/shortcode_ directory
2. Extend the **BambeeShortcode**-class
3. Implement the **handleShorcode**-method with your shortcode logic
4. (optional) Use the **addAttribute**-method inside the class constructor to define which attributes your shortcode supports
5. (optional) If you want the shortcode name to differ from the class name, e.g. it should contain hyphens, implement the **getShortcodeAlias**-method and return the name you want.

That's it. You don't need to worry about adding the shortcode to Wordpress. Bambee will handle it for you.

# Extend existing shortcodes
1. Create a new class, with the same name as the one you want to modify, in the _src/lib/shortcode_ directory
2. Extend the **\MBVMedia\Shortcode\NameOfShortcodeClassToModify**-class
3. Override the methods you wish to modify with your shortcode logic