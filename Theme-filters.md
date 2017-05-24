Filters can change an output or behavior of different parts of your theme or WordPress. They should be defined inside `app/Setup/filters.php` file.

Inside you can see a standard example of modifying the length of except.

```php
function modify_excerpt_length()
{
    return 60;
}
add_filter('excerpt_length', 'App\Theme\Setup\modify_excerpt_length');
```

## Examples

### Using filters to control sidebar visibility on specific views

Controlling sidebar visibility is a great use case for custom filters. Let's start with defining our sidebar inside filtered conditional.

```html
<?php if (apply_filters('theme/sidebar/visibility', true)): ?>
    <aside>
        <?php get_sidebar() ?>
    </aside>
<?php endif ?>
```

Create a filter which hides the sidebar on a page and 404 error view.

```php
function display_sidebar($status)
{
    $conditions = [is_404(), is_page()];

    if (in_array(true, $conditions)) {
        return false;
    }

    return $status;
}
add_filter('theme/sidebar/visibility', 'App\Theme\Setup\display_sidebar');
```