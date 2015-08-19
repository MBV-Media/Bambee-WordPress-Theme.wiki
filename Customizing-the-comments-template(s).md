The *Bambee-WordPress-Theme* comes with a few predefined methods, to customize the `comments.php` template.

# Changing the wp_list_comments template
As a default, the `wp_list_comments` function, called in the `comments.php` file, calls the `Inc\BambeeWebsite::commentList` method as a callback. You can either override this method inside the `Inc\CustomWebsite` class, or customize the template file under `partials/comment-list.php`.

Following variables are available form inside the template file:
- `$comments`
- `$argument`
- `$depth`
- `$tag`
- `$addBelow`

# Changing the pagination template
As a default, the `Inc\BambeeWebsite::commentPagination` method is used in the `comments.php` file to display comment pagination. You can either override this method inside the `Inc\CustomWebsite` class, or customize the template file under `partials/comment-pagination.php`.

Following variables are available form inside the template file:
- `$paginationPrev`
- `$paginationPages`
- `$paginationNext`

You can change the text for the prev, next and page number links with the `commentPaginationPrevText`, `commentPaginationNextText` and `commentPaginationPageTemplate` property of the `Inc\BambeeWebsite` class.

This can be done in the `Lib\CustomWebsite` class inside the `__construct`, right before the `parent::__construct()` call.
```php
public function __construct() {
    $this->commentPaginationPrevText = __( 'Prev', TextDomain );
    $this->commentPaginationNextText = __( 'Next', TextDomain );
    $this->commentPaginationPageTemplate = '<span class="page-number">%s</span>';
    parent::__construct();
}
```