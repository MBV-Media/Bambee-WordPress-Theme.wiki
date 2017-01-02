The Global data page contains configurable values, that are used on the whole page and often get changed. It is available from your `wp-admin` area, under the menu point `Global data`.

If you want to add global data fields, call the `getGlobalDataPage` method of the `MBVMedia\BambeeAdmin` class to receive an `MagicAdminPage\MagicAdminPage` object representing the core data page. Make use of it's `addField` or `addFields` method to add any custom field.

The global data can either be accessed through the [globaldata shortcode](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Shortcodes#globaldata) or the `getGlobalData` method of the `MBVMedia\BambeeWebsite` class.

***

## See also:
- [The Core data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-Core-data-page)