The *Bambee-WordPress-Theme* comes with a few predefined methods, to customize the `comments.php` template.

# Changing the wp_list_comments template
As a default, the `wp_list_comments` function, called in the `comments.php` file, calls the `Lib\BambeeWebsite::commentList` method as a callback. You can either override this method inside the `Lib\CustomWebsite` class, or customize the template file under `partials/comment-list.php`.

Following variables are available form inside the template file:
- `$comments`
- `$argument`
- `$depth`
- `$tag`
- `$addBelow`

# Changing the pagination template
As a default, the `Lib\BambeeWebsite::commentPagination` method is used in the `comments.php` file to display comment pagination. You can either override this method inside the `Lib\CustomWebsite` class, or customize the template file under `partials/comment-pagination.php`.

Following variables are available form inside the template file:
- `$paginationPrev`
- `$paginationPages`
- `$paginationNext`

You can change the text for the prev, next and page number links with the `commentPaginationPrevText`, `commentPaginationNextText` and `commentPaginationPageTemplate` property of the `Lib\BambeeWebsite` class.

This can be done in the `Lib\CustomWebsite` class inside the `__construct`, right before the `parent::__construct()` call.
```php
public function __construct() {
    $this->commentPaginationPrevText = __( 'Prev', TextDomain );
    $this->commentPaginationNextText = __( 'Next', TextDomain );
    $this->commentPaginationPageTemplate = '<span class="page-number">%s</span>';
    parent::__construct();
}
```

# Changing the comment form fields
The prefered way of adding, deleting or modifying comment form fields is to use the `comment_form_default_fields` filter inside the `__construct` of the `Lib\CustomWebsite` class.
```php
public function __construct() {
    add_filter( 'comment_form_default_fields', array( $this, '_alterCommentFormFields' ) );
}

/**
 * Alter the comment form fields.
 *
 * @since 1.0.0
 * @param array $fields
 * @return array
 */
public function _alterCommentFormFields( $fields ) ) {
    $fields['url'] = '';
    return $fields;
}
```

If you want to add a new comment form field, you also have to use the `comment_post` action hook inside the `__construct` of the `Lib\CustomWebsite` class.
```php
public function __construct() {
    add_filter( 'comment_form_default_fields', array( $this, '_alterCommentFormFields' ) );
    add_action( 'comment_post', array( $this, '_saveCommentMetaData' ) );
}

/**
 * Alter the comment form fields.
 *
 * @since 1.0.0
 * @param array $fields
 * @return array
 */
public function _alterCommentFormFields( $fields ) ) {
    $fields['title'] = '<p class="comment-form-title">' .
            '<label for="title">' .
            '<strong>' . __( 'Title', TextDomain ) . '</strong>' .
            '</label>' .
            '<input id="title" name="title" type="text" value="" size="30">' .
            '</p>';
    return $fields;
}

/**
 * Save custom comment meta data.
 *
 * @since 1.0.0
 * @param number $commentId
 * @return void
 */
public function _saveCommentMetaData( $commentId ) {
    add_comment_meta( $commentId, 'title', $_POST['title'] );
}
```