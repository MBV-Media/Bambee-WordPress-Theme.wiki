The Core data page contains configurable values, that are used on the whole page and rarely to never get changed. It is available from your `wp-admin` area, under the menu point `Core data`.

By default, there are tree core data fields availables:
- address
- email
- phone
- gmapsApiKey
- lat
- lng
- googleTrackingCode

If you want to add core data fields, call the `getCoreDataPage` method of the `MBVMedia\BambeeAdmin` class to receive an `MagicAdminPage\MagicAdminPage` object representing the core data page. Make use of it's `addField` or `addFields` method to add any custom field.

The core data can either be accessed through the [coredata shortcode](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/Shortcodes#coredata) or the `getCoreData` method of the `MBVMedia\BambeeWebsite` class.

***

## See also:
- [The Global data page](https://github.com/MBV-Media/Bambee-WordPress-Theme/wiki/the-Global-data-page)