## Configuration

You should register navigations in `app/Setup/navs.php` file with `register_nav_menus` function.

## Usage

Add new entries to the array in order to register additional navigations. Assist yourself by using `config()` function to localize menu titles.

```php
register_nav_menus([
    'primary' => __('Primary', config('textdomain')),
    'secondary' => __('Secondary', config('textdomain')),
])
```