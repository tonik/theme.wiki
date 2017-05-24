Filter can change an output/behavior of different parts of your theme or WordPress. They should be defined inside `app/Setup/filters.php` file.

```php
function modify_excerpt_length()
{
    return 60;
}
add_filter('excerpt_length', 'App\Theme\Setup\modify_excerpt_length');
```

## Example

#### Using filters to control sidebar visibility on specific views

```php
function display_sidebar($status)
{
    $conditions = [is_404(), is_page()];

    if (in_array(true, $conditions)) {
        return false;
    }

    return $status;
}
add_filter('theme/index/sidebar/visibility', 'App\Theme\Setup\display_sidebar');
add_filter('theme/single/sidebar/visibility', 'App\Theme\Setup\display_sidebar');
```