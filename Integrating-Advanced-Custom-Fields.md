```
theme
    ├── app/
    │   ├── Structure/
    │   │   ├── ACF/                # — Directory for ACF components
    │   │   │   ├── settings.php    # — Theme settings page configuration file
```

```php
namespace Ticktocking\Theme\Structure\ACF;

use function Ticktocking\Theme\config;

if(function_exists('acf_add_options_page')) {
    acf_add_options_page([
        'page_title' => __('Theme Settings', config('textdomain')),
        'menu_title' => __('Theme Settings', config('textdomain')),
        'menu_slug' => 'theme-settings',
        'capability' => 'edit_posts',
        'redirect' => false
    ]);
}
```

```php
'autoload' => [
    // (...)

    'Structure/ACF/settings.php',

    // (...)
],
```